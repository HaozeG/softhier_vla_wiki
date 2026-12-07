---
type: decision
tags: [cost-model, mapping, gvsoc, softhier, timeloop, cosa, calibration, stage-1]
sources: [2026-12-03-stage1-region-mapping.md, https://github.com/HaozeG/SoftHier-VLA/blob/a309805d017037f49aef69b6b86d85e8d2c1dcdf/docs/designs/stage1-submesh-mapping.md, ../../resources/co-optimization/ads-tile-scheduling.md, ../../knowledge/tensor-layout-selection.md, ../../knowledge/multi-dnn-scheduling-on-tile-chips.md, session:ingest-ads-tile]
defines: []
---
# Cost model: keep our own analytical model, calibrated on GVSoC; external modelling frameworks are references, not the cost model

## Context
The stage-1 mapping design already chose an analytical model as the cost model: it ranks candidate settings, GVSoC runs the top N and the output check decides (owner decision D4, recorded in the [stage-1 region mapping decision](2026-12-03-stage1-region-mapping.md)), and the model's measurable terms come from traces of the target arch while least squares sets only overhead constants, with a regression check on every arch or model change (owner decision D10, 2026-12-03). D10 is recorded in the [stage-1 sub-region mapping design §5-§6](https://github.com/HaozeG/SoftHier-VLA/blob/a309805d017037f49aef69b6b86d85e8d2c1dcdf/docs/designs/stage1-submesh-mapping.md), whose §5.2 lists Timeloop's mapper and CoSA among the alternative methods.

Reading [ADS-Tile](../../resources/co-optimization/ads-tile-scheduling.md) raised the question again: that paper takes its operator latencies from CoSA mappings evaluated on Timeloop and its NoC interference from BookSim, because it targets a chip that has no simulator of its own ([how the evaluation stands in for each stage](../../knowledge/multi-dnn-scheduling-on-tile-chips.md)). The owner asked whether this project's cost-function design should likewise use such frameworks directly.

| Option                                                | What it means here                                                        | Main drawback stated in the discussion                                                                                                                                                                                                                            |
| ----------------------------------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A. External framework as the cost model               | rank candidates with Timeloop/CoSA-style models of a SoftHier description | effects found on GVSoC (for example RedMulE block rounding, NoC and synchronisation steps, HBM edge reach) are outside their generic abstraction unless re-modelled; agreement with GVSoC would have to be shown first (inference, not checked against the tools) |
| B. Own analytical model, calibrated on GVSoC (chosen) | D4 and D10 as recorded                                                    | each new kernel or arch needs model work and a refit (design §5.4)                                                                                                                                                                                                |
| C. Learned or black-box model                         | fit from simulator runs                                                   | many runs per arch, little gain on spaces of a few thousand points (design §5.2 (f))                                                                                                                                                                              |

## Decision
- **The cost model stays the project's own analytical model, calibrated against GVSoC** (D4, D10). GVSoC, the target's own simulator, is the reference for every cost-model term and for ranking quality; effort goes into calibration error and rank agreement against it (D10's regret metrics), not into adopting another modelling tool.
- **External modelling frameworks (Timeloop, CoSA, MAESTRO and similar) are not used as the cost model.** They may be used (1) as a reference for how to describe the mapping space and its constraints, and (2) as an optional sanity check of magnitudes next to the model and GVSoC. Using one to rank candidates would require first showing that its ranking agrees with GVSoC on the project's kernels.
- Owner, in the ADS-Tile reading session.

## Why
- The reason ADS-Tile used these frameworks, having no simulator of its target, does not apply: this project has GVSoC for SoftHier.
- A cost model's value is its error against the ground truth, not where it comes from: in one source, better search stopped helping once the remaining error came from the cost model ([tensor layout selection](../../knowledge/tensor-layout-selection.md)).
- ADS-Tile's own central cost (reallocation) rests on an uncalibrated linear model in an unreleased simulator, which its readers flagged as a doubt; using an external tool does not remove the need to calibrate.
- Revisit if the toolchain starts generating kernels whose structure a framework like Timeloop describes natively (design §5.2 (e) and §5.4 (ii) discuss engine-style models), or if a framework is shown to rank SoftHier candidates as well as the calibrated model.
