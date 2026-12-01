# BLADE — ISSTA 2026

[Introduction](#introduction) · [Reproduce](#reproduce) · [Dataset](#dataset) · [Citation](#citation)

## Introduction

BLADE detects third-party libraries (TPLs) reused in compiled C/C++ binaries. It retrieves
candidate libraries by string and symbol feature matching, then uses an LLM to verify each
candidate against structured evidence.

This branch is frozen at the version used in the ISSTA 2026 paper
*Beyond Similarity Scores: Evidence-Based Third-Party Library Detection for C/C++ Binaries*
(ACM SIGSOFT Distinguished Paper Award). The latest BLADE is on
[`main`](https://github.com/OpenBinarySCA/blade/tree/main).

Code: `app/` (BLADE), `evaluation_runner.py` (experiments), `evaluation/` and `reproduce.py`
(evaluation), `data_management/benchmark_management/` (benchmark construction).

## Reproduce

| Goal | Needs | How |
|------|-------|-----|
| Recompute the paper's tables and figure | Python 3.11+ | `python3 reproduce.py` |
| Re-run the experiments | Benchmark binaries, TPL database, LLM API key | [REPRODUCE.md, step 2](REPRODUCE.md#2-re-run-the-experiments) |
| Rebuild the benchmark | Conan 2.x, GCC, Clang, AArch64 toolchain | [REPRODUCE.md, step 1](REPRODUCE.md#1-rebuild-the-benchmark) |

The experiment results used in the paper are included, so the first row needs no download.

## Dataset

| Data | Size | Where |
|------|------|-------|
| Benchmark ground truth (3,403 binaries, 1,016 libraries) | 4 MB | [`data/benchmarks/conan_bench/conan_benchmark.json`](data/benchmarks/conan_bench/conan_benchmark.json) |
| Experiment results (Tables 3–5, Figure 10) | 3 MB | [`data/benchmarks/*/results/`](data/benchmarks) |
| Benchmark binaries | 1.5 GB | [Release `issta2026-data`][release] |
| TPL feature database snapshot | 3.4 GB, 2 parts | [Release `issta2026-data`][release] |
| In-vehicle dataset (Table 5) | – | Proprietary, not distributed; its aggregate result is included |

Download from the repository root:

```bash
R=https://github.com/OpenBinarySCA/blade/releases/download/issta2026-data

# Benchmark binaries -> data/benchmarks/conan_bench/test_cases/
(cd data/benchmarks/conan_bench && curl -LO $R/conan_benchmark_test_cases_3403.zip && unzip conan_benchmark_test_cases_3403.zip)

# TPL database snapshot -> tpl_data_backup_tpl_20260130_232125.sql (27.9 GB)
F=tpl_data_backup_tpl_20260130_232125.sql.zip
curl -LO $R/$F.part1 && curl -LO $R/$F.part2
cat $F.part1 $F.part2 > $F
shasum -a 256 $F    # 8ab4badb447b1b2d20a1e517c99f1a96be35ad1025798feac0993c496e76b79d
unzip $F
```

[release]: https://github.com/OpenBinarySCA/blade/releases/tag/issta2026-data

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
