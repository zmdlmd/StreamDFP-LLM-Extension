# StreamDFP · LLM extension for disk failure prediction

**English** · [简体中文](README.zh-CN.md) · [Evaluation report](docs/reports/llm_robust_eval_report_v4_merged_all12.md) · [Reproduction guide](docs/guides/PUBLIC_REPRODUCIBILITY.md) · [GPL v3](LICENSE)

**When do language model features help predict disk failures?** This research extension of [shujiehan/StreamDFP](https://github.com/shujiehan/StreamDFP) compares two runs for each drive model. Both use the upstream Python preprocessing and Java/MOA simulation pipeline. One also uses events and possible failure causes extracted offline from windows of SMART telemetry.

The extension combines these signals with rules, evaluates feature subsets and records when to keep the original baseline. The extracted causes are hypotheses. The experiments measure prediction quality, without validating physical causes of failure.

## Findings by drive model

In the [retained evaluation](docs/reports/llm_robust_eval_report_v4_merged_all12.md), **8 of 12 HDD models** met the criteria for enabling LLM features. The other **4 kept the baseline**. The policy requires failure recall at least as high as the baseline and allows accuracy to drop by at most 1 percentage point.

| HDD model key | Baseline recall | With LLM | Accuracy change (pp) | Decision |
| --- | ---: | ---: | ---: | --- |
| `st3000dm001` | 35.73% | 63.74% | +0.66 | Enable |
| `hds5c3030ala630` | 95.00% | 65.00% | +9.77 | Keep baseline |
| `hitachihds5c4040ale630` | 0.00% | 0.00% | 0.00 | Enable (tie) |

These examples show why accuracy alone can mislead. The second model missed more failures despite higher accuracy. The third met both thresholds while detecting no failures. Check [failure counts and undefined metrics](docs/reports/llm_vs_nollm_metrics_all12_summary.md) before interpreting a pass as an improvement.

The HDD evaluation covers 2014-09-01 through 2014-11-09. The file named `all12` also includes a [separate MC1 SSD pilot](docs/tables/mc1_phase3_comparison_stratified_v2_20260323.csv) with different sampling. The report gives the best configuration per model in these experiments. New drives and time periods need fresh evaluation.

[Metric definitions](docs/guides/framework_v1_metric_contract.md) · [Policy registry](docs/reports/cross_model_policy_registry_v1_all12.md) · [CSV tables](docs/tables/README.md) · [Experiment design](docs/reports/cross_model_llm_framework_v1_final.md)

## How the comparison works

```mermaid
flowchart TD
    A["Daily SMART records"] --> B["StreamDFP baseline"]
    A --> C["Window summaries and rule evidence"]
    C --> D["Offline LLM extraction"]
    D --> E["Select features and rerun StreamDFP"]
    B --> F["Compare recall and accuracy per drive model"]
    E --> F
    F --> G["Enable LLM features or keep the baseline"]
```

1. **Baseline.** [Python](pyloader/run.py) labels samples and writes ARFF files. [Java](simulate/) runs the stream classifier with [MOA](moa/). [The parser](parse.py) converts simulation logs to CSV.
2. **Summarize and extract.** [Phase 1](llm/window_to_text.py) summarizes sliding windows. [Phase 2](llm/llm_offline_extract.py) caches structured events, confidence and cause labels, including `unknown`. The default local configuration uses `Qwen3-4B-Instruct-2507` with zero-shot prompts. [Model comparisons](docs/tables/qwen3_instruct_vs_qwen35_4b_vs_qwen35_plus_comparison_20260315.csv) include the optional Qwen3.5-Plus API.
3. **Re-evaluate.** [Phase 3](scripts/run_framework_v1_phase3_grid.sh) tests [cache variants](llm/scripts/build_cache_variant.py) and rule thresholds before ARFF generation, then reruns the classifier. The registry records `llm_enabled` or `nollm` for each evaluated drive model.

## Explore locally

From the repository root, use Python 3.12 to list the registered workflows and check their working directories. This check needs no dataset, model weights or GPU.

```bash
python ui/server.py --check
```

To browse the [local workbench](docs/guides/WORKBENCH_UI.md), run `bash run_workbench.sh` and open [127.0.0.1:8765](http://127.0.0.1:8765). The workbench can launch real jobs. Review the [workflow wrappers](docs/guides/WORKFLOW_ALIASES.md) and environment settings before starting one.

> [!WARNING]
> Some historical scripts can shut down the host after a run. Use the documented wrappers and set `AUTO_SHUTDOWN=0` for jobs that support it. Use a fresh working copy for experiments because some jobs replace earlier outputs.

## Run the HI7 baseline

Use Bash on Linux, Python 3.12, JDK 8 and Maven. Supply Backblaze-style daily SMART CSVs for 2014 under `data/data_2014/2014/`, including records for `Hitachi HDS722020ALA330`. Datasets and checkpoints are external. The SSD workflows use a separate Alibaba dataset.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-public.txt
mvn -q -DskipTests package
bash workflows/classic/hi7-preprocess.sh
bash workflows/classic/hi7-train.sh
python parse.py hi7_example/example.txt
```

Check `hi7_example/example.csv` for the parsed results. This example exercises the baseline. A paired comparison requires matching dates, drive model, features and simulation settings on both runs.

## Calibrate LLM features

Local Phase 2 requires a CUDA GPU, compatible vLLM runtime and local checkpoint. Use [the LLM requirements](requirements-llm-public.txt) or [the Conda environment](environment-public.yml). Follow the [setup guide](docs/guides/PUBLIC_REPRODUCIBILITY.md) to configure [local paths](configs/public_repro.env.example). Record the checkpoint, dates, sampling seed and `RUN_TAG` for each run.

- **New HDD model.** Pass the exact CSV value as `DISK_MODEL` to the [onboarding workflow](workflows/llm/new-model-onboarding-calibration.sh). It derives the model key, selects usable features, maps events, runs the baseline and calibrates on up to 20,000 windows by default. Review the suggestion under `llm/calibration/generated/` before updating the registry.
- **Existing HDD model.** The [single-model pilot](workflows/llm/pilot20k-single-model-calibration.sh) takes a supported `MODEL_KEY`. Verify the required inputs and per-model baseline CSVs before running the grid.
- **Historical runs.** The [baseline snapshot](docs/tables/framework_v1_baseline_lock.csv) is available for inspection. The original Phase 0 input and some intermediate grids are absent from this checkout. The retained reports alone cannot reproduce every historical run.

[Documentation index](docs/README.md) · [Repository layout](docs/guides/REPOSITORY_LAYOUT.md) · [Research archive](docs/archive/README.md)
