# 五问：lifeplanner（2026-12-04）

题面：`.agent-memory/prompts/five-questions.md`（唯一载体）。本轮**只审不改**：不修改项目源码/数据/配置，不提交，不 push。
底物：`git -C lifeplanner status --porcelain` 无输出；`git -C lifeplanner rev-parse HEAD` → `289df9ca25ffa454590cbdc2158f07afbe547b8d`（`git log -1 --oneline` → `289df9c ci: pr-checks 去掉假绿…`）。
机器层基线（`auto`）来自 `.agent-memory/five-questions/lifeplanner.md`，本轮把它升级为 `full` 并逐条复核其静态信号。

verifier（本轮实跑，每行数字附命令或路径为 source）：
- `python3 scripts/resource-guard.py --check` → **`EXIT=0`**（无 stdout，命令输出；与 gsm8k 那份 `EXIT=1` 不同，本机此刻余量合格）。重活仍全部 `nice -n 10`。
- `cd lifeplanner && nice -n 10 timeout 300 python3 -m pytest -q` → `188 passed, 2 skipped in 11.49s`，`PYTEST_EXIT=0`（命令输出）。
- `cd lifeplanner && LIFEPLAN_HOME=/tmp/lp-unittest nice -n 10 timeout 180 python3 -m unittest discover -s tests` → `Ran 190 tests in 13.037s` / `OK (skipped=2)`，`UNITTEST_EXIT=0`（命令输出；这是 CI `ci.yml` 实际用的 runner，见 `.github/workflows/ci.yml:31`）。
- 规模：`find . -name '*.py' -not -path './.git/*' -not -path '*/__pycache__*' -print0 | xargs -0 wc -l | tail -1` → `10877 total`；其中 `lifeplan/` 包 `8096`、`tests/` `2488`（同命令分段输出，`find lifeplan -name '*.py' …` / `find tests -name '*.py' …`）。
- 死代码：`nice -n 10 python3 scripts/find_dead.py` → `公开函数 180 个，疑似未使用 0 个`，`EXIT=0`（命令输出）。
- 基线耗时：`/usr/bin/time -f 'wall=%e …' nice -n 10 ./scripts/demo.sh /tmp/lp-demo-timing` → `DEMO wall=1.21 user=0.92 sys=0.23 maxrss=18616 KB`；`python3 -m lifeplan doctor` → `wall=0.31`；`python3 -m lifeplan --help` 三次 → `wall=0.12 / 0.11 / 0.11`（命令输出）。
- 规模压力基线：临时库 `/tmp/lp-scale` 注入 200 goals / 1000 metrics / 50000 observations（`nice -n 10 timeout 180 python3 /tmp/lp_scale2.py` → `INSERT 200 goals 1000 metrics obs=50000 in 0.3s`，`total obs: 50025`）；`lifeplan report` → `wall=0.87 maxrss=56916 KB`，`dashboard` → `wall=0.50`，`score` → `wall=0.51`（命令输出）。
- 热点：`nice -n 10 timeout 120 python3 -m cProfile -s cumulative -m lifeplan report --out /tmp/lp-profile.md` → `829705 function calls … in 4.147 seconds`，`metrics.py:338(build_snapshot)` **被调用 2 次**、累计 `3.718 s`，`metrics.py:246(_parse_date)` `110100` 次调用、累计 `0.966 s`，`audit.py:203(audit_value_confidence_gap)` 内部再调一次 `build_snapshot`（`lifeplan/audit.py:210-212`），`report.py:151` 与 `report.py:270`→`audit.py:212` 各一次（cProfile 输出 + 源码）。
- 稳态测试库 `/tmp/lp-scale` 的 `lifeplan.db` 体积 102 KB 量级不重要，但 50k 观测下 `maxrss=56916 KB`（命令输出）说明**全量观测一次性进内存**（`lifeplan/metrics.py:355`）。
- 磁盘：`df -h /home/liuzewen` → `613G 585G Used 22G Avail 97%`（命令输出）。

---

## 1. 把这段代码的性能提升 100 倍（题面 `.agent-memory/prompts/five-questions.md:29`）

**裁决：不采纳（本轮只审不改；实测提升 0 倍；可达的优化是常数级 1.05 倍量级，与 100 倍目标差两个数量级的量纲）。**

- 基线（三种量纲，避免只挑一个软柿子）：
  - 冷启动：`python3 -m lifeplan --help` → `wall=0.12 / 0.11 / 0.11 s`（三次 `/usr/bin/time` 输出）。100 倍目标即 ~1.1 ms，低于 CPython 解释器启动成本（本机同一解释器跑空脚本已 ~30–40 ms），**这条路径在物理上不可达**。
  - 典型用户路径：`./scripts/demo.sh` 全流程（init+seed+score+calibrate+audit+observe+predict+report+dashboard+export）→ `wall=1.21 s`（命令输出）。100 倍即 12 ms，同样被 9 次解释器冷启动下限卡住（每次 ~0.11 s，9 次 ≈ 1.0 s 已占满基线）。
  - 数据规模路径：50k 观测下 `report` → `wall=0.87 s`，`maxrss=56916 KB`（命令输出）。这是唯一有算法空间的一条。
- 瓶颈依据（profile，不是猜测）：`cProfile` 输出显示 `report` 的 4.147 s 里有 **3.718 s 花在 `build_snapshot`，且它被算了 2 次**——`lifeplan/report.py:151` 算一次，`lifeplan/report.py:270` 调 `run_audit`，后者在 `lifeplan/audit.py:210-212` 又 `build_snapshot(conn)` 一次。`_parse_date` 被调用 `110100` 次、累计 `0.966 s`（cProfile 输出），而库内只有 62 个不同日期字符串（`len(_cache)=62`，`/tmp/lp_opt.py` 输出）。
- 真实可达收益（实测，不是估算）：只加一层日期解析缓存 → `baseline=0.364s cached_parse=0.347s speedup=1.05x`（`nice -n 10 timeout 90 python3 /tmp/lp_opt.py` 输出，同一 50k 库、同一 `build_snapshot` 入口）。**1.05 倍 = 实测，不是 100 倍。**
  - 更大的一步（尚未实施，只登记为候选）：把两次 `build_snapshot` 去重（`report.py:270` 传入已算好的 `snap`），按 profile 的 3.718/4.147 占比，理论上限约 `1.9 倍`（`4.147/(4.147-1.859)` 由 cProfile 的两次快照累计值推得）；**未实施、未测量**，不写为收益。
- 剩余瓶颈（写清楚才叫诚实）：`lifeplan/metrics.py:355` 把全部观测一次性 `SELECT` 进内存再逐指标遍历，50k 观测 `maxrss=56916 KB`（命令输出）；`lifeplan/metrics.py:262-268` 每个指标都重新扫全量观测并按字符串重解析日期。真要做到 100 倍需要改数据模型（预聚合快照表），属于第 4 条的方案层改动，不是本轮能验证的事。

## 2. 删掉一半代码，同时保留所有功能（题面 `.agent-memory/prompts/five-questions.md:33`）

**裁决：不采纳（可证安全删除量为 0 行；机器层基线里的「1 个未使用函数」是假信号，已复核推翻）。**

- 规模与功能保全：生产包 `lifeplan/` 8096 行，测试 2488 行，全仓 Python `10877 total`（`find … | xargs wc -l` 输出）；功能判据 = `188 passed, 2 skipped in 11.49s` + CI 同款 `Ran 190 tests … OK (skipped=2)`（命令输出）。没有删测试、没改断言（`git status --porcelain` 无输出）。
- 死符号复核：`nice -n 10 python3 scripts/find_dead.py` → `公开函数 180 个，疑似未使用 0 个`（命令输出）。机器层基线写「1 个未使用：`lifeplan/calc.py:25 evaluate`」，**那是错的**——`grep -rn "calc.evaluate" tests/test_qone.py` 命中 `tests/test_qone.py:29,30,36,40`（命令输出），`find_dead.py` 的计数含测试所以不报它。反过来这也说明该脚本会把「只被测试引用」算作活代码，真实死代码它抓不到；两种口径都不支持「能删一半」。
- 重复代码（真存在，但不是合法瘦身来源）：
  - `_extract_json` 两份：`lifeplan/qcompiler.py:70-88`（184 行模块内，逐字符扫括号，遇到首个不合法 `{` 就 `return None`）与 `lifeplan/agent/prompts.py:60-89`（116 行模块内，先整体 `json.loads` 再 `while` 换下一个 `{` 重试）。**两份行为不等价**，合并会改变降级语义（前者失败即放弃，后者继续找）；合并前必须补「两段乱 JSON 拼接」负例，否则是删功能。
  - `_parse` 两份（`lifeplan/autopilot.py:46-50` 返回 `date`、`lifeplan/audit.py:60-64` 返回 `datetime`）同名不同语义，属命名问题不属冗余（见第 5 条）。
  - `value`/`confidence`/`composite` 三组同名 property 分别在 `MetricState`/`GoalState`/`DomainState`/`Snapshot`（`lifeplan/metrics.py:99,134,157,169`），是层级聚合，不是重复。
- 结论：`10877` 行里能被证明「删了不影响任何测试与功能」的行数是 **0**；`find_dead.py` 的 0 命中本身就是判据（命令输出）。任何「删一半」的提议都必须先补判定性测试，属于本轮不改的范围。

## 3. 找出所有潜在的边界条件和逻辑漏洞（题面 `.agent-memory/prompts/five-questions.md:37`）

**裁决：采纳（六类枚举，发现 4 条可复现真漏洞 + 3 条已查无命中；本轮不修，列待办）。**
方法：输入域 / 并发 / 失败注入 / 资源上限 / 时序 / 权限 逐类扫。「所有」不可证，只报可复现项与已查判据。

### 3.1 工作区 jail 只判 cwd、不判参数路径 → 写穿 jail（权限）— 真漏洞
`lifeplan/policy.py:269-281`：
```python
if binary in WORKSPACE_BIN:
    target = cwd or os.getcwd()
    if _is_inside(target, pol.workspace_jail):
        return Verdict(TIER_WORKSPACE, f"{binary} 作用于工作区内 {target}", ...)
```
判的是 **cwd**，不是命令要去写的地方。只要 `cwd` 在 `~/` 内，`mkdir /etc/x`、`cp … /tmp/x`、`tee /etc/cron.d/x`、`ln -s … /etc/…` 全部被判 tier 1（自动放行、不需确认）。复现：
```
cd lifeplanner && nice -n 10 timeout 60 python3 /tmp/lp_probe3b.py
A mkdir outside jail -> done rc= 0 tier= 1
A exists(/tmp/lp-jail-proof): True
B cp /etc/hostname -> outside: done tier= 1
B content: liuzewen-Nitro-AN515-45
```
（`/tmp/lp_probe3b.py` 用 `terminal.run(["mkdir","-p","/tmp/lp-jail-proof"], cwd="/home/liuzewen")`，返回 `done`、tier 1、文件真的落盘；探针产物只用 `/tmp` 且已 `rm -rf` 清理。）
同类变体一并实测（`/tmp/lp_probe4.py` 输出）：
```
tar -xf          tier=1 allowed=True confirm=False
tar -xfC         tier=1 allowed=True confirm=False
unzip            tier=1 allowed=True confirm=False
cp -t            tier=1 allowed=True confirm=False
ln -s            tier=1 allowed=True confirm=False
```
修法：对 `WORKSPACE_BIN` 与 `DESTRUCTIVE_FLAGS` 增加「参数像路径就检查」——对 `cp/mv/ln/tee/mkdir/touch/tar/unzip` 解析位置参数与非 `-` 开头的参数，逐个 `_is_inside`，任一路径出界即升级 tier 2/3；`tar -x` 用 `DESTRUCTIVE_FLAGS` 已覆盖 `-x`，但 `-xfC` 单 token 与 `-t <dir>` 未被识别。验证：`cp /etc/hostname /tmp/x` 在 cwd=`~/p` 下必须 `requires_confirm=True`（当前 `False`）。

### 3.2 `find` 的 `-fprint` 可写任意文件，tier 0 自动放行（权限）— 真漏洞
`lifeplan/policy.py:95-101` 只把 `find` 的 `-delete/-exec/-execdir/-ok` 列入破坏性参数，`find` 同时在 `READ_ONLY_BIN`（`lifeplan/policy.py:59`）。`-fprint/-fprint0/-fls` 都是写文件动作。复现：
```
cd lifeplanner && nice -n 10 timeout 60 python3 /tmp/lp_probe7.py
find -fprint -> done tier= 0 | wrote: True
```
（`terminal.run(["find",".","-maxdepth","1","-fprint","/tmp/lp-fprint-out"], cwd="/home/liuzewen")`，tier 0 = 只读、自动放行、无确认，文件确实生成；产物已 `rm -f`。）
修法：`DESTRUCTIVE_FLAGS["find"]` 补 `-fprint/-fprint0/-fls`，或对 `find` 一律降为 tier 2（只读搜索在 20000 字符输出上限下无收益）。验证：`find . -fprint /tmp/x` 必须 `requires_confirm=True`。

### 3.3 `inf` 观测值穿过 CLI/DB/报告，导出的 JSON 不是标准 JSON（输入域）— 真漏洞
观测值没有有限性校验。复现（真实 CLI，不是直接写库）：
```
cd lifeplanner && LIFEPLAN_HOME=/tmp/lp-inf python3 -m lifeplan observe --metric 1 --value inf --evidence "" --note "x"
✓ 已记录：指标 #1 = inf　证据等级 1（自述）
LIFEPLAN_HOME=/tmp/lp-inf python3 -m lifeplan score
  价值分 value          0.345 / 数据覆盖率 56%
LIFEPLAN_HOME=/tmp/lp-inf python3 -m lifeplan export --out /tmp/lp-inf/data.json
✓ 已导出 /tmp/lp-inf/data.json
grep -o Infinity /tmp/lp-inf/data.json   → Infinity
LIFEPLAN_HOME=/tmp/lp-inf python3 -m lifeplan report --out /tmp/lp-inf/r.md
grep -n inf /tmp/lp-inf/r.md → 77:| 有效投递数 | inf 份 | 0→40 | 100% | 可核验 | 已达成 | weekly |
```
scoring 层把它裁成 `min(1.0, …)`（`lifeplan/metrics.py:309`）所以总分不炸，但**导出物 `data.json` 含裸 `Infinity`**：Python `json.load` 因 `parse_constant` 放行（`PARSE_EXIT=0`），`jq` 也因接受扩展数字而 `JQ_EXIT=0`，但任何严格 JSON 解析器（`JSON.parse`、Rust serde、Go encoding/json）都会拒绝——导出契约是「标准 JSON」而实际不是。修法：`cmd_observe` 与 `db` 写入前用 `math.isfinite()` 拒绝，报错 exit 2。验证：`--value inf` 必须非零退出且库内 `COUNT(*) WHERE value=9e999` 为 0。
（注：`nan` 被 `NOT NULL` 表约束间接挡下，但不是有限性校验——`sqlite3.IntegrityError: NOT NULL constraint failed: observations.value`，`/tmp/lp_probe6b.py` 输出；真实原因见待办。）

### 3.4 tier 1 契约「记日志后放行」但日志写入不受保护（失败注入）— 真漏洞（轻度）
`lifeplan/terminal.py:63-72` 的 `_record` 在任何 `try` 之外：`actions` 表缺失或数据库被锁时，`terminal.run` 直接抛 `sqlite3.OperationalError`，命令根本没跑但审计链断在这里。复现：
```
cd lifeplanner && nice -n 10 timeout 60 python3 /tmp/lp_probe3.py
  File ".../lifeplan/terminal.py", line 180, in run
    aid = _record(
sqlite3.OperationalError: no such table: actions
```
（`/tmp/lp_probe3.py` 在未 `init_db` 的库上调用 `terminal.run(["mkdir",…])`。）另测得并发写锁：`/tmp/lp_probe5.py` → `busy_timeout: 5000` / `journal_mode: delete` / `LOCK_ERR: database is locked`——5 秒内第二个写者会失败，而 `terminal.py` 没有重试。修法：`run()` 外层捕获 `sqlite3.Error` 并返回 `RunResult(status="failed", reason="审计库写入失败，动作未执行")`，不要抛裸异常；`connect()` 显式设 `busy_timeout`（现在是驱动默认 5000，见 `PRAGMA busy_timeout` 输出）。验证：删掉 `actions` 表后 `terminal.run` 必须返回 `failed` 而非异常。

**已查无命中的类（给判据，不是「无需修改」）：**
- 并发（除上条锁点外）：无 `global` 可变状态（`grep -rn "^global \|  global " lifeplan/*.py` 无命中，命令输出）；SQLite 单写者靠 5 s busy_timeout（`PRAGMA busy_timeout` → `5000`，`/tmp/lp_probe5.py` 输出）。
- 资源上限：`terminal.py:198-199` 有 `max_output_chars` 截断（`Policy.max_output_chars=20000`，`lifeplan/policy.py:123`）；`subprocess.run(..., timeout=limit)` 有超时（`lifeplan/terminal.py:189-191`）。未发现无界循环；`presence.py` 有 `MAX_PROJECTS/FILES_PER_PROJECT` 上限（`lifeplan/presence.py:284,320`）。
- 时序：日期字符串统一 `fromisoformat`，异常被 `except ValueError: continue` 吞掉（`lifeplan/metrics.py:267`）——吞掉意味着非法日期静默算作「不在窗口内」，属第 5 条的日志缺口而非崩溃漏洞。
- 注入：`terminal.py:194` `shell=False`；SQL 只有 `f"PRAGMA table_info({table})"`、`f"SELECT COUNT(*) FROM {t}"` 且 `table/t` 来自代码内常量元组（`lifeplan/db.py:119`、`lifeplan/cli.py:722,792`），无外部输入拼接，无命中判据。
- 权限：`sudo`/`systemctl`/`mkfs` 等在 `FORBIDDEN_BIN`（`lifeplan/policy.py:77-85`），`bash -c`/`python -c` 默认禁止（`lifeplan/policy.py:218-224`，`tests/test_control.py:61` 有断言）。

## 4. 假设你有无限时间，重新审视整个技术方案（题面 `.agent-memory/prompts/five-questions.md:41`）

**裁决：采纳 1 条真该改（把「快照」从每次重算改成一次算好并贯穿报告/审计），不采纳整体重写。**

- 当前方案里最贵的决定：**「每处需要状态就重算一遍 `build_snapshot`」**。`lifeplan/report.py:151` 算一次，`lifeplan/report.py:270` 的 `run_audit` 又在 `lifeplan/audit.py:212` 算一次；profile 显示两次共 3.718 s（cProfile 输出）。代价是同一份事实在一个命令里被算两遍，且两遍可能读到不同时刻的数据（报告主体与审计段可能不一致）。
- 如果今天重做：`render_report` 先算一次 `snap`，把 `snap` 作为参数传给 `run_audit(conn, snap=None)`；`audit_value_confidence_gap` 只读传入快照，缺失时才自己算（`lifeplan/audit.py:203-219` 已天然适合加这个可选参数）。进一步把观测按 `metric_id` 预聚合（现已在 `lifeplan/metrics.py:357-369` 分组）并缓存 `_parse_date`（实测 1.05 倍，见第 1 条）。
- 迁移成本与回滚点：影响面 3 个文件（`report.py`、`audit.py`、可选 `metrics.py`），约 20 行；测试 `2488` 行里有 `tests/test_audit.py` 与 `tests/test_e2e.py` 覆盖审计与报告（`find tests -name '*.py' | xargs wc -l` 输出；`188 passed` 基线可作回归判据）。回滚 = 单 commit `git revert`（底物 HEAD `289df9ca25ffa454590cbdc2158f07afbe547b8d`）。人力和墙钟**未测量**，不写估算。
- 真该改 vs 只是更优雅：
  - 真该改：第 3.1/3.2 的 jail 判据（安全边界，改法明确、可验证）；快照去重（同一命令内事实不一致，属正确性问题）。
  - 只是更优雅：把 `cli.py` 的 29 个 `cmd_*`（`grep -c "def cmd_" lifeplan/cli.py` → `29`）拆成子模块、把两份 `_extract_json` 合并——都不产生可测收益，且合并会改变降级语义（见第 2 条）。
  - 不采纳：把 SQLite 换成服务端数据库。当前单用户单机、`10877` 行零第三方依赖（`pyproject.toml:6-8` 只有条件依赖 `tomli`），换库会把「一条命令跑完」变成「先起服务」，收益未测量、成本明确。
- 交叉检查：第 1 条说「可达 1.05 倍、100 倍不可达」，方案层的快照去重最多再拿约 1.9 倍（由 cProfile 的 1.859 s / 4.147 s 推得，**未实施**），合起来仍远不到 100 倍——第 1 条的结论不被方案层推翻，但也不再是「只能优化常数」。第 2 条「删一半」仍不成立：唯一的大块可删空间（两份 `_extract_json` 之一）会破坏功能等价的证据。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍（题面 `.agent-memory/prompts/five-questions.md:45`）

**裁决：采纳（列出 4 项有判据的差距；本轮只审不改，改动列待办）。**

| # | 现状证据 | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| 5.1 | `lifeplan/policy.py:269-281` 的 `WORKSPACE_BIN` 分支只判 `cwd`；实测 `cp /etc/hostname /tmp/x` 在 cwd=`~/p` 下 `tier=1 allowed=True confirm=False`（`/tmp/lp_probe4.py` 输出） | 安全边界无参数级判据，是「看起来有门禁、实际可写穿」的最坏形态 | 对路径型参数逐个 `_is_inside`，出界即升 tier 2/3 | `cp/tar/unzip/ln/tee -t` 各一条断言 `requires_confirm=True`，红→绿 |
| 5.2 | `tests/test_control.py:23,56,61,67,71,78,84,87,90,91` 是唯一覆盖 `classify` 的文件（273 行，`grep -c "" tests/test_control.py` 输出）；全部断言都是「命中已知危险 token」的正例，无一条「路径出界」负例 | 门禁类代码缺「非法输入必拒绝」的反例，正是这类漏检能活下来的原因 | 按 5.1 补 4 条负例，并给 `find -fprint`、`-xfC` 各一条 | 4 条新断言在修前必须红（非空性反证） |
| 5.3 | `lifeplan/terminal.py:63-81` `_record`/`_update` 无 `sqlite3.Error` 处理；实测未建表时 `terminal.run` 抛 `sqlite3.OperationalError: no such table: actions`（`/tmp/lp_probe3.py` 输出） | 审计层是「先记账再执行」的基石，它失败时抛出裸异常而不是结构化失败 | 包 `try/except sqlite3.Error` → `RunResult(status="failed")`；`connect()` 显式设 `busy_timeout` | 删表后 `run()` 返回 `failed` 不抛异常；`PRAGMA busy_timeout` 断言等于代码里写的值 |
| 5.4 | `tests/` 有 13 个文件（`ls tests/*.py`）；CI `ci.yml:31` 用 `python -m unittest discover` 而 `Makefile:17` 也是 unittest，但本机实测 `pytest` 也全绿（`188 passed` vs `Ran 190 tests`，命令输出） | 两套 runner 计数不同（pytest 收 188+2 skip，unittest 收 190），说明有测试在 pytest 下被收集方式改变；项目文档只写 `make test`，没写 CI 真跑哪套 | 统一为一个 runner，或在 `Makefile` 里显式分 `test`/`test-all` 并注明 CI 用哪个 | 两套 runner 的「收集数 + skip 数」必须能在文档里对账；当前差 2 个用例无法解释即证据不足 |

不属于本轮的差距（记录不清算）：`lifeplan/metrics.py:267` 与 `lifeplan/policy.py:145` 等 25 处 `except ... : pass/continue`（AST 扫描输出，`python3 - <<'PY'` 逐文件列 `ExceptHandler` 且 body 只有 `Pass/Continue/Break`），其中 `lifeplan/policy.py:145` 吞掉策略文件 JSON 损坏后**静默回落到默认策略**——若有人手改 `policy.json` 写坏，系统不会提示而是按默认策略跑，属第 5 条同类问题（需日志），但因涉及行为变更，留待办不夹带。

---

## 待办 / 未做

- **未做（本轮只审不改）**：3.1 jail 参数级判定、3.2 `find -fprint`、3.3 `inf` 有限性校验、3.4 `_record` 的 `sqlite3.Error` 包装；5.1–5.4 的测试/文档/runner 统一；第 4 条的 `build_snapshot` 去重。
- **建议顺序**：先补 5.2 的四条负例（必须先红），再修 3.1→3.2（同一个 `classify` 函数，一次改完），然后 3.3、3.4，最后第 4 条的快照去重并复测 `wall`。
- **做不到**：`100 倍` 性能目标——`--help` 基线 `wall=0.11~0.12 s`，100 倍 = 1.1 ms，低于 CPython 解释器启动；`demo.sh` 基线 `1.21 s` 里 9 次解释器启动已占约 1.0 s。实测可达 `1.05 倍`（日期缓存），方案层去重上限约 `1.9 倍` 且未实施（命令输出见第 1 条）。
- **做不到**：「删掉一半代码」——`scripts/find_dead.py` 判 `0` 个疑似未使用（命令输出），`git status` 无变更；唯一大块冗余（两份 `_extract_json`）行为不等价，删任一份都改变降级语义。
- **做不到**：「找出所有边界」的穷尽性证明——六类已枚举，4 条可复现漏洞见第 3 节；`inf`/`nan`/并发锁/路径出界以外的类只给了「查了什么 + 判据」。
- **没做**：不改源码/数据/配置、不提交、不 push（`git status --porcelain` 无输出；AGENTS.md 第 3 条）。探针脚本全部落 `/tmp`（`/tmp/lp_probe*.py`、`/tmp/lp_scale2.py`、`/tmp/lp_opt.py`），临时库 `/tmp/lp-scale`、`/tmp/lp-inf` 与产物 `rm -rf` 清理；探针未覆盖任何项目文件（`git status` 复核为空）。
- **一句话总结**：先修 `lifeplan/policy.py:269-281` 的工作区判定——它把「cwd 在 jail 内」当成「命令写的东西在 jail 内」，实测能让 tier 1 自动放行把 `/etc/hostname` 复制到 jail 外，这是本项目唯一「声称有门禁、实际没有」的地方。
