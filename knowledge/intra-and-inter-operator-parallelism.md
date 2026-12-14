---
type: concept
tags: [parallelism, compiler, sharding, pipeline-parallelism, device-mesh, cost-model, training, gpu]
sources: [../resources/co-optimization/alpa-auto-parallelism.md]
---
# Intra- and inter-operator parallelism

## Summary
A model that runs on many devices can be split in two ways. **Intra-operator parallelism** partitions single operators along tensor axes across a group of devices and needs collective communication at each split and merge. **Inter-operator parallelism** gives whole operators, grouped into pipeline stages, to different device groups; it passes activations point-to-point between stages, and devices sit idle while the pipeline fills and drains. One source so far, [Alpa](../resources/co-optimization/alpa-auto-parallelism.md) (GPU training clusters), uses this split to automate the plan: intra-op on device groups joined by fast links, inter-op across slower links, each level solved by its own optimizer. This note covers:
1. the two classes and where the usual names (data, tensor, pipeline parallelism, ZeRO) fall;
2. the intra-op level: sharding specs and an ILP with the same node-plus-edge shape as [tensor layout selection](tensor-layout-selection.md);
3. the inter-op level: the pipeline latency formula and the search over stages and submeshes;
4. the hand-off between meshes, and the assumptions the source names.
Everything below restates the source; nothing is derived.

```text
  model graph o_1..o_K                     cluster mesh N x M
        | cluster into L layers                  |
        v                                        v
 +-------------------------------------------------------------+
 | inter-op: DP over stage slicing and submesh shapes,         |
 |   one pass per bound t_max on every stage time              |
 +-------------------------------------------------------------+
     | candidate stage + submesh (n, m)      ^ t_intra, memory
     v                                       | (compiled, profiled)
 +-------------------------------------------------------------+
 | intra-op: ILP, one parallel algorithm per operator          |
 |   cost = communication + resharding (bytes / bandwidth)     |
 +-------------------------------------------------------------+
     | one sharded stage per submesh
     v
 [stage 1, mesh A] --activations--> [stage 2, mesh B] --> ...
  collectives inside   cross-mesh resharding:
  each mesh            send once, all-gather inside B
        xB microbatches, 1F1B:  T = sum t_i + (B - 1) * max t_i
```

## The two classes
The criterion is whether an operator is partitioned along any tensor axis ([source §2.2](../resources/co-optimization/alpa-auto-parallelism.md)).

| Usual name                                 | What is split                                      | Class    | Communication                      |
| ------------------------------------------ | -------------------------------------------------- | -------- | ---------------------------------- |
| Data parallelism                           | Inputs and activations on the batch axis           | intra-op | Collective (gradient all-reduce)   |
| Operator (tensor) parallelism, Megatron-LM | Weights on a non-batch axis                        | intra-op | Collective at each split, merge    |
| Weight-update sharding, ZeRO               | The weight-update operators and optimizer state    | intra-op | Reduce-scatter plus all-gather     |
| Pipeline parallelism                       | The graph into stages; the batch into microbatches | inter-op | Point-to-point between stages      |
| Device placement                           | The graph into parts, no microbatches              | inter-op | Point-to-point; one part at a time |

The source's trade-off: intra-op keeps devices busy but communicates every iteration at every partitioned operator; inter-op communicates little if stages are cut well but leaves devices idle because of stage dependencies (§1).

## Intra-op level: sharding specs and the ILP
- A **device mesh** is a 2D logical view of equal devices whose two axes may differ in bandwidth. A **sharding spec** gives each tensor axis `S` (split) or `R` (replicated), with a superscript naming the mesh axis it is split over (`S^0R`, `RS^1`, `S^{01}R`) (§4.1, Table 1).
- Each operator has a hand-enumerated list of parallel algorithms; for a matmul, splitting only the non-reduction loops needs no communication, and splitting the reduction loop needs an all-reduce of partial sums (Table 3). A mismatch between a producer's output spec and a consumer's required spec costs a **resharding** (all-gather, all-to-all, or free local slicing) (Table 2).
- The ILP minimizes node costs plus per-edge resharding costs (Eq. 1), the same shape as the [layout-selection objective](tensor-layout-selection.md#the-objective). Communication costs are bytes divided by mesh-axis bandwidth; compute costs are set to zero on the grounds that every algorithm splits heavy operators evenly (§4.2).
- After the ILP, all-reduce is rewritten as reduce-scatter plus all-gather where applicable, which yields weight-update sharding (ZeRO) at the same communication volume (§4.2).

## Inter-op level: pipeline latency and the search
- With stage latencies `t_i` and `B` microbatches, the source models pipeline latency as `Σ t_i + (B − 1)·max t_i` (Eq. 2), for GPipe and synchronous 1F1B. The synchronous 1F1B schedule has the same latency as GPipe with lower peak activation memory, which enters the memory check as `mem_stage + s·mem_act ≤ mem_device` (Eq. 5).
- Stages are contiguous ranges in a linear operator order; each runs on a submesh restricted to `(1, 2^k)` or `(n, M)` so that any shapes whose sizes sum to the cluster can tile it (Appendix A).
- A dynamic program enumerates `t_max`, the bound on every stage, and minimizes `Σ t_i` for each; each stage-submesh cost comes from the intra-op pass, compiled and profiled. Early pruning and a clustering of operators into a few layers keep it tractable (§5.2).

## Between meshes
Adjacent stages may sit on meshes of different shapes with different sharding specs. The source sends each tile across the slow link once and all-gathers it inside the destination mesh ("local all-gather"), and runs one static instruction list per mesh (MPMD) (§6).

## What the source does not model
The source lists: no inter-stage communication cost in the search; the microbatch count `B` fixed by the user; a static linear pipeline (graph branches are not run side by side); no compute-communication overlap; static shapes only (§7). Its evidence is training on 64 V100 GPUs with an NVLink-versus-network bandwidth gap (§8).

## Related
- [Tensor layout selection](tensor-layout-selection.md): the single-chip form of the intra-op objective, compared there with Alpa.
- [Scheduling colocated DNNs on a tile-based chip](multi-dnn-scheduling-on-tile-chips.md): spatial partitioning of a chip among several models at runtime, where Alpa partitions a cluster among the stages of one model at compile time.
- [Paper map](dataflow-hw-paper-map.md): where Alpa sits among the tracked papers (themes C1, C2).

## Open questions
- No source here yet applies the two-level split to inference at batch size 1, where `B` is small and the `(B − 1)·max t_i` term has little to amortize.
- No source here yet applies it to a single chip whose bandwidth hierarchy comes from on-chip network distance rather than node boundaries.
