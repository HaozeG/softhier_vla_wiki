# resources/hardware/

Sources on tile-based, inter-core connected and dataflow AI chips: their architecture, the compilers that target them and how workloads are mapped onto them, as opposed to measurements of VLA models on existing hardware (`serving/`).

- [Elk (Liu et al., UIUC and MSR)](elk-icca-compiler.md) — compiler for inter-core connected AI chips with HBM: trades per-core compute, inter-core traffic and off-chip loading; 94.84% of an ideal roofline on an IPU-POD4 emulator; MICRO 2025
- [Tensor Seeks Layout (Eisenhofer et al., TU Wien and Amazon)](tensor-seeks-layout.md) — layout selection as one objective (operator cost plus per-tensor conversions): NP-hard, exact treewidth DP and MaxSAT; on AWS Trainium the exact solver wins on dense transformers but loses where the cost model misses post-tiling DMA; arXiv 2608.21555
