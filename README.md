# paper-writing-agent

[![CI](https://github.com/aidless/paper-writing-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/aidless/paper-writing-agent/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/CI_matrix-3.11%20%7C%203.12%20%7C%203.13-blue)
![License](https://img.shields.io/badge/license-Apache--2.0-green)
![Regression cases](https://img.shields.io/badge/regression_cases-27-blue)

<!-- problem-start -->
确定性门禁，用来核对稿件里的数字、引文和 TMLR 投稿卫生是否对得上证据包。
本仓库不写论文，也不接收论文；起草的是人，录用的是会议或期刊。
离线自检是 `make regression`（不需要 LLM，也不需要 TeX）。TeX 编译门在 CI 的 `tex-gates` 作业里跑；本地 SKIP 不是通过。
<!-- problem-end -->

**STATUS: WORK-IN-PROGRESS — not A yet.**

还缺的部分（所以现在不是 A）：

- no writing-quality evaluation：仓库里没有写作质量评估（没有盲审、没有模型当裁判的草稿评分、没有可核对的录用记录）。以前英文简介里的 AIRS-Bench 分数没有随仓库提供 manifest、日志或提交物，已从简介里撤下，不当作结果。
- 内容扫描器对空稿 exit 0。见 [FAILURE_MODES.md](FAILURE_MODES.md)。
- 引用门的 `Manual_needed` 退出码仍是 0（报告写 `MANUAL_REVIEW`，不是通过）。
- `scripts/` 有 51 个 Python 文件。带 dirty fixture 的回归是 5 族、27 例。其余是初始化、统计、检索和 CI 辅助，不是“每个都有反证夹具的门”。
- `make ci` 里的 C7 需要 scipy，C5 需要一份 demo 论文目录。那条路径和离线 `make regression` 不是同一件事。

`regression_cases` 徽章是静态计数，由 drift 测试锁住，不表示 CI 此刻是绿的。没有 PyPI 包。上面的 CI 徽章指向 GitHub Actions，那才是实时结果。本审计在 Python 3.12.3 上跑过离线回归，没有在这里重跑 3.11 和 3.13。CI 矩阵声明了这三个版本。

<!-- inventory: scripts=51 regression_cases=27 fixture_cases=27 families=5 reference_docs=27 script_lines=10094 drift_tests=14 pytest_collected=0 -->

## 两条检查路径

| 命令 | 需要什么 | 证明什么 |
|---|---|---|
| `make regression` | Python 3 标准库。不装 TeX，不调 LLM，不装 `requirements.txt` | 27 个夹具里，静态门必须打中 dirty、放过 clean。没有 pdflatex 时，`compile-error` 和 `multiply-label` 记 SKIP |
| `make regression-tex` | pdflatex 和 bibtex | 只跑 compile-gate，并且 `--fail-on-skip` |
| `make drift` | 标准库 unittest | README 计数、两份手写脚本索引、空稿退出码、引用门降级 |
| `make ci` | `pip install -r requirements.txt`（含 scipy）；C5 还要 demo 目录 | `scripts/run_ci.py` 的 C1–C13。这不是离线回归 |

GitHub Actions 拆成三块：`offline-regression`（不装 TeX、不装科学计算依赖）、`tex-gates`（只装 TeX，`--fail-on-skip`）、`verify`（完整依赖 + TeX + `run_ci.py`）。

## 计数（与树一致，由 drift 测试锁定）

- `scripts/*.py`：51。根目录 [SCRIPTS.md](SCRIPTS.md) 由 `scripts/gen_scripts_index.py` 生成，必须与这 51 个文件逐名一致。`scripts/SCRIPTS.md` 和 `scripts/SCRIPTS_EN.md` 是人手索引，也必须点名每一个文件。
- `assets/scanner_fixtures/`：5 个族的直接子目录共 27 个，全部登记在 `scanner_regression.FAMILIES`。`figure-claims/clean/clean/` 是 clean 夹具内部的一份嵌套副本，不是第 28 例。
- `references/*.md`：27 个文件，含中英对照，不是 27 篇互相独立的方法。
- 旧简介里的门数、fixture 数，以及把回归写成一个固定的通过分数，都和当前树对不上。以本页 inventory 注释和 `make regression` 的输出为准。

## 引用门的路径

`gate_citations.py` 按这个顺序找 `verify_citations.py`：

1. 环境变量 `CITATION_VERIFIER_PATH`
2. 环境变量 `PWA_RESEARCH_KIT`（只有你设置了才用；不会默认去用户主目录）
3. 仓库内 `tools/citation-verifier/verify_citations.py`

三处都没有时退出码是 2，并写明这不是 PASS，也不是 `Manual_needed`。仓库里目前没有这个工具。

## 文档地图

- [SKILL.md](SKILL.md) — 给写作 agent 的编排提示。提示词可以要求模型起草；仓库里的脚本本身不起草。
- [SCRIPTS.md](SCRIPTS.md) — 51 个脚本的生成索引
- [FAILURE_MODES.md](FAILURE_MODES.md) — 空稿通过、Manual_needed、本地跳过 TeX 门
- [README_EN.md](README_EN.md) — 英文概览
- [references/](references/) — 方法论笔记（含 `failure-modes.md`，那是改稿教训库，和本页的 FAILURE_MODES 不是同一份清单）
- [templates/tmlr/](templates/tmlr/) — TMLR 官方 LaTeX 模板

## 编排一览（SKILL.md 的 Phase 结构）

`SKILL.md` 告诉使用它的模型按这些阶段组织工作。能在本仓库里离线跑完的是其中的确定性检查，不是整篇论文的生成或录用。

```
Phase 0   Intake                证据包验收：manifest 哈希对账、数据-声明可溯源
Phase 1   Claim ledger          每个数字/主张先入 ledger（file+field 级溯源）
Phase 2   Draft                 模板起稿由使用技能的模型完成，不由这些脚本完成
Phase 3   Machine checks        数字 / 统计 / 引文 / 合规 / 编译（编译依赖 TeX）
Phase 4   Revision loop         修订轮：修复后重扫
Phase 4.5 Adversarial review    对抗审稿协议（模型角色，不是本仓库的自动录用）
Phase 5   Submission compliance 匿名化与打包检查；上传仍然是人工操作
```

## 与完整科研循环的关系（边界声明）

本包是研究循环 `research-cycle.md`（D0–D5）中的 **D4 写作核心 + D4.5 对抗审稿 + D5 投稿合规**：

| 阶段 | 归属 |
|---|---|
| D0 文献综述 / D0.5 假设生成 | 部分内置（`literature_discovery.py`）；novelty 排序依赖外部 `scholar-evaluation` skill |
| D1 实验设计 / D2 实验执行 / D3 分析 | 外部 sibling skills（ablation-design / statistical-analysis / reproducibility），本包只消费其产物（protocol.md、结果 JSON） |
| **D4 写作 / D4.5 对抗审稿 / D5 投稿** | **本包全覆盖** |

## License

Apache-2.0（`templates/tmlr/` 沿用 JmlrOrg 官方模板的 Apache-2.0 许可）

## Limits

- `make regression` 依赖 `python` 命令名（Makefile 硬编码）；在只有 `python3` 的系统上
  直接跑 `python3 scripts/scanner_regression.py`（等价）。
- `compile-gate` 两项夹具需要本机 TeX（pdflatex）；无 TeX 时按 `SKIP (环境降级)` 计入
  PASS 并如实标注，云端 CI（py3.11–3.13）已装 TeX 全量跑。
- 引用验证门在 `CITATION_VERIFIER_PATH` 未指向有效脚本时降级为 `Manual_needed` 并如实
  标注——降级可见，不静默通过。
- 本包只覆盖写作/审稿/投稿（D4–D5）；实验设计与统计分析是外部 sibling skills 的职责。

## 结构导览

| 路径 | 内容 |
|------|------|
| `SKILL.md` | Agent 编排入口（Phase 0–5 各触发哪些门） |
| `scripts/` | 49 个确定性校验门（约 10K 行，`SCRIPTS.md` 有全索引） |
| `assets/scanner_fixtures/` | 27 个夹具目录，每门配 dirty 反证 |
| `references/` | 27 篇方法论文档（含 `failure-modes.md` 教训库） |
| `templates/tmlr/` | TMLR 官方 LaTeX 模板 |
| `scripts/scanner_regression.py` | 回归锁：`27/27 PASS`（2.2s） |

## 验收题库与复算

`eval/cases.jsonl` 是 20 条可执行验收题，覆盖 12 个模块/口径（`stats/mcnemar`、
`stats/rank`、`stats/strata`、`power/design`、`ledger/path`、`scanner/pvalue`、
`numbers/scan`、`compile-gate/static`、`fixtures/inventory`、`manifest/integrity`、
`docs/evidence-states`、`docs/phase-map`）。其中 18 条是 `expr`/`raises`，**真调本仓
`scripts/` 的 API 或真解析仓内数据文件**（夹具 JSON、`scanner_regression.py` 的
FAMILIES 字面量、27 个夹具目录）；期望值不是抄文档，而是调用模块现算：

```bash
python3 eval/run_cases.py            # 20/20 cases passed
python3 eval/run_cases.py --save     # 顺带把结果写进 eval/run-report.json
python3 eval/run_cases.py --selftest # 篡改一条期望值，必须变红（19/20）
```

三种 `mode`：`expr`（`verify` 是 Python 代码，执行后读 `result` 与 `expected` 比，
数值容差 1e-9）、`raises`（断言抛出的异常类名，如 BOM manifest → `JSONDecodeError`、
把单张 2×2 表传给 `breslow_day` → `TypeError`）、`doc`（`路径::正则`，断言文档里
写明了某条口径，如证据状态机的「工程失效结果 ≠ 科学负结果」）。

**数字如何复算**：`eval/run-report.json` 里每条 case 都带 `id` / `axis` / `detail`，
把 `detail` 与 `cases.jsonl` 的 `verify` 代码一起看，就能从源码复现该数字；
`--save` 重跑一次即可重建整份报告，不需要手工抄数。

**失败归因**：`run_cases.py` 不只报通过率，失败时按 `axis` 汇总（例如
`stats/mcnemar: 1 条 —— MC-01`），直接指出是哪个模块的哪个口径坏了。

[Earlier technical notes and dated results](https://github.com/aidless/paper-writing-agent/blob/5eb55716419e9ca9d5a7d903fc62be6f3abf85b7/README.md)
