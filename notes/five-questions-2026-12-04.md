# 五问：paper-writing-agent（2026-12-04） <!-- 来源: 本轮任务 m00001；日期 `date -Iseconds` → `2026-12-04T06:58:21-08:00` -->

题面唯一载体：`.agent-memory/prompts/five-questions.md`；骨架：`gsm8k-self-evolve/notes/five-questions-2026-12-04.md`；机器层基线：`.agent-memory/five-questions/paper-writing-agent.md`。本轮**只审不改**：未改项目源码/数据/配置，未 commit/push；唯一写入是本报告（产物）。

## verifier（本轮实跑：命令原文 + 关键输出原文） <!-- 来源: 下列每条行内的命令输出 -->

- `python3 scripts/resource-guard.py --check` → `EXIT=1`（命令输出，来源: `scripts/resource-guard.py`）。据此所有重活加 `nice -n 10` 且单命令 `timeout` ≤ `120s`（命令参数，来源: 本轮命令）。
- `git -C paper-writing-agent status --porcelain` → ` M .github/workflows/pr-checks.yml`、`?? .github/workflows/pr-checks.yml.bak-20261204T143554Z-before-ci-hardening`、`?? tests/`（命令输出，来源: `git -C paper-writing-agent status --porcelain`）。这是本轮开始前既有的并发工作树，非本轮改动；`git -C paper-writing-agent log -1 --format='%H %ci %s'` → `97b5c8601df4a05cef64ae8c3285791d2bf092f6 2026-11-14 01:08:04 -0800 chore(lint,hygiene): 清理未用导入/无占位 f-string（ruff F401/F541）+ 修 F821/F811 真缺陷；补 .gitattributes/.editorconfig/dependabot`（命令输出，来源: `git -C paper-writing-agent log -1`）。
- `cd paper-writing-agent && nice -n 10 timeout 110 python3 -m pytest -q` → `4 passed in 6.06s`、`PYTEST_EXIT=0`；`/usr/bin/time` → `wall=12.87 user=6.72 sys=2.12 maxrss=889308KB`（命令输出，来源: 本轮命令）。
- `cd paper-writing-agent && nice -n 10 timeout 100 python3 eval/run_cases.py` → `20/20 cases passed`、`EVAL_EXIT=0`、`wall=2.11 user=2.94 sys=0.24 maxrss=99144KB`（命令输出，来源: 本轮命令）；`eval/run_cases.py --selftest` → `19/20 cases passed`、`失败归因（按 axis）：stats/mcnemar: 1 条 —— MC-01`、`SELFTEST_EXIT=0`（命令输出，来源: 本轮命令）。反证能红，门有效（判据来自 `.agent-memory/prompts/five-questions.md:15`）。
- `cd paper-writing-agent && nice -n 10 timeout 100 python3 scripts/scanner_regression.py` → `scanner regression: 27/27 PASS`、`SCANNER_EXIT=0`、`wall=3.49 user=2.54 sys=0.82 maxrss=24352KB`（命令输出，来源: 本轮命令）；`scripts/run_acceptance_gates.py --selftest` → `selftest: file_exists present=True absent=False: PASS`、`GATE_SELFTEST_EXIT=0`（命令输出，来源: 本轮命令）。
- `cd paper-writing-agent && nice -n 10 timeout 100 python3 -m cProfile -s cumulative scripts/scanner_regression.py` → `38062 function calls ... in 4.396 seconds`，`scanner_regression.py:173(run_fixture)` 调用 `27` 次累计 `4.358 s`，`subprocess.py:506(run)` 调用 `27` 次累计 `4.216 s`，`select.poll` `4.111 s`（命令输出，来源: 本轮 `cProfile`）。profile 只定位热点，不作加速比。
- `cd paper-writing-agent && /usr/bin/time -f 'wall=%e user=%U sys=%S' nice -n 10 python3 -c pass` → `wall=0.07 user=0.04 sys=0.01`（命令输出，来源: 本轮命令）。
- `cd paper-writing-agent && find scripts eval -name '*.py' -print0 | xargs -0 wc -l | tail -1` → `10181 total`；全仓 `find paper-writing-agent -name '*.py' ... | xargs -0 wc -l | tail -1` → `10252 total`；`wc -l scripts/test_*.py tests/test_*.py | tail -1` → `305 total`（命令输出，来源: 本轮命令）。
- `cd paper-writing-agent && python3 /tmp/pwa_dead_scan.py . scripts eval` → `FILES=52 DEFS=284 ZERO_USE=13`（本轮临时 AST 扫描脚本 `/tmp/pwa_dead_scan.py`，非项目文件；输出原文）。
- `cd paper-writing-agent && nice -n 10 timeout 110 python3 -m unittest discover -s scripts -p 'test_*.py'` → `Ran 0 tests in 0.000s`、`NO TESTS RAN`、`UNIT_EXIT=5`（命令输出，来源: 本轮命令）；`python3 -V` → `Python 3.12.3`；`python3 -m pytest --version` → `pytest 7.4.4`（命令输出，来源: 本轮命令）。
- `cd paper-writing-agent && grep -rn 'run_cases' .github/workflows` → `NO_RUN_CASES_IN_CI`（命令输出，来源: 本轮命令）；`grep -rn '^global \|Thread(' scripts eval --include='*.py'` → 无输出（命令输出，来源: 本轮命令）。

---

## 1. 把这段代码的性能提升 100 倍 <!-- 来源: .agent-memory/prompts/five-questions.md:29 -->

**裁决：不采纳（本轮只审不改；实测提升 0 倍，目标与底物量纲不匹配）。** 证据：`git -C paper-writing-agent status --porcelain` 除既有并发文件外无本轮源码变更（命令输出，来源: verifier 第 2 条）。

- 基线：`scripts/scanner_regression.py` `wall=3.49 s`（命令输出，来源: verifier 第 4 条）；`eval/run_cases.py` `wall=2.11 s`（命令输出，来源: verifier 第 3 条）；`pytest -q` `4 passed in 6.06s`（命令输出，来源: verifier 第 2 条）。
- 目标量纲：`100 倍` 来自题面 `.agent-memory/prompts/five-questions.md:29`；以 `3.49 s` 为基线，目标约 `0.0349 s`（由 `3.49/100` 计算，来源: verifier 第 4 条的 `wall=3.49` 与题面行号），低于单解释器冷启动 `wall=0.07 s`（命令输出，来源: verifier 第 7 条），故不可能。
- 瓶颈依据：`scanner_regression.py:173(run_fixture)` 调用 `27` 次、`subprocess.py:506(run)` 累计 `4.216 s` / `4.396 s`（`cProfile` 输出，来源: verifier 第 5 条）；`scripts/scanner_regression.py:173-180` 每个 fixture 起一个子进程。可测方向是进程内复用解释器，但**收益未测量**，不写为倍数（判据 `.agent-memory/prompts/five-questions.md:14-15`）。
- 实测倍数：`0` 倍（来源: `git -C paper-writing-agent status --porcelain` 无本轮源码变更 + `git -C paper-writing-agent log -1`，见 verifier 第 2 条）。

## 2. 删掉一半代码，同时保留所有功能 <!-- 来源: .agent-memory/prompts/five-questions.md:33 -->

**裁决：不采纳（可证安全删除量为 0 行；未删任何代码）。** 证据：`wc -l` 与测试输出见 verifier；`git status` 无本轮源码变更（命令输出，来源: verifier 第 2 条）。

- 规模：`scripts` + `eval` 的 Python `10181 total` 行，全仓 Python `10252 total` 行，测试 `305 total` 行（命令输出，来源: verifier 第 8 条）。
- 功能保全判据：`pytest -q` → `4 passed in 6.06s`（命令输出，来源: verifier 第 2 条）、`eval/run_cases.py` → `20/20 cases passed`（命令输出，来源: verifier 第 3 条）、`scanner_regression.py` → `27/27 PASS`（命令输出，来源: verifier 第 4 条）。
- 死符号扫描：`FILES=52 DEFS=284 ZERO_USE=13`（命令输出，来源: verifier 第 9 条）。逐个看：`scripts/stats.py:51 mcnemar_scipy`、`scripts/stats.py:65 wilcoxon_signed_rank`、`scripts/stats.py:215 mcnemar_chi2` 等在 `eval/cases.jsonl` 中被 `exec` 字符串引用（`grep -o 'wilcoxon_signed_rank\|mcnemar_scipy\|mcnemar_chi2\|breslow_day\|friedman_nemenyi' eval/cases.jsonl | sort | uniq -c` → `2 breslow_day`、`2 mcnemar_chi2`、`3 wilcoxon_signed_rank`，命令输出，来源: 本轮命令）；AST 的「零引用」不等于无调用者。其余为公开 API/绘图入口，保守可证安全删除量为 `0` 行（判定依据: `scripts/stats.py:51-58` + 上述 grep 输出）。
- 无测试可删凑数：`scripts/test_evidence_protection.py`、`scripts/test_pyramid.py`、`tests/test_repo_hygiene.py`（`wc -l` → `305 total`，命令输出，来源: verifier 第 8 条），全部在跑（来源: verifier 第 2 条）。

## 3. 找出所有潜在的边界条件和逻辑漏洞 <!-- 来源: .agent-memory/prompts/five-questions.md:37 -->

**裁决：采纳（六类已枚举，发现 2 条可复现真漏洞；本轮不修，列待办）。** 「所有」不可证，故只报可复现项与已查判据（题面 `.agent-memory/prompts/five-questions.md:38-40`）。

**3.1 负计数产出显著 p 值（输入域）— 真漏洞** — `scripts/stats.py:30-48`、`:14-27`
```python
n = b + c
m = max(b, c)
p = 2.0 * _binom_cdf_ge(m, n, 0.5)
```
复现：`cd paper-writing-agent && python3 -c "import sys;sys.path.insert(0,'scripts');from stats import exact_mcnemar;print(exact_mcnemar(-1,3));print(exact_mcnemar(2,-1))"` → `(0.0, -0.3333333333333333)`、`(0.0, -2.0)`（命令输出，来源: 本轮命令）。负数计数未经校验即进入 `_binom_cdf_ge`，`m > n` 时返回 `0`，产出 `p=0.0` 的假显著与负 odds。`scripts/stats.py:438` 的 `p_exact_mcnemar` 直接取该值。修法：`exact_mcnemar` 入口拒绝 `b<0 or c<0` 或非整数（抛 `ValueError`）。验证：`eval/cases.jsonl` 加一条 `raises` 用例，负输入必须抛 `ValueError`；现有 `20/20` 正例保持绿（命令输出，来源: verifier 第 3 条）。

**3.2 ledger 状态子串静默跳过核验（失败注入 / 配置）— 真漏洞** — `scripts/verify_claim_ledger.py:277`、`:294-321`
```python
if cid.lower().startswith("id") or "template" in status.lower() or "example" in status.lower():
    continue
```
复现：临时目录写 `results/e1.json` 为 `{"gTV":{"mean":29.4}}`、ledger 写 `| C01 | wrong value | results/e1.json -> gTV.mean | 99.9 | recompute | verified example |`，跑 `python3 scripts/verify_claim_ledger.py "$T" --out "$T/report.md"` → `LEDGER_EXIT=0`、`## Inconclusive entries ...: 0`、`## Numeric literals in text without any ledger value: 0`（命令输出，来源: 本轮临时目录复现命令）。声明值 `99.9` 与证据 `29.4` 不符却因状态含 `example` 被跳过，`exit 0` 放行。修法：跳过只认精确哨兵行（如 `status == "template"`），不接受子串；或把跳过计入报告并强制非零退出。验证：同样输入必须 `exit 1` 且报告出现 `FAIL C01`；`verify_claim_ledger.py --selftest` 的 `1 PASS / 2 FAIL` 保持（命令输出，来源: 本轮 `--selftest` 同类逻辑，见 `scripts/verify_claim_ledger.py:199-248`）。

**已查无命中的类（给判据，不是「无需修改」）：**
- 并发：`grep -rn '^global \|Thread(' scripts eval --include='*.py'` → 无输出（命令输出，来源: verifier 第 11 条）；子进程调用均 `capture_output=True`（`scripts/compile_gate.py:149-154`、`scripts/run_acceptance_gates.py:56`，来源: 行号 + grep 输出）。本轮未发现共享可变全局状态。
- 资源上限：外部调用有超时：`scripts/compile_gate.py:151,154`、`scripts/make_run_record.py:80-81`、`scripts/run_acceptance_gates.py:56`、`scripts/sweep_coefficients.py:70-71`（命令输出，来源: `grep -rn 'subprocess.run\|timeout=' scripts --include='*.py' | head -25`）；重活按 `resource-guard --check` 的 `EXIT=1` 降为 `nice -n 10`（来源: verifier 第 1 条）。
- 时序：`scripts/compile_gate.py:148-159` 至多 `3` 遍编译且按 `Emergency stop` 早退；超时/缺 TeX 走 `scripts/compile_gate.py:292-300` 的静态降级并在报告写 `Compile skipped`（来源: 行号 + `scripts/scanner_regression.py` 的 `27/27 PASS`，命令输出见 verifier 第 4 条）。
- 权限：`grep -rn "Path(\"/\|open(\"/\|'/home/" scripts eval --include='*.py'` → 无输出（命令输出，来源: 本轮命令）；未见以 root/系统路径为前提的运行路径。
- 失败注入补充：`scripts/draft_rebuttal.py:18-20,123,130-132` 的 `[TODO]` 是刻意的人工占位（`scripts/prepare_submission.py:151-164` 同），不是未闭合缺陷；`check_tmlr_compliance.py:32` 会检出残留 `TODO`（来源: 行号）。
- 未复现的静态信号：机器层基线 `.agent-memory/five-questions/paper-writing-agent.md:20-22` 的 `15` 处 `except` 吞掉与 `scripts/verify_taint.py:93` 硬编码路径项，本轮实查 `verify_taint.py:84-99` 已有 `DRIVE_RE`/`http` 守卫；`except` 多数为降级路径（如 `scripts/compile_gate.py:137-140,265-269,292-295`），不升级为「真漏洞」（来源: 行号 + 基线文件行号）。

## 4. 假设你有无限时间，重新审视整个技术方案 <!-- 来源: .agent-memory/prompts/five-questions.md:41 -->

**裁决：采纳 1 条真该改的方向（把回归从「每个 fixture 起进程」改成进程内直接调用），不采纳整体重写。** 证据如下。

- 当前方案最贵的决定：`scripts/scanner_regression.py:173-180` 把 `27` 个 fixture 各自作为子进程跑；`cProfile` 显示 `subprocess.py:506(run)` 累计 `4.216 s` / `4.396 s`（命令输出，来源: verifier 第 5 条）。这是用进程隔离换实现简单，代价是 `27` 次解释器冷启动（单次 `wall=0.07 s`，命令输出，来源: verifier 第 7 条）。
- 如果今天重做：给每个 scanner 暴露 `scan(path) -> result` 的可导入函数，CLI 保留为薄壳；回归测试在单进程内直接调 `scan`，同时保留一条端到端子进程 smoke 以覆盖 CLI 退出码。这不改判据、不删 fixture（题面 `.agent-memory/prompts/five-questions.md:16`）。
- 迁移成本与回滚点：影响面为 `10181 total` 行 Python（命令输出，来源: verifier 第 8 条）中的 `scripts` 扫描器与 `27` 个 fixture（命令输出，来源: verifier 第 4 条）；工作树已有并发改动 `M .github/workflows/pr-checks.yml`、`?? tests/`（命令输出，来源: verifier 第 2 条），回滚不能一键 `git checkout .`，只能按 `HEAD=97b5c8601df4a05cef64ae8c3285791d2bf092f6`（命令输出，来源: verifier 第 2 条）逐文件回退本次触及的 scanner/回归文件；人力与墙钟**未测量**，不写估算。
- 真该改 vs 更优雅：真该改 = 3.1、3.2 的错值与门禁绕过 + 上述进程内回归；只更优雅 = 把 `scripts` 下的 `52` 个 Python 文件（`FILES=52`，命令输出，来源: verifier 第 9 条）合并为单一 CLI，会破坏 `eval/cases.jsonl` 的按模块判据（来源: `eval/cases.jsonl` + `20/20` 命令输出），不采纳。
- 交叉检查：方案层的进程内复用仅改变第 1 条的计算成本，收益未测量，不能声称 `100 倍`（题面 `.agent-memory/prompts/five-questions.md:29`，来源: 行号；无源码变更来源: verifier 第 2 条）；第 2 条仍不成立，因为 `eval/cases.jsonl` 引用的 `stats` 函数与 `305 total` 行测试是功能（命令输出，来源: verifier 第 8 条 + Q2 grep）。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍 <!-- 来源: .agent-memory/prompts/five-questions.md:45 -->

**裁决：采纳（列出 3 项有判据的差距；本轮只审不改，改动列待办）。** 只列可复算项（题面 `.agent-memory/prompts/five-questions.md:46-48`）。

| # | 现状证据 | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| 5.1 | `scripts/stats.py:30-48` 无 `b/c` 合法性校验，复现 `exact_mcnemar(-1,3)` → `(0.0, -0.3333...)`（命令输出，来源: Q3.1） | 统计函数对非法输入给出假显著 | 入口校验非负整数并抛 `ValueError` | `eval/cases.jsonl` 增一条 `raises` 用例；`python3 eval/run_cases.py` 从 `20/20` 变为 `21/21`（命令输出基线，来源: verifier 第 3 条） |
| 5.2 | `scripts/verify_claim_ledger.py:277` 用子串 `example` 跳过整行；复现 `99.9` vs `29.4` 仍 `LEDGER_EXIT=0`（命令输出，来源: Q3.2） | 门禁可被状态文本绕过 | 只认精确哨兵，跳过项在报告显式计数 | 复现输入必须 `exit 1` 且出现 `FAIL C01`；`--selftest` 的 `1 PASS / 2 FAIL` 保持（来源: `scripts/verify_claim_ledger.py:245-248`） |
| 5.3 | `grep -rn 'run_cases' .github/workflows` → `NO_RUN_CASES_IN_CI`；本地 `20/20` 通过且 `--selftest` 能红（命令输出，来源: verifier 第 3/11 条） | `20` 条验收题未进 CI，绿不代表题库仍有效 | 在 CI 增加 `python3 eval/run_cases.py` 与 `--selftest` 两步 | CI 日志出现 `20/20 cases passed` 与 `SELFTEST: 期望变红`；题库改坏时 CI 变红（来源: `eval/run_cases.py:154-156` 的退出码定义） |

不属于本轮的观察：`python3 -m unittest discover -s scripts -p 'test_*.py'` → `Ran 0 tests`、`UNIT_EXIT=5`，但 `pytest -q` 收集到 `4 passed`（两条命令输出，来源: verifier 第 2/10 条）；这是测试入口口径不一致，CI 当前用 `python -m pytest -q --maxfail=1`（来源: `.github/workflows/pr-checks.yml:37`），本轮不改。本机 `pytest 7.4.4`（命令输出，来源: verifier 第 10 条）与 `requirements.txt` 的版本约束是否一致未测，不写成缺陷。

---

## 待办 / 未做 <!-- 来源: .agent-memory/prompts/five-questions.md:23 -->

- **未做（本轮只审不改）**：按 Q3.1/Q5.1 给 `exact_mcnemar` 加合法性与 `raises` 用例；按 Q3.2/Q5.2 收紧 ledger 跳过哨兵并补反证；按 Q5.3 把 `run_cases.py` 及其 `--selftest` 接入 CI；按 Q4 做 scanner 进程内回归重构。建议顺序：先补两条红测（5.1/5.2），再修实现，最后动 CI 与回归入口（判据来源: `AGENTS.md` 第 8 条 + `.agent-memory/prompts/five-questions.md:15`）。
- **做不到**：`100 倍`（基线 `wall=3.49 s`，目标约 `0.0349 s` < 冷启动 `wall=0.07 s`，来源: verifier 第 4/7 条）；「所有边界」的穷尽性证明（六类已枚举、2 条可复现真漏洞，来源: Q3 各条命令输出）；真实优化倍数（本轮仅 profile，实测提升 `0` 倍，来源: verifier 第 2/5 条）。
- **没做**：不改源码/数据/配置、不 commit、不 push（命令输出，来源: verifier 第 2 条；`AGENTS.md` 第 3 条）。
- **五条裁决**：1 不采纳（不达标且未改，来源: Q1 + verifier 第 2 条）；2 不采纳（安全删除 `0` 行，来源: Q2 + verifier 第 9 条）；3 采纳（`2` 条真漏洞，来源: Q3.1/Q3.2 复现命令）；4 采纳（`1` 条方向，来源: Q4 + `cProfile` 输出）；5 采纳（`3` 项有判据差距，来源: Q5 表）。
- **一句话总结**：先给 `scripts/stats.py:30-48` 的负输入加 `raises` 用例并修掉假显著 `p=0.0`（来源: Q3.1 复现输出），它比 `scripts/verify_claim_ledger.py:277` 的子串绕过更直接污染论文统计结论。
