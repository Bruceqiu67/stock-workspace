# Stock Workspace · Deterministic A-Share Quant & Agent Research Engine

> **「定性归 LLM，定量归 Python」** — A decoupled LLM + deterministic Python quantitative research, market-regime arbitration, and risk-control engine for China A-shares.

[![CI](https://github.com/Bruceqiu67/stock-workspace/actions/workflows/ci.yml/badge.svg)](https://github.com/Bruceqiu67/stock-workspace/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Core Deps](https://img.shields.io/badge/Core%20Engine-Zero%20Third--Party%20Deps-2ea44f)](#core-layer-architecture)
[![Tests](https://img.shields.io/badge/Unit%20Tests-50%20Passed%20%2B%20Docs%20Lint-brightgreen)](#quick-start-standalone-cli)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

基于 **资金流逆向交易法（`mi-skill`）+ 产业链机构视角（`serenity-perspective`）+ 供应链瓶颈研究方法论（`muxuuu-serenity-skill`）**，通过纯 Python 标准库量化引擎消除大模型在数值计算、均线排列与加权打分上的心算幻觉与随机漂移。既支持作为独立 CLI 量化工具链运行，也可由 Hermes Agent / Cron 调度驱动全自动盘前盘后研究闭环。

---

## System Architecture

```mermaid
flowchart TB
    subgraph Data["Data & Freshness Layer"]
        MDA["market_data_adapter.py\n(Tencent / Sina Unified Parser)"]
        CAL["trading_calendar.py\n(Trading Day & Freshness)"]
        CTX["analysis_context.py\n(Explicit Degrade / Abstain)"]
    end

    subgraph Qualitative["Qualitative Layer (LLM Agent Skills)"]
        S1["serenity-perspective\n(Industry Chain & Institutions)"]
        S2["muxuuu-serenity-skill\n(Supply-Chain Bottlenecks)"]
        S3["mi-skill\n(140 Rules & Fund Flow)"]
        S0["three-framework-analyst\n(7-Scenario Router)"]
    end

    subgraph Core["Deterministic Quantitative Core (Pure Python Stdlib)"]
        CFG["scoring_config.py\n(Single Source of Truth: 0.40/0.40/0.20)"]
        ENG["scoring_engine.py\n(250D Daily + 60W Weekly K-Line)"]
        MS["market_state.py\n(NORMAL / PANIC / REBOUND / UNKNOWN)"]
        ARB["arbitration.py\n(Regime-Aware Conflict Resolution)"]
        FP["filter_policy.py\n(Watchlist / Trade Pool & Near-Miss)"]
    end

    subgraph Execution["Portfolio, Contract & Validation Loop"]
        PC["portfolio_construction.py\n(Regime Exposure & Risk Budget)"]
        OC["output_contract.py\n(Entry / Stop / Targets / Invalidation)"]
        PT["prediction_tracker.py\n(Daily Forecast & Error Attribution)"]
        FV["forward_validation.py\n(1D / 5D / 20D Rank IC & Hit Rate)"]
    end

    MDA --> ENG
    CAL --> CTX --> ENG
    CFG --> ENG & MS
    S0 --> S1 & S2 & S3
    S1 & S2 --> CTX
    S3 --> ENG
    ENG --> ARB
    MS --> ARB
    ARB --> FP --> PC --> OC
    OC --> PT --> FV
```

**执行顺序**：产业链研究（`serenity-perspective` + `muxuuu-serenity-skill`）→ 资金流验证（`mi-skill`）→ 确定性量化评分与状态机裁决（Python Core）→ 组合风控与操作契约输出。

---

## Quick Start (Standalone CLI)

核心引擎 `scripts/` **零第三方依赖（100% Python 标准库）**，无需部署 Hermes Agent 即可直接克隆运行测试、文档一致性校验与量化脚本：

```bash
# 1. Clone repository
git clone https://github.com/Bruceqiu67/stock-workspace.git
cd stock-workspace

# 2. Run 50 deterministic core engine unit/integration/property tests (~0.1s)
python scripts/test_core_engine.py -v

# 3. Run single-source-of-truth documentation consistency lint
python scripts/docs_consistency.py

# 4. (Optional) Override runtime data directory (defaults to ~/.hermes)
export HERMES_HOME=./local_runtime   # PowerShell: $env:HERMES_HOME="./local_runtime"

# 5. Run standalone quantitative workflows
python scripts/candidate_scanner.py --help
python scripts/prediction_tracker.py --help
python scripts/forward_validation.py --help
```

---

## Core Layer Architecture

为了彻底消除大模型在数值计算、均线对比与加权得分上的心算幻觉与随机漂移，系统采用 **「定性归 LLM，定量归 Python」** 的解耦设计：

1. **定性分析 (LLM)**：负责提炼宏观事件、产业“卡脖子”瓶颈层稀缺度与商业护城河逻辑。
2. **定量计算 (Deterministic Python Engine)**：
   - **分析上下文契约 (`analysis_context.py`)**：统一 `sector_flow_data / main_fund_rank / tariff_active / mainline_sectors / as_of / source` 的输入边界；动态数据缺失时显式返回 `degraded` / `abstain`，不再用静态默认值伪装成动态结论。
   - **评分单一事实源 (`scoring_config.py`)**：规范量表定为 0-100（技术/产业/催化子分，风险为诊断维度），权重（`0.40/0.40/0.20`）、行业基准、动作阈值与 0-5/0-20/五星/底部检查等展示量表换算全部集中于此并带版本号；`scoring_engine.py` / `market_state.py` 只引用，不再维护第二套权重表。
   - **确定性打分 (`scoring_engine.py`)**：用 250 日日 K 计算真实 52 周位置、20 日缩量比率、MA5/10/20/60 排列、5 日动量、5 日振幅收敛度，并用周 K 计算周线趋势；相对位置只在技术分计一次。产业分 = 板块 beta（60%）+ 公司 alpha（40%），公司 alpha 由 `company_profiles.py` 按代码解析；产业分与催化分必须消费 `analysis_context`，缺失时该维度弃权。
   - **动态状态机 (`market_state.py`)**：识别当前宏观状态（`NORMAL_OSCILLATION` / `PANIC_DOWNTREND` / `REBOUND_RIGHT_SIDE` / `UNKNOWN`），在恐慌市自动将技术/风控权重提高至 60%，并强制执行企稳三条件一票否决；关键输入缺失时返回 `UNKNOWN` 并输出 `as_of/data_completeness/stale/missing_inputs`，不再默认正常。
   - **冲突裁决 (`arbitration.py`)**：把产业逻辑与技术确认的分歧转成可执行裁决（恐慌风控一票否决 / 正常产业准入技术择时 / 反弹相对强度优先 / 未知不动作），输出 `conflict_type/decision/basis/confidence`。
   - **预判复盘闭环 (`prediction_tracker.py`)**：每日 16:00 记录标准化预判，次日按方向（50 分）+ 区间（30 分）+ 情景（20 分）自动化评分并输出偏差归因。
   - **前瞻有效性验证 (`forward_validation.py`)**：把每日候选评分快照与未来 1/5/20 日收益关联，输出 Rank IC、Top-N 命中率、五分桶单调性与按市场状态的分层表现，防止“评分只是好看的排序”。
   - **候选宇宙分层 (`candidate_universe.py`)**：把「全市场股票宇宙」与「重点观察池（39 只）」拆成两层；每只观察池标的记录纳入原因、纳入日期与退出条件。缺少全市场宇宙配置时显式标记 `universe_status=watchlist_only`、`selection_bias_risk=high`，不把固定池排序称为全市场选股。
   - **高性能并发 K 线管道 (`candidate_scanner.py`)**：基于 `ThreadPoolExecutor` 并发获取候选标的 250 根日 K 与 60 根周 K，实现高效量化扫描。
   - **输入/输出/组合契约**：`filter_policy.py` 统一观察池与交易池阈值（价格/位置/方向级空头排列），输出 near-miss 与排序惩罚；`portfolio_construction.py` 按 regime 给出总暴露、单票/方向上限与调仓建议；`output_contract.py` 输出 `entry_zone/stop/target_1/target_2/position_size/invalidation/valid_until`，并把研究评级与交易动作分开。
   - **数据新鲜度与交易日语义 (`trading_calendar.py` + `market_data_adapter.py`)**：盘前/状态/评分统一输出 `as_of/data_age_days/data_age_trading_days/freshness`；过期数据显式降级，不再把上一交易日或节假日数据当作当日。行情与 K 线解析收敛为 `market_data_adapter.py` 唯一入口，避免多套解析器漂移。
   - **研究深度契约 (`research_depth.py`)**：区分 `quick_scan`（快速扫描，只能声明 `initial_pass`）与 `deep_research`（≥20 家公司/≥25 个来源，才能声明 `verified`），输出 `research_depth/evidence_coverage/claim_level/missing_evidence`。
   - **文档单一事实源 (`docs_consistency.py`)**：从 `rules.md`、观察池、`scoring_config.py` 动态计算规则数/候选数/权重，校验文档中的数量、命令与路径；当前规范权重为 `0.40/0.40/0.20`，规则 `140` 条，重点观察池 `39` 只。

---

## Project Structure

```text
stock-workspace/
├── README.md                             # 项目总览与快速上手
├── LICENSE                               # MIT License
├── .github/workflows/ci.yml              # GitHub Actions CI（50 单测 + 文档一致性 Lint）
├── docs/
│   ├── three-framework-architecture.md   # 体系架构总览（数据流/场景路由/裁决协议）
│   ├── output-contract.md                # 操作层输出契约（入场/止损/目标/仓位/失效）
│   └── testing.md                        # 逻辑测试 vs 预测有效性评估的边界
├── skills/
│   ├── three-framework-analyst/          # 指挥中心：7 大场景工作流 + 调度时间线 + 预判体系
│   ├── mi-skill/                         # 执行层：资金流交易法 + 140 条技术规则库
│   ├── serenity-perspective/             # 风格层：产业链与机构视角思维框架
│   └── muxuuu-serenity-skill/            # 方法论层（第三方 MIT）：供应链瓶颈研究 + 证据标准
└── scripts/
    ├── scoring_engine.py                 # 核心层：确定性打分引擎 (0.40技术+0.40产业+0.20催化)
    ├── scoring_config.py                 # 核心层：评分/权重/阈值单一事实源（0-100 规范量表）
    ├── analysis_context.py               # 核心层：动态上下文输入契约与显式降级
    ├── market_state.py                   # 核心层：市场状态机 (NORMAL/PANIC/REBOUND/UNKNOWN)
    ├── arbitration.py                    # 核心层：产业 vs 技术冲突裁决总线
    ├── trading_calendar.py               # 核心层：交易日历 + 上一交易日 + freshness 语义
    ├── prediction_tracker.py             # 核心层：预判追踪与错误归因引擎 (record/review/report)
    ├── forward_validation.py             # 核心层：前瞻收益相关性与 Rank IC 检验
    ├── test_core_engine.py               # 核心层：50 项逻辑/边界/集成/属性单元测试
    ├── candidate_universe.py             # 全市场宇宙 + 重点观察池分层（39 只）
    ├── candidate_scanner.py              # 并发候选池扫描与打分 (250D+60W+组合+操作契约)
    ├── company_profiles.py               # 公司级 Alpha 画像解析
    ├── filter_policy.py                  # 观察池/交易池硬过滤策略 + near-miss
    ├── portfolio_construction.py         # 组合构建与风险预算（单票/方向上限、regime 暴露）
    ├── output_contract.py                # 入场/止损/目标/仓位/失效条件输出契约
    ├── market_data_adapter.py            # 腾讯/新浪行情与 K 线解析唯一入口
    ├── research_depth.py                 # 快速扫描 vs 深度研究证据覆盖契约
    ├── docs_consistency.py               # 规则/候选/权重/命令路径的文档一致性 Lint
    ├── portfolio_monitor.py              # 持仓监控（消费市场状态 + 组合层目标权重）
    ├── market_snapshot.py                # 收盘数据快照（指数+全市场宽度/情绪）
    ├── premarket_collector.py            # 盘前外围数据采集（上一交易日语义）
    ├── candidate_refresh_state.py        # 候选池刷新状态记录
    ├── xuji_stop_drop_monitor.py         # 遗留示例：不可用于真实信号（见下方警告）
    └── robotics_monitor.sh               # 遗留示例：不可用于真实信号（见下方警告）
```

---

## 7 大交互场景与自动化调度

| 场景 | 触发词 | 说明 |
|------|--------|------|
| A 大盘分析 | 「分析大盘」「今天市场」 | 指数/情绪/方向/关注点，纯信息报告 |
| B 方向选股 | 「选股」「推荐方向」 | Serenity 产业链评分 + 双框架 0-20 分打分 |
| C 持仓诊断 | 「看看持仓」 | 持仓仪表盘 + 逐只操作思路 |
| D 3框架分析 | 「3框架分析」 | 自动路由到 A/B/C |
| E 飞书报告 | 「给飞书发报告」 | PDF 生成 + 飞书 API 发送 |
| F 预测复盘 | 「复盘」「准确率」 | `prediction_tracker.py report` 月度统计 + 偏差分析 |
| G 收盘复盘 | 工作日 16:00 自动 | 复盘昨日预判 + 记录明日预判（`type=recap`） |

### 数据源优先级

```text
Level 1: 本地数据缓存  ($HERMES_HOME/data/ 或 ~/.hermes/data/)
Level 2: MCP 工具 (mcp-eastmoney)  — sector_fund_flow / main_fund_rank / get_stock_quote / get_kline
Level 3: HTTP API                  — qt.gtimg.cn / hq.sinajs.cn / web.ifzq.gtimg.cn
Level 4: Web Search                — 产业逻辑验证、新闻催化
```

### Agent 触发与 Cron 时间线

```text
手动触发（Hermes Agent）:
  「3框架分析」 / 「3框架分析XX方向」 / 「3框架分析我的持仓」 / 「双体系分析 XX」

自动运行（Cron 调度）:
  08:15 盘前数据采集 → 08:30 盘前简报 → 09:25 晨间报告(飞书PDF)
  11:30 午盘速览(飞书PDF) → 15:05 收盘快照 → 15:10 持仓日报 → 15:15 候选池扫描
  16:00 收盘复盘(飞书PDF, 预判明日 type=recap) | 月首(1-7日) 候选池月度刷新
```

---

## Security & Privacy

本公开仓库已完成脱敏处理：

- `portfolio_monitor.py` 的 `PORTFOLIO` 持仓配置为示例数据，使用前请替换为本地真实配置。
- 飞书 `chat_id`、cron ID 与外部数据路径均使用占位符或环境变量（`HERMES_HOME` / `SERENITY_CSV_PATH`）。
- 运行时数据目录 `data/` 与 `.env*` 已列入 `.gitignore`。

## 遗留示例脚本（不可用于真实信号）

`xuji_stop_drop_monitor.py` 与 `robotics_monitor.sh` 是早期单票/单板块示例，已不再接入核心评分与组合层：

- 二者使用硬编码标的与占位价位，不消费 `market_state` / `filter_policy` / `output_contract`。
- `robotics_monitor.sh` 的 `buy=0.0` 是占位值，不可用于实盘监控或交易决策。
- 任何真实分析信号均应以 `candidate_scanner.py` 输出的 `operation` 与 `portfolio_plan` 为准。

---

## Third-Party Attribution & License

- 本项目主体代码与工作流基于 [MIT License](LICENSE) 开源（Copyright © 2026 Bruce Qiu）。
- `skills/muxuuu-serenity-skill/` 为第三方开源方法论技能，遵循其自带的 [MIT License](skills/muxuuu-serenity-skill/LICENSE)（Copyright © 2026 `muxu`），在此致谢原作者。

## Disclaimer

股票投资风险极高，可能损失全部本金。本仓库提供的是**量化工程框架与研究方法论**，不构成任何投资建议。所有投资决策需个人独立评估并自担风险。
