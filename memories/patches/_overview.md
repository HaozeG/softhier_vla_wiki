# memories/patches/

A log of the changes SoftHier-VLA made to upstream infrastructure, one note (type `patch`) per upstream repository or branch.

**Rules** ([status and patch logs](../../wiki-design/decisions/2026-11-12-status-and-patch-logs.md)):
- **The code repository is canonical.** Patch files, apply order and rationale (commit messages) stay there (for GVSoC: `infra/softhier/gvsoc-patches/`). A wiki entry holds only what the code repository lacks: upstream status, measured impact, and links.
- **Keyed by finding ID** (F-id, such as F13: the project's numbering of a finding in the design document's findings table), not by patch number. A patch series is re-exported and renumbered; the finding ID stays. The patch column names the number as of a stated code-repository commit.
- **Labelled and sourced.** Every row's measured-impact cell carries a label (`measured`, `estimate` or `inference`, as the [glossary](../../glossary/evidence.md) defines them) and every row links to commit-pinned permalinks.
- **Superseded, not deleted.** When a patch is dropped, merged upstream or replaced, set its status to `superseded` (or `upstreamed`) with a link to what replaced it, and keep the row.
- **Upstream status** says only what a record shows: "no upstream PR recorded" until a pull request exists, then its link.

**Catalog**
- [GVSoC soft_hier_release patches](gvsoc-soft-hier-release.md) — the thirteen patches on upstream `d806a84`, by finding: what each changes, upstream status, measured impact; how the base differs from `soft_hier_je` and which patches carry over (inference).
- [SoftHier kernel repository (implementation/) patches](softhier-kernel-repo.md) — fixes and simulator workarounds on the kernel branch `gelu-layernorm-kernels` (F20 onward): output check, preload address, sigmoid/SiLU NaN, constant loads, fp16 conversion, fp_ss NaN-boxing, vfmv.v.f, static initializers; on branch `upstream-deployment-plan`: RoPE port from soft_hier_je and the reshaped GEMM golden; on branch `region-mapping` (F40 to F53, REGION.md's R-IDs): kernels on a region of the mesh, fixes for splitK reductions and a splitK race (F45), FlatAttention remainder rows (F47, cause of F37), head coverage, and an upstream async rescale bug (F51); FlatAttention and SummaGEMM shape limits and failing settings, F36 partly and F37 resolved there.
- [GVSoC soft_hier_je: LLM flow and what the project took from it](gvsoc-soft-hier-je.md) — upstream's `scripts/llm` flow at `4610405` read from the code (JE10 to JE16): every kernel a standalone simulation with address-only preload and no output check, times summed per kernel, one-layer plans, no timed KV append (the DeepSeek plan's `split_concat` is a stub); RedMulE in NONE format (no output write-back in the model; JE17 measured: paper's 82 % vs 75 % in FP16); the project's ports (F38 kernel-selection rules with recorded fixes, F39 deployment plan) and the RoPE rows F33, F34.
