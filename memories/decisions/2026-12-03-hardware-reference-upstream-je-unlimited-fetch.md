---
type: decision
tags: [hardware-reference, gvsoc, softhier, instruction-fetch, patch-0010, flatattention, redmule, h1, upstream]
sources: [session:fa32-upstream-paper-point, https://github.com/HaozeG/SoftHier-VLA/blob/34f217882d304761700fe83ac23ce64ba0925455/LOG.md, https://arxiv.org/abs/2604.02110, https://github.com/gvsoc/gvsoc/blob/4610405c224859442b3af5f5b16c663623641997/soft_hier/flex_cluster/cluster_unit.py, https://github.com/HaozeG/SoftHier-VLA/blob/e832bfb749c38388f9ee930e1d25c03b9917b971/infra/softhier/gvsoc-patches/0010-G3.3-gvsoc-instr_mem-width_log2-default-fetch-bandwi.patch]
defines: []
---
# Hardware reference: upstream soft_hier_je and the FlatAttention paper; next variant H1b drops patch 0010

## Context
Patch 0010 (finding F16 in the [soft_hier_release patch log](../patches/gvsoc-soft-hier-release.md)) drops `width_log2=-1` on the cluster's instruction memory in `cluster_unit.py`, so instruction fetch becomes bandwidth-limited (default width). It was adopted when unlimited fetch put the whole SmolVLA chain 23.5 % below the published figure. Upstream `soft_hier_je` at [`4610405`](https://github.com/gvsoc/gvsoc/blob/4610405c224859442b3af5f5b16c663623641997/soft_hier/flex_cluster/cluster_unit.py), and so the FlatAttention paper ([arXiv 2604.02110](https://arxiv.org/abs/2604.02110)), keeps `width_log2=-1` (unlimited fetch).

A run series on the project's run server (session `fa32-upstream-paper-point`; results file `fa32/FA32_README.md` in the server's scratch area, not in a git repository) reproduced the paper's FlatAttention point on the unpatched je tree and searched the thirteen patches for timing effects. All numbers below are simulated GVSoC time (measured); FlatAttention prefill MHA, S 1024, head dim 64, 8 x 8 cluster group, async, 1024 x 1024 tiles.

| Run                                                          | Tree                           | RedMulE | Heads | Time (ns) | Utilisation |
| ------------------------------------------------------------ | ------------------------------ | ------- | ----- | --------- | ----------- |
| A1-type benchmark, all patches except 0010 ("safe")          | soft_hier_release + 12 patches | 32 x 16 | 4     | 29,471    |             |
| same, plus 0010                                              | soft_hier_release + 0010       | 32 x 16 | 4     | 38,432    |             |
| H1 arch, "safe"                                              | soft_hier_release + 12 patches | 32 x 32 | 4     | 24,387    | 33.6 %      |
| H1 arch, plus 0010                                           | soft_hier_release + 0010       | 32 x 32 | 4     | 36,306    | 22.5 %      |
| full series minus 0010                                       | soft_hier_release + 12 patches | 32 x 16 | 64    | 349,955   |             |
| upstream je, FP16 RedMulE (run A)                            | je 4610405, no patches         | 32 x 16 | 64    | 349,674   | 75.0 %      |
| full series (our tree)                                       | soft_hier_release + 13 patches | 32 x 16 | 64    | 449,047   | 58.4 %      |
| upstream je, upstream flow (`make llm`, RedMulE "NONE") (Af) | je 4610405, no patches         | 32 x 16 | 64    | 316,487   | 82.8 %      |

- Of the thirteen patches only 0010 changes FlatAttention time: each of the other twelve gives 0 ns on the 4-head benchmark, and the release base equals je (29,471 against 29,489 ns).
- Without 0010 our tree matches je within 0.08 % at 64 heads. 0010 explains the whole gap to je and to the paper: +30.4 % (RedMulE 32 x 16) and +48.9 % (H1, RedMulE 32 x 32) on the 4-head benchmark, 449,047 against 349,955 ns at 64 heads.
- The paper's 82 % (Fig. 12, hd 64, S 1024) is reproduced by upstream's flow, which runs RedMulE in the "NONE" format. On the same tree in FP16 format it is 75.0 %. Why NONE is faster is JE15 to JE17 in the [soft_hier_je note](../patches/gvsoc-soft-hier-je.md).

Alternatives considered: keep 0010 (finite fetch) as the reference, since with it the whole SmolVLA chain matched the published softhier-mlir figure (F16 row); or wait until the real instruction fetch width of the hardware is known.

## Decision
Owner decisions, 2026-12-03:

| Item                    | Rule                                                                                                                                                                                                      |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hardware reference      | Upstream `soft_hier_je` (4610405) and the FlatAttention paper are the most relevant reference for the hardware configuration                                                                              |
| Deeploy measurements    | Reference only, not a calibration target                                                                                                                                                                  |
| Next variant (H1b)      | H1 without patch 0010: unlimited instruction fetch (`width_log2=-1`), as je                                                                                                                               |
| H1b Spatz count         | 8 Spatz units per cluster (9 cores), set with the same owner decision and recorded in the run log; results in the [H1b status entry](../status/stage-1-kernel-mapping-on-a-cluster-region-smolvla-h1b.md) |
| Finite-fetch results    | Results with 0010 are kept as reference data, not deleted                                                                                                                                                 |
| Instruction fetch width | Still to be determined for the real hardware                                                                                                                                                              |

```text
 H1 (13 patches, 0010: finite fetch) --kept as reference data
      |
      +-- drop 0010 --> H1b (12 patches, unlimited fetch, as je 4610405)
                          |
                          +-- compared against je + paper (hardware reference)
 Deeploy measurements ------> reference only
 real fetch width -----------> open
```

The H1 results so far, such as the [stage-1 kernel baseline on H1](../status/stage-1-kernel-baseline-on-h1-smolvla.md) and the [region mapping](2026-12-03-stage1-region-mapping.md) runs, ran on the patched tree with 0010 (finite fetch). The stage-1 deployment method and kernel selection are unchanged ([stage-1 baseline decision](2026-11-25-stage1-baseline-upstream-deployment-plan.md)); this decision changes the simulator variant the results run on.

Follow-up: on 2026-12-07 the owner made H1b the primary hardware configuration ([primary-hardware decision](2026-12-07-h1b-primary-hardware.md)).

## Why
- The project's stage-1 baseline already follows upstream's method; the simulator configuration now follows upstream too, so results compare directly with je and the paper.
- 0010 is the only patch with a timing effect on FlatAttention, so dropping it is enough to line up with je; the other twelve patches (fixes, numerics, host speed) stay.
- Revisit when the real instruction fetch width is known.

## Open questions
- What instruction fetch width does the real hardware have?
- How large is the 0010 effect on the other stage-1 kernels (GEMM, row kernels) at H1b? Not run.
