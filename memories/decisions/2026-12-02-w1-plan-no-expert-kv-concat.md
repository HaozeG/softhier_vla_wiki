---
type: decision
tags: [stage-1, baseline, kv-cache, attention, expert, smolvla, upstream, deployment-plan]
sources: [https://github.com/gvsoc/gvsoc/blob/4610405c224859442b3af5f5b16c663623641997/implementation/scripts/llm/normal_llm_plan.py#L972, https://github.com/gvsoc/gvsoc/blob/4610405c224859442b3af5f5b16c663623641997/implementation/scripts/llm/deepseek_plan.py#L551, https://github.com/gvsoc/gvsoc/blob/4610405c224859442b3af5f5b16c663623641997/implementation/scripts/utils/softhier_engine.py#L751, https://github.com/gvsoc/gvsoc/tree/4610405c224859442b3af5f5b16c663623641997/implementation/sw, https://github.com/HaozeG/SoftHier-VLA/blob/c7ddfe77fdaa62357dc5286217d6096529a317c8/infra/workload-modeling/workload_modeling/deploy_plan.py]
defines: []
---
# Stage-1 W1 plan: expert self-attention KV concat not modelled, as upstream

## Context
The stage-1 baseline deploys SmolVLA with upstream's deployment method ([decision 2026-11-25](2026-11-25-stage1-baseline-upstream-deployment-plan.md)), whose open questions left the KV concatenation unmodelled. This decision settles it for stage 1.

What the concatenation is, read from lerobot's SmolVLA (`smolvlm_with_expert.py`, `forward_attn_layer`; local copy read 2026-12-02, lerobot revision not recorded):

```text
 prefix fill (once per call): each layer stores its post-RoPE K/V, 241 tokens
                                    |
 flow step (x10), expert self-attention layer (x8, layer_idx % 2 == 0):
   k_proj / v_proj (50 action tokens, 5 KV heads x 64) + RoPE
                                    |  append after the layer's cached 241 rows
                                    v
   K, V = [prefix 241 ; actions 50] = 291 keys  -->  attention (50 queries)
```

- 8 self-attention layers x 10 flow steps = 80 concatenations per call, each for K and V (`past_key_values.update`).
- Cross-attention layers do not concatenate: they read the cache back and project it (`cross_k_proj`, `cross_v_proj`).
- The model's other `torch.cat` calls need no copy operator under the plan: the prefix assembly (image, language, state embeddings) is row offsets in the prefix residual stream, and the action | time concatenation is the split time-MLP product.

Upstream at `soft_hier_je` `4610405` (read from the code, not run):

| Upstream part                             | KV append                                                                                                         | Source                                                                                                                                                                                                                                                             |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| dense plan, `normal_llm_plan.py` (decode) | none: `attn_k`, `attn_v` sized for the new tokens while `kv_sequence_length = seq + cached`                       | [normal_llm_plan.py:972](https://github.com/gvsoc/gvsoc/blob/4610405c224859442b3af5f5b16c663623641997/implementation/scripts/llm/normal_llm_plan.py#L972)                                                                                                          |
| DeepSeek plan, `deepseek_plan.py`         | a `split_concat` entry in `kernel_flow`                                                                           | [deepseek_plan.py:551](https://github.com/gvsoc/gvsoc/blob/4610405c224859442b3af5f5b16c663623641997/implementation/scripts/llm/deepseek_plan.py#L551)                                                                                                              |
| engine `split_concat()`                   | an unimplemented stub (its body is a to-do comment), returns runtime 0; `implementation/sw/` has no concat kernel | [softhier_engine.py:751](https://github.com/gvsoc/gvsoc/blob/4610405c224859442b3af5f5b16c663623641997/implementation/scripts/utils/softhier_engine.py#L751), [sw/](https://github.com/gvsoc/gvsoc/tree/4610405c224859442b3af5f5b16c663623641997/implementation/sw) |

So upstream times no KV concatenation in either plan.

In the project's plan (`deploy_plan.py` at [`c7ddfe7`](https://github.com/HaozeG/SoftHier-VLA/blob/c7ddfe77fdaa62357dc5286217d6096529a317c8/infra/workload-modeling/workload_modeling/deploy_plan.py)), the expert self-attention K/V projections write their own head-major tensor of 50 rows (`expert.k_self`, `expert.v_self`, row count free), while the self-attention kernel runs at the padded key length; nothing joins the two.

## Decision
The stage-1 W1 deployment plan does not model the expert self-attention KV concatenation, as upstream does not. No operator, time or data movement is added for it; the plan and the composed W1 time ([status](../status/stage-1-kernel-baseline-on-h1-smolvla.md)) stay as they are. Decided by the project owner on 2026-12-02.

Caveat recorded with the decision: the composed time is a sum of standalone kernel runs, each with its own preloaded inputs, so it is unaffected. A chained functional check of the plan (kernels run in sequence on one HBM image) would read wrong keys in expert self-attention: its K and V would hold the 50 action rows plus padding, not the 241 prefix rows, and attention has no mask.

## Why
- Stage 1's baseline follows upstream's deployment method ([decision 2026-11-25](2026-11-25-stage1-baseline-upstream-deployment-plan.md)); upstream times no KV concatenation, so modelling one would make the baseline differ from upstream's.
- Revisit when kernels are chained on one HBM image or outputs are checked across kernels: the concatenation (a copy, an append into a preallocated buffer, or an attention kernel that reads two key segments) is then needed for correct results.
