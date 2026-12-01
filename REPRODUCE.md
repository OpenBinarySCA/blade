# Reproducing the ISSTA 2026 results

1. [Recompute the paper's results](#1-recompute-the-papers-results): from the included results, no download needed
2. [Re-run the experiments](#2-re-run-the-experiments): needs the dataset, the TPL database and an LLM API key
3. [Regenerate the dataset](#3-regenerate-the-dataset): optional

## 1. Recompute the paper's results

Python 3.11+, standard library only (matplotlib is optional, for the Figure 10 PNG):

```bash
python3 reproduce.py                  # Tables 2–5
python3 reproduce.py --scope full     # also Figure 10, exclusion and error analysis
python3 reproduce.py --only table4    # a single table
```

| Paper item | Result |
|------------|--------|
| Table 3 BLADE-G5, exclusion and error analysis | `conan_bench/results/gpt-5/` |
| Table 3 BLADE-G5m, Table 4 (BLADE) | `conan_bench/results/gpt-5-mini/` |
| Table 3 BLADE-G4.1 | `conan_bench/results/gpt-4.1/` |
| Table 3 BLADE-OSS | `conan_bench/results/gpt-oss-120b/` |
| Table 3 baselines | `conan_bench/results/baselines/` |
| Table 4 w/o Structured Evidence | `conan_bench/results/wo_structured_evidence/` |
| Table 4 w/o Category-Guided Verification | `conan_bench/results/wo_category_guided_verification/` |
| Table 4 w/o Verification, Figure 10 | `conan_bench/results/retrieval_only/` |
| Table 5 | `car_bench/results/gpt-5/` |

All paths are under `data/benchmarks/`.

## 2. Re-run the experiments

### Data

Download the dataset and the TPL database from the
[issta2026-data release](https://github.com/OpenBinarySCA/blade/releases/tag/issta2026-data).
From the repository root:

```bash
R=https://github.com/OpenBinarySCA/blade/releases/download/issta2026-data
curl -L -O $R/blade-dataset.zip -O $R/blade-tpl-database.sql.zip.part1 -O $R/blade-tpl-database.sql.zip.part2

unzip blade-dataset.zip -d data/benchmarks/conan_bench/   # -> data/benchmarks/conan_bench/test_cases/
cat blade-tpl-database.sql.zip.part1 blade-tpl-database.sql.zip.part2 > blade-tpl-database.sql.zip
unzip blade-tpl-database.sql.zip                          # -> tpl_data_backup_tpl_20260130_232125.sql
```

### Environment

```bash
brew install lzo                    # or: apt install liblzo2-dev
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

In `.env`, set the database connection and the LLM:

```bash
POSTGRES_HOST=localhost
POSTGRES_PORT=5466
POSTGRES_USERNAME=tpl_data
POSTGRES_PASSWORD=tpl_data
POSTGRES_DATABASE=tpl_data

LLM_PROVIDER=openai
LLM_MODEL_ID=gpt-5
OPENAI_API_KEY=...
# OPENROUTER_API_KEY=...   # for gpt-oss-120b
```

### TPL database

```bash
scripts/deploy_debug_infra.sh
scripts/restore_tpl_data.sh --debug tpl_data_backup_tpl_20260130_232125.sql
```

### Run

| Paper item | `LLM_PROVIDER` / `LLM_MODEL_ID` | Command |
|------------|---------------------------------|---------|
| Table 3 BLADE-G5 | `openai` / `gpt-5` | `python evaluation_runner.py conan` |
| Table 3 BLADE-G5m | `openai` / `gpt-5-mini` | `python evaluation_runner.py conan` |
| Table 3 BLADE-G4.1 | `openai` / `gpt-4.1` | `python evaluation_runner.py conan` |
| Table 3 BLADE-OSS | `openrouter` / `openai/gpt-oss-120b` | `python evaluation_runner.py conan` |
| Table 4 ablations | `openai` / `gpt-5-mini` | `python evaluation_runner.py ablation` |
| Table 4 w/o Verification, Figure 10 | any | `python evaluation_runner.py topn` |

Results are written to `data/benchmarks/<benchmark>/runs/<model or experiment>/<timestamp>/`.
LLM outputs are not fully deterministic, so re-runs give results close to the reported ones.
Table 5 uses an in-vehicle dataset that is not released.

## 3. Regenerate the dataset

Only needed to regenerate `blade-dataset.zip` from Conan packages (Ubuntu 22.04, Conan 2.x, GCC 11,
Clang and the AArch64 cross toolchain). From the repository root:

```bash
M=data_management.benchmark_management.conan_benchmark_generation
python -m $M.conan_libs_builder.batch_build_conan_libs  # build the libraries under the three configurations
python -m $M.compiled_files_parser                      # collect binaries and dependency metadata
python -m $M.conan_benchmark_generater                  # derive library-reuse labels
python -m $M.conan_benchmark_converter                  # convert to the benchmark format
python -m $M.conan_benchmark_copyer                     # copy and strip binaries into data/benchmarks/conan_bench/test_cases/
```

See [`conan_benchmark_generation/README.md`](data_management/benchmark_management/conan_benchmark_generation/README.md)
for setup details.
