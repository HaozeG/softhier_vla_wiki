# memories/decisions/

Decisions about the SoftHier-VLA project itself, one file per decision named `YYYY-MM-DD-slug.md` so concurrent sessions cannot pick the same name. Decisions about how the wiki works are in `wiki-design/decisions/`.

- [First baseline: SmolVLA latency on SoftHier and success rate on GPU](2026-11-10-first-baseline-latency-and-success-rate.md) — the two tracked metrics, simulator and compiler choice, repo layout rule, LIBERO configuration, success-rate method SR-A, open options SR-B and SR-C.
- [Stage-1 baseline: deploy SmolVLA with upstream's HBM plan and layout](2026-11-25-stage1-baseline-upstream-deployment-plan.md) — space A/B placement on west/south, head-major attention operands through GEMM reshape options, KV concat unmodelled; per-operator kernels stay the fastest checked candidate; supersedes the 2026-11-19 per-kernel placement rule.
- [Stage-1 W1 plan: expert self-attention KV concat not modelled, as upstream](2026-12-02-w1-plan-no-expert-kv-concat.md) — the 80 per-call appends of action K/V after the 241-token prefix cache are left out of the W1 plan and composed time; upstream times none (dense plan has none, DeepSeek `split_concat` is a stub); caveat: a chained functional check would read wrong keys.
