# StreamDFP · 面向磁盘故障预测的大语言模型扩展

[English](README.md) · **简体中文** · [评估报告](docs/reports/llm_robust_eval_report_v4_merged_all12.md) · [复现指南](docs/guides/PUBLIC_REPRODUCIBILITY.md) · [GPL v3](LICENSE)

**哪些磁盘型号能从大语言模型提取的特征中受益？** 本项目基于 [shujiehan/StreamDFP](https://github.com/shujiehan/StreamDFP)。针对每个型号，我们沿用上游的 Python 预处理和 Java/MOA 仿真流程做两组实验。其中一组额外使用大语言模型（LLM）从 SMART 监测数据的时间窗口中离线提取的异常事件和可能的故障原因。

扩展部分将提取结果与规则结合，评估不同的特征组合，并逐型号决定是否保留原始基线。实验衡量的是故障预测效果。模型给出的故障原因仍是假设，尚未经过物理验证。

## 不同型号的实验结果

[评估报告](docs/reports/llm_robust_eval_report_v4_merged_all12.md)中，**12 个 HDD 型号有 8 个达到 LLM 特征的启用条件，另外 4 个保留基线**。启用条件要求故障召回率不低于基线，且准确率降幅不超过 1 个百分点。

| HDD 型号标识 | 基线召回率 | 加入 LLM 后的召回率 | 准确率变化（百分点） | 策略 |
| --- | ---: | ---: | ---: | --- |
| `st3000dm001` | 35.73% | 63.74% | +0.66 | 启用 |
| `hds5c3030ala630` | 95.00% | 65.00% | +9.77 | 保留基线 |
| `hitachihds5c4040ale630` | 0.00% | 0.00% | 0.00 | 启用（持平） |

第二个型号虽然准确率上升，却漏掉了更多故障。第三个型号符合启用条件，但两种方法都没有检出故障。判断预测效果是否改善时，请结合[故障样本数和未定义指标说明](docs/reports/llm_vs_nollm_metrics_all12_summary.md)一起看。

HDD 评估覆盖 2014 年 9 月 1 日至 11 月 9 日。文件名中带有 `all12` 的合并报告另含一项 [MC1 SSD 试验](docs/tables/mc1_phase3_comparison_stratified_v2_20260323.csv)，其采样方式不同，应单独解读。报告列出各型号在本次实验中选出的最佳配置。换用新型号或新时间段时，需要重新评估。

[指标定义](docs/guides/framework_v1_metric_contract.md) · [型号策略表](docs/reports/cross_model_policy_registry_v1_all12.md) · [CSV 数据表](docs/tables/README.md) · [实验设计](docs/reports/cross_model_llm_framework_v1_final.md)

## 实验流程

```mermaid
flowchart TD
    A["每日 SMART 记录"] --> B["StreamDFP 基线"]
    A --> C["窗口摘要与规则证据"]
    C --> D["LLM 离线抽取"]
    D --> E["筛选特征并重新运行 StreamDFP"]
    B --> F["逐型号比较召回率和准确率"]
    E --> F
    F --> G["启用 LLM 特征或保留基线"]
```

1. **建立基线。** [Python 预处理程序](pyloader/run.py)为样本打标签并生成 ARFF 文件。[Java 仿真程序](simulate/)通过 [MOA](moa/) 运行流式分类器，[解析脚本](parse.py)将仿真日志转为 CSV。
2. **生成摘要并抽取特征。** [阶段一](llm/window_to_text.py)汇总滑动窗口数据。[阶段二](llm/llm_offline_extract.py)缓存结构化事件、置信度和故障原因标签，证据不足时可标为 `unknown`。本地默认使用 `Qwen3-4B-Instruct-2507` 和零样本提示词。[模型对比实验](docs/tables/qwen3_instruct_vs_qwen35_4b_vs_qwen35_plus_comparison_20260315.csv)还包含可选的 Qwen3.5-Plus API。
3. **重新评估。** [阶段三](scripts/run_framework_v1_phase3_grid.sh)在生成 ARFF 之前测试不同的[缓存特征组合](llm/scripts/build_cache_variant.py)和规则阈值，再重新运行分类器。策略表用 `llm_enabled` 表示启用扩展，用 `nollm` 表示保留基线。

## 在本地查看工作流

在仓库根目录使用 Python 3.12 运行以下命令，即可列出已注册的工作流并检查工作目录。这一步无需数据集、模型权重或 GPU。

```bash
python ui/server.py --check
```

运行 `bash run_workbench.sh` 后访问 [127.0.0.1:8765](http://127.0.0.1:8765)，即可浏览[本地工作台](docs/guides/WORKBENCH_UI.md)。工作台可以直接启动实验，请先检查[工作流脚本](docs/guides/WORKFLOW_ALIASES.md)和环境配置。

> [!WARNING]
> 部分历史脚本会在任务结束后关闭主机。请使用文档列出的工作流入口，对支持该选项的任务明确设置 `AUTO_SHUTDOWN=0`。部分任务会覆盖已有输出，建议在新的工作副本中运行。

## 运行 HI7 基线

准备 Linux Bash、Python 3.12、JDK 8 和 Maven。将 2014 年按日保存的 Backblaze 格式 SMART CSV 文件放在 `data/data_2014/2014/`，其中应包含 `Hitachi HDS722020ALA330` 的记录。数据集和模型权重均需另行准备。SSD 工作流使用单独的阿里巴巴数据集。

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-public.txt
mvn -q -DskipTests package
bash workflows/classic/hi7-preprocess.sh
bash workflows/classic/hi7-train.sh
python parse.py hi7_example/example.txt
```

在 `hi7_example/example.csv` 查看解析结果。这个示例用于跑通基线流程。开展配对比较时，还需对齐两组实验的日期、磁盘型号、原始特征与仿真参数。

## 按型号校准 LLM 特征

在本地运行阶段二需要支持 CUDA 的 GPU、兼容的 vLLM 环境和本地模型权重。可使用 [LLM 依赖清单](requirements-llm-public.txt)或 [Conda 环境文件](environment-public.yml)，按[复现指南](docs/guides/PUBLIC_REPRODUCIBILITY.md)填写[本地路径配置](configs/public_repro.env.example)。每次实验应记录模型版本、日期范围、采样种子和 `RUN_TAG`。

- **新 HDD 型号。** 将 CSV 中的型号原文作为 `DISK_MODEL` 传给[新型号校准流程](workflows/llm/new-model-onboarding-calibration.sh)。流程会生成型号标识、筛选可用特征、建立事件映射并运行基线，默认最多使用 20,000 个窗口校准。更新策略表前，先检查 `llm/calibration/generated/` 下的建议。
- **已有 HDD 型号。** [单型号试验](workflows/llm/pilot20k-single-model-calibration.sh)使用脚本支持的 `MODEL_KEY`。运行网格搜索前，先检查输入文件和该型号的基线 CSV。
- **历史实验。** 仓库保留了[基线快照](docs/tables/framework_v1_baseline_lock.csv)，但未收录阶段零所需的原始输入和部分中间网格结果。仅凭现有报告无法完整重现每一次历史实验。

[文档索引](docs/README.md) · [仓库结构](docs/guides/REPOSITORY_LAYOUT.md) · [研究档案](docs/archive/README.md)
