# BLADE — ISSTA 2026

## Introduction

BLADE detects third-party libraries (TPLs) reused in compiled C/C++ binaries. It retrieves candidate libraries by matching string and symbol features, then uses an LLM to verify each candidate against structured evidence.

This branch contains the code, data and results of the ISSTA 2026 paper *Beyond Similarity Scores: Evidence-Based Third-Party Library Detection for C/C++ Binaries* ([DOI](https://doi.org/10.1145/3832125)), which received an ACM SIGSOFT Distinguished Paper Award.

For the latest version of BLADE, see the [main](https://github.com/OpenBinarySCA/blade/tree/main) branch.

If you have any questions, feel free to contact [Chengyue Liu](https://chengyueliu.github.io/).

## Reproduce

| Goal | Needs | Guide |
|------|-------|-------|
| Recompute the paper's results | Python 3.11+ | [Step 1](REPRODUCE.md#1-recompute-the-papers-results) |
| Re-run the experiments | Dataset, TPL database, LLM API key | [Step 2](REPRODUCE.md#2-re-run-the-experiments) |
| Regenerate the dataset | Conan 2.x, GCC, Clang, AArch64 toolchain | [Step 3](REPRODUCE.md#3-regenerate-the-dataset) |

## Dataset

| Data | Download | Zipped | Unzipped | Note |
|------|----------|--------|----------|------|
| Dataset | [blade-dataset.zip][dataset] | 1.5 GB | 4.4 GB | |
| Ground truth | [blade-ground-truth.zip][gt] | 0.4 MB | 4.1 MB | Also in this repository |
| TPL database | [blade-tpl-database.sql.zip.part1][db1]<br>[blade-tpl-database.sql.zip.part2][db2] | 3.4 GB | 27.9 GB | Join the two parts before unzipping (see Note 1) |
| Experiment results | [blade-experiment-results.zip][results] | 0.9 MB | 2.8 MB | Also in this repository |

**Note 1: Joining the TPL database parts**

GitHub limits each release file to 2 GB, so the TPL database is split into two parts. Join them with the following command, then unzip:

```bash
cat blade-tpl-database.sql.zip.part1 blade-tpl-database.sql.zip.part2 > blade-tpl-database.sql.zip
unzip blade-tpl-database.sql.zip
```

**Note 2: In-vehicle dataset**

The in-vehicle dataset used in the paper contains proprietary data and will not be released.

[dataset]: https://github.com/OpenBinarySCA/blade/releases/download/issta2026-data/blade-dataset.zip
[gt]: https://github.com/OpenBinarySCA/blade/releases/download/issta2026-data/blade-ground-truth.zip
[db1]: https://github.com/OpenBinarySCA/blade/releases/download/issta2026-data/blade-tpl-database.sql.zip.part1
[db2]: https://github.com/OpenBinarySCA/blade/releases/download/issta2026-data/blade-tpl-database.sql.zip.part2
[results]: https://github.com/OpenBinarySCA/blade/releases/download/issta2026-data/blade-experiment-results.zip

## Citation

```bibtex
@article{liu2026blade,
  title     = {Beyond Similarity Scores: Evidence-Based Third-Party Library Detection for C/C++ Binaries},
  author    = {Liu, Chengyue and Xu, Zhengzi and Zhang, Lyuye and Wu, Jiahui and Li, Kaixuan and Liu, Yang},
  journal   = {Proceedings of the ACM on Software Engineering},
  volume    = {3},
  number    = {ISSTA},
  articleno = {ISSTA034},
  year      = {2026},
  doi       = {10.1145/3832125}
}
```

License: [PolyForm Noncommercial License 1.0.0](LICENSE)
