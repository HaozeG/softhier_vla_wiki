---
type: decision
tags: [stage-1, region, kernel-mapping, cost-model, mfu, bwu, softhier, smolvla, h1]
sources: [https://github.com/HaozeG/SoftHier-VLA/blob/ebb9637207fe9bed18bbc3ce57b56087d0989be9/docs/designs/stage1-submesh-mapping.md, https://github.com/HaozeG/SoftHier-VLA/blob/ebb9637207fe9bed18bbc3ce57b56087d0989be9/LOG.md, https://github.com/HaozeG/gvsoc/blob/d4577248b2db0e2cca39dbce83c0e6ac6a73519b/implementation/REGION.md, https://github.com/HaozeG/SoftHier-VLA/blob/ebb9637207fe9bed18bbc3ce57b56087d0989be9/docs/analysis/region-mapping-h1.md]
defines: [region (cluster region), MFU on a region, BWU_traffic]
---
# Stage-1 kernel mapping on a cluster region: execution mode, region set, method and metrics

## Context
Stage 1 continues with the kernel mapping strategy: the functions that choose a kernel setting for an operator (the opt functions) must work for an operator that runs on a rectangle of the cluster mesh whose size is a parameter, not only on the whole 8 x 8 mesh of H1. Research question RQ3 (a region per model stage instead of the whole mesh) needs, for each GEMM and attention shape, the best time on a region of a given size. The scope covers every kernel of the composed call: GEMM (SummaGEMM), attention (FlatAttention) and the row kernels (RMSNorm, LayerNorm, Activation, Eltwise, RoPE). The stage-1 baseline (`h1_plan`, [decision](2026-11-25-stage1-baseline-upstream-deployment-plan.md)) stays as it is; the region work forms a new plan, `h1_region`, next to it.

Read from the code before the work (design §4): group ids, splitK reduction masks and row-kernel ranks are numbered over the whole chip, and some SummaGEMM settings and one FlatAttention row tile give wrong results (F36, F37 in the [kernel patch log](../patches/softhier-kernel-repo.md)). So no kernel could run on a region narrower than the chip.

Alternatives considered (design §5.2, §6): concurrent operators in disjoint regions; any region side, or origins other than (0, 0); recording kernel limits as opt-function constraints instead of fixing them; for the method, closed-form rules (upstream), integer or constraint solvers, polyhedral code generation and learned search. The per-operator space (a few thousand candidates per shape and region) is small enough to enumerate; solvers fit the later problem of assigning operators to regions over time.

## Decision
The owner decided the rows below (design §6, D1 to D9). The method per operator and region:

```text
 op shape, region R --> opt functions --> candidate settings
                        (legality filters: power-of-two groups
                         dividing R, async head pairs, Br/sy)
                                  |
                                  v
                        S5 cost model ranks them
                                  |
                 top 4 + seeds    v        (row kernels: default
            (upstream rule on R,           parameters; Eltwise:
             8 x 8 pick, base model #1)    default and pipelined)
                                  |
                                  v
                    GVSoC run per setting, output check
                                  |
                                  v
              fastest passing run = pick; composed call =
              sum of count x pick time (one operator at a time)
```

| ID  | Question                                   | Decision                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| --- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| D1  | Execution mode                             | **(a)**: one operator at a time inside its region, the other clusters idle. Kernels keep the chip-wide barrier and timer; region times compose as sums. Concurrent operators in disjoint regions come later, at first with no contention assumed between them                                                                                                                                                                                                                |
| D2  | Region shapes                              | Sides powers of two: `Rx, Ry` in {1, 2, 4, 8}                                                                                                                                                                                                                                                                                                                                                                                                                                |
| D3  | Kernel limits                              | **Fix the kernels first**. A limit that still restricts the region or the opt functions is recorded and reported (design §6.1, patch log F40 to F53)                                                                                                                                                                                                                                                                                                                         |
| D4  | Mapping method                             | **Analytical cost model with enumeration**: the model ranks the candidates, the simulator runs the top N, the output check decides. N = 4 plus seeds, set from the S6 pilot. Seeds: upstream's rule clamped to the region, the 8 x 8 pick and the base model's first choice. Legality filters before ranking: group dims powers of two dividing the region sides, FlatAttention async heads in pairs, `Br / sy` a multiple of 4 (limits L2, L4, L5). No solver at this level |
| D5  | HBM placement                              | **Unchanged**: the plan's spaces (activations west, weights and K/V south), layout and padding stay as in the baseline on every region                                                                                                                                                                                                                                                                                                                                       |
| D6  | Regions measured                           | Origin fixed at (0, 0); 8 x 8 not swept again, its reference is the plan-constrained sweep's picks (`h1_psweep`) rerun on the region kernels; no contention between concurrent kernels assumed                                                                                                                                                                                                                                                                               |
| D7  | Row-kernel settings                        | **Default parameters**: row-kernel tuning is not a goal now, since kernel fusion may later remove many row kernels as separate calls                                                                                                                                                                                                                                                                                                                                         |
| D7a | Eltwise schedule                           | Both candidates kept, default and pipelined (`ELT_PIPELINE`): a schedule switch, not tuning                                                                                                                                                                                                                                                                                                                                                                                  |
| D8  | Metrics next to latency                    | Arithmetic intensity (FLOP per byte), activation size and weight size from the operator model, with MFU and `BWU_traffic` per HBM edge measured on the run. Dropped: utilization against unique bytes (each tensor moved once), re-read factor, per-edge floor, roofline bound and roofline-identity checks. Utilizations diagnose; they never rank settings                                                                                                                 |
| D9  | Peak for utilization on a region           | **MFU against the mapped region's peak** (`Rx x Ry` clusters); **`BWU_traffic` against the chip's HBM edge peaks** (all channels of each edge). Other peaks are not shown                                                                                                                                                                                                                                                                                                    |
| -   | Stage-1 baseline after the splitK race fix | The owner checked the SummaGEMM change (F44, F45) and approved revising the stage-1 composed times on the fixed kernels, splitK picks reselected; the stage-1 values stay recorded next to the revised ones                                                                                                                                                                                                                                                                  |

Terms this decision fixes (glossary [project terms](../../glossary/project-terms.md)):

| Term                    | Meaning                                                                                                                                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| region (cluster region) | `R = (x0, y0, Rx, Ry)`: the clusters `x0 <= x < x0 + Rx`, `y0 <= y < y0 + Ry` an operator may use; the others are idle under D1                                                                   |
| MFU on a region         | an operator's FLOP / (time x peak of the region's `Rx x Ry` clusters)                                                                                                                             |
| BWU_traffic             | measured kernel HBM bytes (all reads and writes, re-reads included; preload and output-check traffic excluded) / (time x HBM edge peak), per edge and total; the chip's edge peak on every region |

## Why
- **D1, D6 (one operator at a time, no contention).** Region times can be measured one kernel at a time with the existing chip-wide barrier and timer, and composed as sums like the baseline. Concurrency needs a scheduling model the project does not have yet.
- **D2, D6 (power-of-two sides, origin at (0, 0)).** The kernels' multicast, reduction and wakeup masks match coordinate bits, so groups must sit on aligned power-of-two blocks; with these shapes at the origin every power-of-two group fits without further kernel changes.
- **D3 (fix first).** The design records no separate reason; its consequence column lists the chip-wide group ids, splitK reduction masks, the X step of non-square groups and row ranks as kernel fixes, and the splitK step-count failures and the attention row-tile failure as fixed if their cause is found, otherwise recorded as opt constraints.
- **D4 (model plus enumeration).** Simulation is the expensive step and the candidate space is small; the model's accuracy is what matters, and the simulator stays the judge. N = 4 plus seeds comes from the pilot that compared the model's top choices with exhaustive or wide sampling (S6 in the design's step log).
- **D5 (HBM placement unchanged).** Keeping the layout fixed means the composed call needs no layout change between operators on any region, so region results stay comparable with the baseline.
- **D7, D7a (row kernels at default parameters).** Fusion may remove many row kernels; tuning them now could be wasted. The Eltwise pipeline switch is a schedule choice and costs only a few runs.
- **D8 (no unique-bytes metrics).** Unique bytes are a bound no kernel reaches, so a utilization against them has no reference value; traffic actually moved and the operator's own properties are the useful pair.
- **D9 (region peak for compute, chip peak for HBM).** Regions of a tile-based chip are physically separate, so compute utilization belongs to the region an operator is mapped to; HBM edges are shared by all regions, so bandwidth utilization is reported against the whole chip.

Results under this decision: [Stage-1 kernel mapping on a cluster region](../status/stage-1-kernel-mapping-on-a-cluster-region-smolvla.md). Builds on the [stage-1 baseline decision](2026-11-25-stage1-baseline-upstream-deployment-plan.md); kernel fixes in the [kernel patch log](../patches/softhier-kernel-repo.md).

## Open questions
- Wave B (the other ten region shapes) is run only if wave A shows that shape matters beyond area; the owner decides.
- Concurrent regions (execution mode beyond D1) and the assignment of operators to regions over time are not decided.
