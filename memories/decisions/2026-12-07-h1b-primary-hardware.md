---
type: decision
tags: [hardware-reference, h1b, h1, softhier, gvsoc, patch-0010, instruction-fetch, spatz]
sources: [session:2026-12-07-h1b-primary, ../decisions/2026-12-03-hardware-reference-upstream-je-unlimited-fetch.md, ../status/stage-1-kernel-mapping-on-a-cluster-region-smolvla-h1b.md, https://github.com/HaozeG/SoftHier-VLA/blob/df9b5bd81922bd8d6c8e9a7db87027af07ab8f15/infra/kernel-runs/H1B_README.md]
defines: []
---
# Primary hardware configuration: H1b

## Summary
From 2026-12-07 the project's primary hardware configuration is H1b: the H1 chip with 8 Spatz units per cluster, simulated on the GVSoC patch series without patch 0010 (unlimited instruction fetch, as upstream je). H1 (4 Spatz, with patch 0010) becomes a reference series.

```text
 before 2026-12-07                    from 2026-12-07
 H1  (4 Spatz, 13 patches) primary    H1  -> reference data, kept
 H1b (8 Spatz, 12 patches) variant    H1b -> primary configuration
```

## Context
The [hardware-reference decision](2026-12-03-hardware-reference-upstream-je-unlimited-fetch.md) (2026-12-03) set upstream `soft_hier_je` (4610405) and the FlatAttention paper as the hardware reference and defined H1b as the next variant: H1 without patch 0010, with 8 Spatz units per cluster. The [H1b status entry](../status/stage-1-kernel-mapping-on-a-cluster-region-smolvla-h1b.md) then repeated the stage-1 region mapping on H1b as a separate series next to H1, which stayed the main series.

| Item                    | H1                                  | H1b                                                                                           |
| ----------------------- | ----------------------------------- | --------------------------------------------------------------------------------------------- |
| Mesh, TCDM, RedMulE     | 8 x 8, 384 KiB, 32 x 32             | same                                                                                          |
| HBM, NoC, clock         | as H1                               | same                                                                                          |
| Spatz units per cluster | 4 (`num_core_per_cluster` 5)        | 8 (`num_core_per_cluster` 9, DM core last)                                                    |
| GVSoC patch series      | 13 patches, with 0010               | 12 patches, without 0010                                                                      |
| Instruction fetch       | finite (`instr_mem` default width)  | unlimited (`width_log2` = -1, as je)                                                          |
| Arch file               | `infra/kernel-runs/arch/arch_h1.py` | `infra/kernel-runs/arch/arch_h1b.py`                                                          |
| Allowed kernel settings | stage-1 rules                       | narrower: rows divisible by 8, FlatAttention score tile per cluster above 4096 elements (F54) |

Alternative considered: keep H1 as the primary configuration and H1b as a variant.

## Decision
Owner decision, 2026-12-07:

| Item                                           | Rule                                                                                                         |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Primary hardware                               | H1b (8 Spatz units per cluster, patch series without 0010) is the primary hardware configuration from now on |
| Patch 0010                                     | Not applied in the primary configuration                                                                     |
| H1 results                                     | Kept as reference data, not deleted; still not mixed with H1b values                                         |
| H1 without 0010 (`arch_h1_no0010.py`, 4 Spatz) | Not the primary configuration; a one-change comparison point only                                            |
| Values still open                              | Real instruction fetch width and Spatz count, as in the 2026-12-03 decision                                  |

## Why
- H1b follows the hardware reference (je 4610405 and the FlatAttention paper) on instruction fetch, which the 2026-12-03 decision chose as the reference.
- Revisit when the real instruction fetch width or Spatz count is known.

## Open questions
- Which tools and pages still default to H1 and need switching to H1b (for example the kernel explorer and `constants.yaml` sections)? Not checked.
- The F54 FlatAttention tile exclusion stays part of H1b's allowed settings until the owner decides on the kernel fix.
