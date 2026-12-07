---
type: paper
tags: [compiler, layout, systolic-array, cost-model, trainium, complexity, recent]
sources: [arxiv:2608.21555, https://arxiv.org/abs/2608.21555]
---
# Tensor Seeks Layout: Formalizing Layout Selection for ML Compilers

Eisenhofer (TU Wien), Jia, Kroening, Pupyrev (Amazon). arXiv 2608.21555 v1; no venue is stated (the "2026©" line in the HTML rendering is a template placeholder). Evaluated in Amazon's own production compiler (AWS Neuron Graph Compiler) on one first-generation Trainium chip, inference only.

## Summary
The paper states tensor layout selection as an optimization problem on a dataflow graph. Each operator picks one configuration of input and output layouts, each with a cost. Each tensor pays a conversion cost once for every distinct layout its consumers read that differs from the layout its producer writes. The paper proves the problem NP-hard, even when every non-source operator is a 2-D matrix multiply. It gives an exact dynamic program that runs in polynomial time when treewidth is bounded, and a weighted MaxSAT encoding for general graphs. In the Neuron compiler on Trainium, over 200 HuggingFace model configurations, layout strategies that ignore or only locally handle conversion costs are about 20% slower than the shipped rule-based pass on average and up to 5× slower in the worst decile. The exact solver matches or beats the rule-based pass on most dense transformers. It loses on vision, multimodal and some mixture-of-experts models. The authors attribute these losses to the compiler's cost model, which misses the DMA cost that conversions cause after tiling, not to the search.

## Key claims

### Problem statement (§1, §2)
- **Layout** abstracts any per-tensor representation choice: dimension order (row- vs column-major, NHWC vs NCHW), memory placement, or the partition dimension of an on-chip buffer. Each tensor t has a finite set L(t) of admissible layouts (§2).
- **Operator cost** C^op_o is defined over the joint input and output layouts of operator o; ∞ marks an unsupported combination (§2).
- **Conversion cost** C^tr_t(ℓ, ℓ′) is charged when a tensor is produced in ℓ and read in ℓ′ ≠ ℓ. It is charged once per distinct consumer layout: consumers that share a layout share one conversion (§2, Problem 0).
- **Objective (Problem 0):** minimize Σ_o C^op_o(in-layouts, out-layout) + Σ_t Σ_{ℓ ∈ cns(t)} C^tr_t(prd(t), ℓ). Operator and conversion costs are treated as independent and additive (§2, §5).
- **Instances the formulation is said to cover (§1.2, §2.1, §2.2):**
  - XLA's layout assignment: minor-to-major dimension orders, with copies inserted where layouts mismatch.
  - Partition-dimension selection in the Neuron compiler: L(t) is the set of the tensor's dimensions.
  - VTensor's formulation: a special case with uniform operator costs.
  - SmartMem and NeoCPU: these heuristically approximate restricted variants, with pruned layout domains and nearly indifferent layout-flexible operators.
- **Motivating example (Fig. 2):** Conv prefers NHWC and BatchNorm prefers NCHW. Choosing per operator puts a Transpose after every BatchNorm before a shared Add. Running BatchNorm in its less efficient NHWC removes all transposes.

### When a conversion can be absorbed (§2.3, App. A)
- **CPUs and GPUs:** a kernel can often absorb a layout mismatch. BLAS op(A)/op(B) transpose flags and loop interchange are the examples. In the model this is just another operator configuration, with a finite (possibly higher) operator cost and no conversion cost.
- **Partitioned systolic arrays:** on Trainium, each of 128 SBUF partitions feeds one row of the 128×128 systolic array, so the dimension streamed into the array is fixed by how the tensor sits across partitions. The paper words this both ways: §2.3 says the streamed dimension "must be the one laid out across partitions", while App. A says it "must lie within partitions, not across them". Changing the partition dimension moves every element to another partition, through dedicated transpose hardware or DMA. It cannot be fused into the consuming matmul. The paper says the same holds for TPUs, where tensors are blocked into fixed hardware tiles.
- **Trainium matmul constraint (App. A):** C = A × B needs A in [F,P] layout and B in [P,F] (P = partition axis, F = free axis), and produces C in [F,P]. SBUF is a 24 MB software-managed scratchpad per NeuronCore.

### Complexity (§3.1)
- **Theorem 1:** NP-hard with at most three inputs per operator, by reduction from 3-SAT. It is NP-hard even to tell optimum cost 0 from cost ≥ 1.
- **Corollary 2:** unless P = NP, no polynomial-time approximation with a finite ratio exists.
- **Theorem 3:** still NP-hard when:
  - all non-source operators are 2-D matrix multiplies;
  - each tensor has two layouts;
  - conversion costs are binary;
  - operator costs are 0 or ∞.
  The reduction is from Odd Cycle Transversal (Fig. 3). This restricted case does not carry the inapproximability result.

### Exact algorithms (§3.2, App. B)
- **Treewidth dynamic program (Theorem 4):** works over a nice tree decomposition of the undirected dataflow graph. Its time is O(|V| · tw² · M^(tw+2) · 4^(M(tw+1))), where M bounds configurations per operator. So it is fixed-parameter tractable in (tw, M) and linear in |V| for fixed tw and M.
- **How the DP tracks conversions:** each table entry holds the configurations of bag operators plus, for each tensor produced in the bag, the set of layouts already requested. A tensor's conversion cost is charged when its producer is forgotten. At that point every consumer's request is known (App. B, correctness).
- **Weighted MaxSAT encoding (§3.2.2):**
  - Variables:
    - one Boolean per feasible operator configuration;
    - one per (tensor, consumer layout).
  - Hard clauses: exactly one configuration per operator, and each configuration implies its consumer-layout variables.
  - Soft clauses:
    - operator costs;
    - producer-layout × consumer-layout pairs, weighted by conversion cost.

  Infeasible configurations get no variable.

### Evaluation setup (§4.1)
- **Target:** AWS Neuron Graph Compiler on Trainium, an EC2 trn1.32xlarge instance. Each model runs on a single chip; the layout pass runs on the host CPUs. Metric: end-to-end inference time in hardware cycles.
- **Models:** over 200 configurations of HuggingFace models with 43 to 10,056 operators:
  - dense LLM and encoder transformers;
  - CNNs (ResNet);
  - diffusion;
  - mixture-of-experts;
  - multimodal (Perceiver, Kosmos, PaLiGemma, Qwen3-VL);
  - audio.

  Table 1 details a representative subset of 24.
- **Strategies, all run at the same early point in the pipeline:**

| Strategy     | What it does                                                                                                                                            |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Local        | Per operator, the cheapest configuration; ignores conversion costs                                                                                      |
| Greedy       | Topological-order initial pass, then single-operator moves on the full objective until no move improves it; said to mimic XLA                           |
| Rule-Based   | The compiler's shipped pass: groups dimensions, propagates from known-preference operators, applies domain rules per small component, searches the rest |
| Solver-Based | Exact optimum of the objective, via the treewidth DP or MaxSAT (Z3, 10-minute timeout)                                                                  |

- **The same cost model and the same downstream passes for every strategy.** Local, Greedy and Solver-Based use the same cycle-based cost model; Rule-Based follows domain rules. Fusion, tiling, scheduling and memory allocation all run after layout selection, so the cost model estimates costs on the pre-fusion graph (§4.1).

### Results (§4.2)
- **Impact (RQ1, Fig. 5):** over the full suite, Local and Greedy lose about 20% of performance on average against Rule-Based, and reach one fifth of the best known result in the worst decile (the paper's "up to 5×"). On dense transformers Local stays within 5% of the best on most models (Fig. 5b).
- **ResNet-50 (Table 1):** Local 96.0, Greedy 73.5, Rule-Based 20.9, Solver-Based 63.9 million cycles. That is a 4.6× slowdown for Local, the largest in Table 1.
- **Why heuristics lose:**
  - Local and Greedy insert about 20% more transposes on average, 2× at the 90th percentile.
  - The conversions also make the later tiling pass emit many small, strided DMA transfers.
  - On ResNet-50, Local has 24× higher estimated DMA cost after tiling than Rule-Based.
- **Treewidth (RQ2, Fig. 6a):** 92% of the dataflow graphs have treewidth ≤ 4, and the maximum is 8. The text states 92%; the per-width bar values (5.3, 54.2, 25.2, 7.6, 4.6, 1.5, 0.8, 0.8%) come from the figure's description.
- **DP vs MaxSAT runtime (RQ2, Fig. 6b):**
  - The DP solves the treewidth ≤ 4 graphs within a few seconds. It needs over 10 GB of memory at treewidth 5 and over 64 GB above that, and returns nothing when it runs out.
  - MaxSAT finishes within seconds on most transformer configurations, adding under 10 s, usually under 5% of total compile time.
  - Timeouts occurred only on large models, e.g. Vision Perceiver with 3,205 operators. There the best solution found in the first 10 s did not improve; the gap to optimum is not bounded.
- **Objective gap (RQ3, Fig. 7a):** under the cost model, Greedy is typically within 1% of the optimum. Rule-Based is within 3% on average and 5% at p90.
- **Hardware time (RQ3, Table 1, realigned from the HTML rendering; million cycles, measurement noise under 0.5%):**

| Group                         | Model              | Local | Greedy | Rule-Based | Solver-Based |
| ----------------------------- | ------------------ | ----- | ------ | ---------- | ------------ |
| Dense transformers            | ALBERT-large       | 53.4  | 45.8   | 44.7       | 45.3         |
| Dense transformers            | BERT-base          | 19.2  | 19.3   | 18.5       | 18.5         |
| Dense transformers            | BERT-large         | 29.0  | 29.6   | 28.7       | 28.7         |
| Dense transformers            | BART-base          | 2.4   | 2.6    | 2.4        | 2.4          |
| Dense transformers            | DistilBART         | 2.2   | 2.3    | 2.2        | 2.1          |
| Dense transformers            | Electra-large      | 23.2  | 23.7   | 23.0       | 23.0         |
| Dense transformers            | Ministral-4B       | 3.5   | 3.5    | 3.3        | 3.5          |
| Dense transformers            | OLMo-7B            | 51.1  | 51.4   | 50.1       | 51.6         |
| Dense transformers            | VaultGemma-1B      | 13.8  | 10.2   | 10.1       | 10.1         |
| Dense transformers            | Whisper enc        | 225   | 226    | 258        | 225          |
| Dense transformers            | Whisper dec        | 7.2   | 7.1    | 7.2        | 7.2          |
| Dense transformers            | XLM-RoBERTa        | 3.1   | 3.1    | 2.9        | 2.9          |
| Complex (vision, MM, MoE, ..) | CNN                | 1.8   | 1.1    | 0.9        | 1.1          |
| Complex (vision, MM, MoE, ..) | FlexOlmo-7x7B      | 146   | 138    | 139        | 154          |
| Complex (vision, MM, MoE, ..) | Granite-3.1-3B     | 184   | 188    | 198        | 185          |
| Complex (vision, MM, MoE, ..) | Kosmos-2.5         | 17.7  | 23.0   | 19.2       | 17.3         |
| Complex (vision, MM, MoE, ..) | Language Perceiver | 462   | 480    | 346        | 516          |
| Complex (vision, MM, MoE, ..) | MusicGen           | 44.3  | 27.0   | 27.0       | 38.5         |
| Complex (vision, MM, MoE, ..) | OLMoE-1B-7B        | 100   | 109    | 96.5       | 96.9         |
| Complex (vision, MM, MoE, ..) | PaLiGemma-3B       | 10.8  | 11.0   | 11.7       | 13.3         |
| Complex (vision, MM, MoE, ..) | Qwen2-Audio        | 9.9   | 9.9    | 9.6        | 9.9          |
| Complex (vision, MM, MoE, ..) | Qwen3-VL           | 34.9  | 31.6   | 30.7       | 35.9         |
| Complex (vision, MM, MoE, ..) | ResNet-50          | 96.0  | 73.5   | 20.9       | 63.9         |
| Complex (vision, MM, MoE, ..) | Vision Perceiver   | 14.1  | 14.8   | 10.2       | 11.3         |

  The HTML rendering keeps the Type cell only on the first row and drops the second group label. The group split above follows §4.2 (dense: BERT, ALBERT, Electra, BART, OLMo, Whisper; complex: vision, multimodal, mixture-of-experts). It reproduces §4.3's count: Solver-Based is within 1% of the best on 8 of the 12 dense models.
- **Cost-model fidelity (RQ4, Fig. 7b):** for each model and each pair of strategies, check whether the lower predicted cost also gives lower hardware time, counting differences under 0.5% as ties. The cost model ranks about 87% of pairs correctly, against 33% for a random three-way guess. The paper puts the error mainly in conversion costs, which miss the downstream DMA access patterns.

### The paper's analysis and advice (§4.3 to §4.5)
- **Isolating cost-model error:** hardware time = objective value + cost-model error on that solution. Solver-Based minimizes the first term exactly, so its losses isolate the cost-model error. A heuristic's losses mix both terms (§4.3).
- **Why error grows under optimization (§4.3):**
  - The solver searches the whole feasible space, so it picks configurations whose cost is underestimated and meets the model's largest error, not its average error.
  - Heuristics stay near conventional layouts. MusicGen: Greedy 27.0 vs Solver-Based 38.5 million cycles.
  - An underestimated layout also changes how the tiler splits operators.
- **Criterion (§4.3):** better optimization of the objective pays off only while the heuristic's optimality gap exceeds the cost-model error on the workloads of interest. The authors say this holds for dense transformers and not for vision and multimodal models.
- **Cost models (§4.4):** the authors call the production cycle-based model the most accurate available for this target. They weigh three options:
  - learned predictors: need much hardware-specific data, are hard to debug, and transfer poorly;
  - autotuning: a poor fit, since layout effects propagate through later passes;
  - calibrating individual analytical terms (conversion and DMA costs) with a small profile set: the option the paper favours.
- **Advice to compiler writers (§4.5):**
  - State layout selection as an objective even if a heuristic solves it.
  - A greedy pass may suffice for transformer-dominated workloads; vision and multimodal workloads warrant domain heuristics.
  - Keep an exact solver in the test infrastructure to measure the shipped heuristic's optimality gap.

### Limits the authors state (§5)
- One hardware target and one compiler. Conversion costs differ elsewhere, and on CPUs and GPUs mismatches are often absorbed.
- Layout is chosen in isolation, before fusion and tiling. A pipeline that fuses first would pose a different instance.
- The objective is a sum of costs under sequential execution. It ignores overlap of compute with data movement and parallel operators; covering them needs a scheduling-aware formulation.
- The benchmarks are open-source HuggingFace models only.
- Future work: joint layout and tiling, operator parallelism, hybrid solvers with quality guarantees, learned cost models.

### Positioning (§6)
- The authors call this the first formal study of layout selection's complexity. They say earlier systems called the problem NP-hard or combinatorial without proof: SmartMem, NeoCPU, ALT, VTensor.
- Layout representations such as Linear Layouts (over F₂) and integer-set-relation models of CuTe and Triton layouts are described as orthogonal. They represent layouts; this paper selects among them.

## Related
- [Elk](elk-icca-compiler.md): another compiler-side source in this folder, on inter-core connected AI chips; it chooses tiling and preload rather than layout.
