---
type: concept
tags: [compiler, layout, cost-model, systolic-array, hardware]
sources: [../resources/co-optimization/tensor-seeks-layout.md, ../resources/co-optimization/alpa-auto-parallelism.md]
---
# Tensor layout selection in ML compilers

## Summary
A compiler must choose, for every tensor, how it is laid out on the chip, for example its dimension order or which dimension is spread across the parallel memory partitions. Operators run at different speeds under different layouts. Where a producer and a consumer disagree, the compiler inserts a layout conversion. One source, [Eisenhofer et al.](../resources/co-optimization/tensor-seeks-layout.md), states this as one objective: operator costs plus one conversion per distinct consumer layout. It proves the problem NP-hard and solves it exactly, using a dynamic program on low-treewidth graphs or MaxSAT. On its target (AWS Trainium), better search stops helping once the remaining error comes from the cost model, not from the search. A second source, [Alpa](../resources/co-optimization/alpa-auto-parallelism.md), solves an objective of the same shape one level up, where the "layout" is how a tensor is split across devices. This note covers:
1. the objective, and its form across devices;
2. why conversions are cheap on CPUs and GPUs but not on partitioned systolic arrays;
3. the strategies compared;
4. the cost-model finding.

```text
  dataflow graph
  (operators, pre-fusion)
        |
        v
 +-------------------+   cost model:  sum over ops   C_op(config)
 | layout selection  |<--             + sum over tensors, per distinct
 +-------------------+                  consumer layout   C_tr(prod, cons)
        |  layouts + inserted conversions
        v
 +--------+   +--------+   +------------+   +------------+
 | fusion |-->| tiling |-->| scheduling |-->| allocation |
 +--------+   +--------+   +------------+   +------------+
                  |
                  +--> DMA transfers per tile: not in the objective;
                       conversions make them smaller and strided
```

## Details

### The objective
- Each tensor has a small set of admissible layouts. Each operator picks one configuration of input and output layouts, with a cost; unsupported combinations cost ∞.
- A tensor produced in one layout and read in others pays one conversion per distinct other layout. Consumers that share a layout share the conversion ([source §2](../resources/co-optimization/tensor-seeks-layout.md)).
- The source says this one objective covers XLA's dimension-order assignment, partition-dimension choice in a systolic-array compiler (AWS Neuron), and the heuristics of SmartMem, NeoCPU and VTensor as restricted variants.
- **Local choice fails** when neighbouring preferences conflict. Conv prefers NHWC and BatchNorm prefers NCHW, so per-operator choice puts a transpose after every BatchNorm. Running BatchNorm in NHWC removes them (source Fig. 2).

- **Pipeline position (source §4.1):** in the compiler studied, layout selection runs first. Operator fusion, tiling, instruction scheduling and memory allocation all run after it, so costs are estimated on the pre-fusion graph.

### Across devices: sharding specs
[Alpa](../resources/co-optimization/alpa-auto-parallelism.md) (§4) chooses, for each operator, one parallel algorithm on a mesh of GPUs; each algorithm fixes the **sharding spec** (which tensor axes are split over which mesh axes) of its inputs and output. A producer-consumer mismatch costs a resharding (all-gather, all-to-all, or free local slicing). The comparison below is read off the two source notes:

| Aspect          | Layout selection (Tensor Seeks Layout)            | Intra-op sharding (Alpa)                                        |
| --------------- | ------------------------------------------------- | --------------------------------------------------------------- |
| Choice per node | Input and output layouts of an operator           | Parallel algorithm, fixing input and output sharding specs      |
| Edge cost       | One conversion per distinct consumer layout       | Resharding cost per edge                                        |
| Node cost       | Operator cost under the layout, from a cost model | Communication cost; compute cost set to zero                    |
| Cost source     | Calibrated cost model; DMA after tiling missed    | Bytes divided by mesh-axis bandwidth; stage cost later profiled |
| Solver          | Treewidth DP or MaxSAT, exact                     | ILP, exact, after merging trivial operators into their operands |
| Target          | One Trainium chip, inference                      | GPU clusters, training                                          |

Neither objective models overlap of compute and data movement (each source states this limit; Alpa §7).

### Absorbed or materialized conversions
| Target                                | Can a kernel absorb a layout mismatch?                                                                                                                                       | In the objective                                   |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| CPU, GPU                              | Often: BLAS transpose flags, loop interchange                                                                                                                                | Another operator configuration, no conversion cost |
| Partitioned systolic array (Trainium) | No: each scratchpad partition feeds one array row, so changing the partition dimension moves every element through transpose hardware or DMA; it cannot fuse into the matmul | Explicit conversion cost                           |
| TPU                                   | The source says the same as Trainium (fixed hardware tiles); not measured there                                                                                              | Explicit conversion cost                           |

### Strategies compared on Trainium
| Strategy          | Optimizes                             | Guarantee               | Practical limit reported                                                  |
| ----------------- | ------------------------------------- | ----------------------- | ------------------------------------------------------------------------- |
| Local             | Operator cost only                    | None                    | Up to 5× slower in the worst decile; fine on most dense transformers      |
| Greedy (XLA-like) | Full objective, single-operator moves | Local optimum           | Typically within 1% of the optimal objective, yet far slower on ResNet-50 |
| Rule-Based        | Domain rules (shipped Neuron pass)    | None                    | Best on most vision and multimodal models                                 |
| Treewidth DP      | Full objective, exact                 | Optimal under the model | Memory: over 10 GB at treewidth 5; 92% of graphs have treewidth ≤ 4       |
| MaxSAT (Z3)       | Full objective, exact                 | Optimal under the model | Seconds on most transformers; times out on a few large models             |

All numbers are from the [source note](../resources/co-optimization/tensor-seeks-layout.md), measured in hardware cycles on one Trainium chip, inference only.

### What limits exact solving there
- The exact solver is within 1% of the best strategy on 8 of 12 dense transformers (source §4.3). On complex models it can lose even to simple heuristics: ResNet-50, Language Perceiver and PaLiGemma-3B are the examples the source names (vision and multimodal).
- The source argues that the solver's losses isolate the cost model's error, since the solver minimizes the objective exactly. It locates that error in conversion costs, which miss the DMA traffic that tiling later generates.
- The source's rule: improving the search pays only while the heuristic's optimality gap exceeds the cost-model error. Its proposed fix is calibrating the conversion and DMA terms with a small profile set.
- **Limits the source states:** it chooses layout before fusion and tiling, its sum-of-costs objective ignores overlap of compute and data movement, and it uses one target and one compiler.

## Open questions
- No source here yet measures layout selection on a tile-based or mesh-connected chip; Alpa's device mesh is a group of GPUs, not an on-chip mesh. The Trainium findings come from a single partitioned-scratchpad systolic target.
- The source does not test choosing layout jointly with fusion and tiling; it lists this as future work.
