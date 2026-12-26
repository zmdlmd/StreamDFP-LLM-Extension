# Public Reproducibility Guide

This guide covers two paths through the research extension of [shujiehan/StreamDFP](https://github.com/shujiehan/StreamDFP). Run each section from the repository root with Bash on Linux unless otherwise indicated.

1. The upstream StreamDFP preprocessing + Java simulation pipeline for HDD/SSD baselines.
2. The `framework_v1` extension workflow for LLM-based summary generation, root-cause extraction, and Phase3 policy evaluation.

The repo does not ship raw datasets or downloaded model weights. Reproduction means rebuilding generated artifacts from public data plus local model checkpoints.

## Inspect the checkout

With Python 3.12, run `python ui/server.py --check` to list workflows and verify their working directories. This check does not train a model or require SMART data.

> [!WARNING]
> Use a fresh working copy. Some workflows replace previous output directories. Some historical launchers can shut down the host at the end of a job. Check the local configuration and use `AUTO_SHUTDOWN=0` for launchers that support it.

## 1. Environment

### Option A · Conda with local LLM support

```bash
conda env create -f environment-public.yml
conda activate streamdfp-public
```

### Option B · pip with a separate JDK and Maven installation

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-public.txt
# Only for local LLM extraction
python -m pip install -r requirements-llm-public.txt
```

Notes:

- The versions above match the environment used for the recent public cleanup.
- LLM Phase2 requires a CUDA-capable GPU plus a `vllm`-compatible runtime.
- Java build requires JDK 8 and Maven.

## 2. Build Java Artifacts

```bash
mvn -q -DskipTests package
```

Expected outputs:

- `simulate/target/simulate-2019.01.0-SNAPSHOT.jar`
- `moa/target/moa-2019.01.0-SNAPSHOT.jar`

## 3. Prepare Data

Current scripts expect the HDD dataset under:

```text
data/data_2014/2014/
```

The public reproducibility path assumes Backblaze-style daily SMART CSV files are placed there. Feature lists and event mappings are already in the repository:

- `pyloader/features_erg/hi7_all.txt`
- `llm/event_mapping_hi7.yaml`
- `llm/event_mappings/models_7_20140901_20141109/`
- `llm/event_mappings/batch7_20140901_20141109/`

For the classic HI7 baseline, use the default location above and skip to section 6. Include records for `Hitachi HDS722020ALA330`. The `hi7` loader accepts a separate `DATA_PATH` override with a trailing slash.

## 4. Download a Qwen Model

Recommended local base model: `Qwen3-4B-Instruct-2507`.

Example with ModelScope:

```python
from modelscope import snapshot_download
snapshot_download(
    "Qwen/Qwen3-4B-Instruct-2507",
    local_dir="/absolute/path/to/models/Qwen/Qwen3-4B-Instruct-2507"
)
```

You can then point `MODEL_PATH` to that local directory.

## 5. Load Public Config Defaults

Copy the example config and edit the absolute paths:

```bash
cp -n configs/public_repro.env.example configs/public_repro.env
```

Review the copied shell file before sourcing it. Set the absolute paths and a fresh run tag, then load it in the current shell.

```bash
source configs/public_repro.env
```

The example file centralizes:

- repository root
- HDD data root
- feature list path
- model checkpoint path
- pilot window count
- Phase2/Phase3 run tags

Main public workflow scripts now infer `ROOT` from their own location by default. If you place model checkpoints in a sibling directory such as `../models/Qwen/...`, the default `MODEL_PATH` resolution also matches that layout.

## 6. Reproduce the Classic Pipeline

The HI7 example runs preprocessing, Adaptive Random Forest simulation and metric parsing. To inspect the loader options first, run `(cd pyloader && python run.py -h)`.

```bash
bash workflows/classic/hi7-preprocess.sh
bash workflows/classic/hi7-train.sh
python parse.py hi7_example/example.txt
```

Inspect `hi7_example/example.csv`. This example uses its own simulation settings. The paired Phase 3 grids expect separate model-specific baselines. See [classic workflows](../../workflows/classic/) for regression, transfer and SSD entry points.

## 7. Reproduce the LLM-Enhanced Pipeline

### Path A: core `framework_v1` stages

```bash
source configs/public_repro.env
PHASE=1 bash scripts/run_cross_model_llm_framework_v1.sh
PHASE=2 bash scripts/run_cross_model_llm_framework_v1.sh
```

Phase 1 checks up to 32 windows each for `ST3000DM001` and `HGST HMS5C4040BLE640`. Phase 2 prepares its own inputs by default and uses the configured LLM checkpoint. Inspect [the core grid](../../scripts/run_framework_v1_phase3_grid.sh) for the separate Phase 3 execution and its required baseline CSV paths.

The historical Phase 0 expects `docs/llm_robust_eval_report_v2.csv`, which is absent from the public tree. Skip that phase and the default `PHASE=all` on a fresh checkout. The [retained baseline snapshot](../tables/framework_v1_baseline_lock.csv) is available for inspection.

The main settings are

- `ROOT`
- `MODEL_PATH`
- `DATA_ROOT_HDD`
- `FEATURES_HDD`
- `REF_START`, `REF_END`
- `OUT_START`, `OUT_END`
- `RUN_TAG`

### Path B: 12-model `pilot20k` Phase2 + Phase3

This batch assumes existing window JSONL files, reference JSON files and event mappings for the 12 HDD models. Phase 3 also needs a matching baseline CSV for every model. Path A alone prepares only a subset. For a new model without these artifacts, see Path C.

Run Phase 2 with automatic shutdown disabled.

```bash
source configs/public_repro.env
export AUTO_SHUTDOWN=0
bash workflows/llm/pilot20k-phase2-all12.sh
```

After verifying the caches, start Phase 3 with matching run tags.

```bash
source configs/public_repro.env
PHASE3_RUN_TAG="$RUN_TAG" \
PHASE3_TAG_SUFFIX="$PHASE3_TAG_SUFFIX" \
bash scripts/run_phase3_all_pilot20k_qwen35.sh
```

Key generated outputs:

- Phase1 inputs:
  - `llm/framework_v1/window_text_*.jsonl`
  - `llm/framework_v1/reference_*.json`
- Phase2 caches:
  - `llm/framework_v1/cache_*.jsonl`
  - `logs/framework_v1/phase2_*.log`
- Phase3 summaries:
  - `docs/prearff_grid_*.csv`
  - `docs/prearff_grid_*.md`

These files are intentionally ignored by Git because they are meant to be regenerated.

### Path C: new-model `pilot20k` calibration branch

Use this branch when a disk model is not yet part of the retained policy registry.

Recommended order:

1. Provide the raw `DISK_MODEL` name as it appears in the HDD CSV data.
2. Let the onboarding workflow derive the normalized `model_key`, build the feature contract, generate the event mapping, and run the classic no-LLM baseline automatically.
3. Use the same workflow to generate `pilot20k` Phase1 inputs, then run Phase2 extraction and Phase3 grid search for that model.
4. Compare the best LLM result against the no-LLM baseline with the same acceptance guards used by the retained registry.
5. Only after passing the guard, review the generated policy suggestion and promote it into the retained policy registry if desired.

Replace the example value below with the exact model name in your CSV. The workflow recreates model-specific train and test directories and defaults to a Java heap limit of `40g`. Review `JAVA_XMX` and the output paths first.

```bash
DISK_MODEL="ST4000DX000" \
bash workflows/llm/new-model-onboarding-calibration.sh
```

This wrapper derives the normalized `model_key`, builds the feature contract, generates an event mapping, runs a no-LLM baseline, performs Phase2 extraction, runs Phase3 calibration, and writes a suggested policy file under `llm/calibration/generated/`.

## 8. Minimal Smoke Checks

Python smoke test:

```bash
python -m unittest llm.tests.test_profile_and_fewshot
```

Schema validation example:

```bash
python llm/scripts/validate_summary_schema.py \
  --window_text_path llm/framework_v1/window_text_st3000dm001_schema32.jsonl \
  --max_rows 32
```

## 9. Public Repo Recommendations

- Keep source, scripts, and `docs/` in Git.
- Keep `data/`, `logs/`, `share_demo/`, generated caches, and generated result folders out of Git.
- Use release assets or external storage if you need to publish a ready-made demo package.
- Prefer documenting exact `RUN_TAG`, model version, and date window in every experiment note.

## 10. Known Constraints

- The Java side depends on Maven and JDK 8.
- The LLM side depends on GPU availability and `vllm` compatibility.
- Some historical scripts assume local paths or generated inputs from earlier runs. Check the wrapper and the underlying script for the selected model.
