# resources/

One faithful note per external source, cited by the knowledge notes. Grouped by topic; tags `recent`, `low-evidence`, `first-party`, `community` mark evidence tier ([wiki-design decision 0004](../wiki-design/decisions/0004-evidence-tiers-for-fast-moving-vla-sources.md)). Add a topic folder when a new area is investigated.

- `models/` — 17 notes: the VLAs compared here (RT-2, OpenVLA, pi0, GR00T N1, SmolVLA, Helix, ...), their action representations, RL methods on top of VLAs, and the single-task imitation policies ACT and Diffusion Policy.
- `benchmarks/` — 1 note: VLABench, a simulation benchmark of 100 knowledge-, language- and long-horizon manipulation tasks with baseline results for VLAs, LLM workflows and VLMs.
- `hardware/` — no notes yet: tile-based, inter-core connected and dataflow AI chips as hardware.
- `co-optimization/` — 3 notes: fitting workloads to AI chips (compilers, layout, mapping, scheduling, cost models): a compiler for inter-core connected chips, layout selection in ML compilers, and real-time scheduling of colocated DNNs on a tile-based chip.
- `serving/` — 1 note: a workload characterization of VLA inference at batch size 1 (stage latency, roofline, DVFS on Jetson SoCs, closed-loop overlap).
- `surveys/` — 7 notes: surveys (VLA components, action tokenization, dual-system VLAs, world action models), tutorials (robot learning, flow matching and diffusion) and a community guide to embodied AI.
