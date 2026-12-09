# FROST

Official repository for **Exemplar-Free Few-Shot Class-Incremental Learning with Frozen Statistics (FROST)**.

📄 **Paper:** [arXiv:2612.13285](https://arxiv.org/abs/2612.13285)

> **Code coming soon.** The code (configs, training scripts and reproduce launchers for every table in the paper) will be released here in the next few days. Watch or star the repository to be notified.

## Overview

FROST tackles exemplar-free few-shot class-incremental learning (FSCIL) with a frozen pretrained encoder and two complementary analytical memories built from frozen statistics:

- **CorrMem**: a class-balanced analytical ridge classifier on a random feature lift, updated from additive sufficient statistics, so no exemplars are stored.
- **ProtoMem**: one mean prototype per class.
- **Fusion**: a fixed combination of the two memories.

Benchmarks: ModelNet40, ShapeNet55, CO3D and cross-domain point-cloud protocols (→ ScanObjectNN, → CO3D), plus CUB-200, iNF200 and FGVC-Aircraft.

## Citation

```bibtex
@article{thengane2026frost,
  title   = {Exemplar-Free Few-Shot Class-Incremental Learning with Frozen Statistics},
  author  = {Thengane, Vishal and Zhu, Bin and Wang, Xilu and Li, Yunpeng and Phung, Son Lam and Bouzerdoum, Abdesselam and Zhu, Xiatian and He, Shengfeng},
  journal = {arXiv preprint arXiv:2612.13285},
  year    = {2026}
}
```

## License

[MIT](LICENSE)
