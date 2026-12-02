---
type: decision
tags: [stage-1, baseline, hbm, placement, layout, softhier, smolvla, upstream]
sources: [https://github.com/gvsoc/gvsoc/blob/4610405/implementation/scripts/llm/normal_llm_plan.py, https://github.com/gvsoc/gvsoc/blob/4610405/implementation/scripts/utils/softhier_engine.py, https://github.com/gvsoc/gvsoc/blob/4610405/implementation/sw/RoPE/include/RoPE.h, https://github.com/HaozeG/SoftHier-VLA/blob/worktree-fpad-redmule-array/docs/designs/stage1-spec.md]
defines: []
---
# Stage-1 baseline: deploy SmolVLA with upstream's HBM plan and layout

## Context
Stage 1's goal (owner): deploy and profile SmolVLA on SoftHier with upstream's existing kernel-selection strategy and whole-graph HBM configuration strategy, and give expected performance numbers, as the reference for estimating later efficiency strategies and a first expectation for this kind of workload.

The stage-1 baseline composes per-kernel times measured on the H1 arch. Each kernel preload placed its tensors by a per-kernel rule (2026-11-19: inputs west, second operands south, Spatz outputs south, RedMulE outputs west). The rule never said where a tensor lives between two operators, and the kernels disagree on layout: SummaGEMM reads and writes rows `(seq, head x d)`, FlatAttention reads Q, K, V and writes O head by head `(head, seq, d)` (`FlatAttentionUtil.h:311-314`), and Activation reads its input and gate as two contiguous arrays. A deployment under that rule would need layout copies between operators that the baseline does not count.

Upstream's LLM flow (gvsoc branch `soft_hier_je`, commit 4610405, `implementation/scripts/llm/normal_llm_plan.py`) deploys a model without any copy operator (checked by reading the code, not by running it). How that flow profiles a model (every kernel a standalone simulation, times summed) and what the project ported from it are in [GVSoC soft_hier_je: LLM flow](../patches/gvsoc-soft-hier-je.md):

| Upstream mechanism                                                                                                                                                                  | Where                                   |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| One `hbm_plan` entry per tensor (`addr`, `shape`, `view`); producer and consumer use the same address                                                                               | `normal_llm_plan.py`                    |
| Space A for activations; space B for weights, residual stream (`layer_input`), K, V and q RoPE tables. Two HBM edges: A on the first, B on the second; one edge: both stacked on it | `reoffset_hbm_plans`                    |
| `q/k/v_proj` write head-major through `resha_z_to` (TALL, `resha_z_to_m = tokens x heads`); `o_proj` reads attention's output through `resha_x_from`                                | `normal_llm_plan.py:227-466`            |
| RoPE on head-major data with its own kernel (`view_enable`, `view_n = head_dim`), in place                                                                                          | `normal_llm_plan.py:343-395`, `sw/RoPE` |
| Residual add as Activation `none` with a full-size bias, in place                                                                                                                   | `normal_llm_plan.py:472-487`            |
| Gate and up as two separate products                                                                                                                                                | `normal_llm_plan.py:532-575`            |
| Decode attention reads `seq + cached` keys from K, V sized for `seq`: no KV append is modelled                                                                                      | `normal_llm_plan.py:972`                |
| GEMM tiles from `opt()` (fixed 128); the reshape asserts are checked after                                                                                                          | `softhier_engine.py:129-190`            |

Alternatives considered: all tensors on one edge (simplest; streaming operators share one edge's 8 channels), the per-kernel rule plus counted copies, and folding the head permutes into neighbouring operators or into FlatAttention's loads (kernel changes; left to whole-graph optimisation).

## Decision
**The stage-1 baseline deploys SmolVLA the way upstream deploys an LLM**, so the baseline is a result aligned with upstream's method (owner, 2026-11-25). Rule, with the details in the stage-1 spec §4.3 item 3:

```
            space A (west)                      space B (south)
            activations, scratch                weights, residual, K/V, tables

 residual ──norm──> h ──q_proj(Z_TO)──> Q (head,seq,d) ──┐
   (B)               └──k/v_proj(Z_TO)────────────────────┼──> K, V (head,seq,d)
                                                         v
                          FlatAttention: Q (A), K/V (B) ──> O (head,seq,d) (A)
                                                         |
          o_proj(X_FROM) <───────────────────────────────┘
               └──> attn_out (A) ──residual add, in place──> residual (B)
```

- **Placement:** one address per tensor; space A (activations) on west, space B (weights, residual stream, K and V, RoPE tables) on south; 64 KiB alignment. Operators without a counterpart in upstream's plan (vision biases, patch embedding, pixel shuffle and connector, expert time MLP, action projections, Euler update, cross-attention K/V) extend the same rule; the owner confirmed each.
- **Layout:** head-major attention operands through the GEMM reshape options (`Z_TO` on q/k/v, `X_FROM` on o and on cross-attention K/V projections), no reshape operator. KV concatenation for expert self-attention is not modelled, as in upstream.
- **Scope:** the plan level and the kernel selection both follow upstream: GEMM settings from `opt()` (its one or two settings simulated, the faster kept), FlatAttention's setting from `attn_auto.py`, and the kernels upstream's plan names. Where upstream's rule gives no valid run, the smallest change to that rule is made and recorded. Our own sweeps are reported next to the baseline as a comparison, to estimate what kernel tuning gains. In detail:

| Item                                                                                     | Baseline (upstream rule)                                                                                                                          | Comparison                            |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| GEMM settings                                                                            | `opt()`; reshaped products shrink the tile to the chunk (64)                                                                                      | our sweep                             |
| FlatAttention setting                                                                    | `attn_auto.py` `opt()`; nearest valid setting if it fails the check                                                                               | our sweep                             |
| Fused expert `qkv_proj`, `mlp_gateup`                                                    | split into separate products                                                                                                                      | fused `mlp_gateup` with `Z_TO`        |
| Residual add                                                                             | Activation `none` with a full-size bias                                                                                                           | Eltwise `add`                         |
| Vision q/k/v bias on head-major data                                                     | Activation `none` with a full-size head-major bias                                                                                                | none                                  |
| RoPE                                                                                     | upstream's RoPE kernel (view mode); SmolVLA's half-split pairs map to its adjacent pairs by an offline per-head column permutation of W_q and W_k | Eltwise RoPE                          |
| Operators without an upstream kernel (LayerNorm, GELU, bias, scale, axpy, pixel shuffle) | our kernel at default parameters                                                                                                                  | tuned (for example pipelined Eltwise) |
| Transposed GEMM settings                                                                 | dropped: their X^T and Z^T layouts would need copies                                                                                              | none                                  |
| Explorer preset                                                                          | the W1 preset is replaced by the result                                                                                                           |                                       |

This supersedes the 2026-11-19 per-kernel placement rule.

## Why
- A baseline deployed with upstream's own method can be compared with upstream's results and is free of layout copies that upstream does not have.
- Upstream's plan already gives every tensor one place, so producers and consumers agree on placement and layout by construction; the GEMM reshape options exist in the kernel for this purpose.
- Head dimension 64 breaks one upstream assumption: `opt()`'s fixed tile 128 violates the reshape asserts (chunk must be at least the tile), so GEMM settings for reshaped products are swept with tile at most 64 instead of copied from `opt()`.
- Revisit for whole-graph optimisation: other placements (both edges per stream, striping) and folding permutes into neighbouring kernels are out of the baseline by this decision.

## Open questions
- Whether the head-block stride (the GEMM's padded M) can match every attention's padded length without extra padding work for the expert products (M = 50 padded to 64).
- The time cost of tile at most 64 on the reshaped products, of the q/k/v split, and of the full-size bias reads: not measured yet.
- KV concatenation stays unmodelled; a later stage needs either a copy or an attention kernel that reads two key segments. Settled for stage-1 W1 by [decision 2026-12-02](2026-12-02-w1-plan-no-expert-kv-concat.md): not modelled, as upstream.
