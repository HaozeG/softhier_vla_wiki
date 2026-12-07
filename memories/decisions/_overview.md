# memories/decisions/

Decisions about the SoftHier-VLA project itself, one file per decision named `YYYY-MM-DD-slug.md` so concurrent sessions cannot pick the same name. Decisions about how the wiki works are in `wiki-design/decisions/`.

- [First baseline: SmolVLA latency on SoftHier and success rate on GPU](2026-11-10-first-baseline-latency-and-success-rate.md) — the two tracked metrics, simulator and compiler choice, repo layout rule, LIBERO configuration, success-rate method SR-A, open options SR-B and SR-C.
- [Stage-1 baseline: deploy SmolVLA with upstream's HBM plan and layout](2026-11-25-stage1-baseline-upstream-deployment-plan.md) — space A/B placement on west/south, head-major attention operands through GEMM reshape options, KV concat unmodelled; per-operator kernels stay the fastest checked candidate; supersedes the 2026-11-19 per-kernel placement rule.
- [Cost model: own analytical model calibrated on GVSoC](2026-12-07-own-cost-model-calibrated-on-gvsoc.md) — keeps D4/D10 (own model ranks, GVSoC judges, calibrate measurable terms); Timeloop/CoSA-style frameworks only as mapping-space reference or sanity check, not as the cost model.
