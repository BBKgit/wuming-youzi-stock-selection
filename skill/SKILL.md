---
name: wuming-youzi-stock-selection
description: Distill and apply the public Bilibili UP "无名游资" A-share stock-selection framework. Use when the user asks to use, imitate, summarize, or apply 无名游资's 选股策略/主线题材/量价关系/短线复盘 method; when analyzing A股 candidates through mainline themes, volume-price evidence, opening-auction filters, risk-reward, and invalidation rules; or when converting market/video notes into a repeatable stock-selection checklist. Output research/watchlist reasoning, not guaranteed buy/sell advice.
---

# 无名游资选股框架

## Core Rule

Treat this as a research and watchlist filter, not a trading signal generator. A candidate only survives when both conditions are true:

1. It belongs to a current or emerging market mainline.
2. Its individual volume-price structure supports the participation logic and does not show obvious distribution or logic failure.

If either condition fails, mark the stock as `剔除` or `观察`, not `候选`.

When the user asks for current market work, gather fresh market data first: index context, sector/ETF rankings,涨停/跌停 lists, industry news, candidate K-line/volume, risk alerts, and any user-provided positions. Label every claim as `数据`, `公开内容提炼`, or `推断`.

## Selection Workflow

### 1. Define The Participation Logic

Start with the user's time horizon and constraints. If absent, assume short swing/theme participation over days to weeks.

For every candidate, write one sentence:

```text
我参与它，是因为 [题材/产业逻辑] + [量价/位置证据] + [风险收益比].
```

If this sentence cannot be written concretely, reject the candidate.

### 2. Find The Mainline First

Identify what the market is actually rewarding before looking at individual stocks.

Use:

- ETF涨幅榜, 行业/产业库, 板块涨幅榜
- 涨停聚焦, 今日强势股, 封单/连板/赚钱效应
- Major news, policy, earnings, commodity-price or industry-cycle drivers
- Multi-day continuity, not only one intraday spike

Answer:

- 今天上涨靠哪些题材?
- 这些题材为什么涨: 政策, 产业变化, 业绩, 资金避险, 消息刺激, or pure speculation?
- 它是市场前三关注方向吗? If it ranks around fourth or lower, downgrade unless the user supplies strong contrary evidence.
- 龙头是否封住 or ETF/sector strength confirms broad participation?
- Is the theme just launched, still diverging healthily, or already climaxing?

### 3. Generate Candidates Inside The Mainline

Prefer candidates in this order:

1. 龙头 or clear front-row stock, if tradable and not excessively extended.
2. 龙头封死/买不进时, look for logical龙二/补涨 with the same theme and clean structure.
3. Long-term macro mainline stocks at depressed positions when sell pressure appears exhausted.

Do not randomly buy a laggard just because the theme is hot. The laggard must share the same core logic and show its own money-flow/volume-price support.

### 4. Apply Individual Filters

Keep a candidate only when most filters pass:

- **Mainline Fit:** The stock maps directly to the theme, not a vague association.
- **Position:** Prefer low position, first/early launch, or pullback to support after a valid move. Avoid stocks already far above the inferred capital cost base unless there is fresh continuation evidence.
- **Volume-Price:** Look for sell-pressure exhaustion, shrink-volume pullback, large-order accumulation, or no obvious main-force exit. Be skeptical of historical-volume climax after a large run.
- **Cost Base:** Estimate where patient capital likely entered. If current price is already far above that cost base, treat risk-reward as degraded.
- **Risk-Reward:** Require upside potential at least about twice the invalidation risk. If not, reject.
- **Risk Events:** Exclude ST risk, regulatory異动 pressure, obvious financial/announcement thunder, or liquidity traps.
- **Auction Check:** Use 9:20-9:25 as meaningful; treat 9:15-9:20 as cancellable noise unless analyzing advanced spoofing. Large green sell bars, fake limit-up withdrawals, no bid queue, or abnormal selling pressure are rejection signals.

### 5. Distinguish Accumulation From Retail Capitulation

Do not equate every large bar with主力建仓.

Use this distinction:

- 主力/耐心资本: larger build size, tolerates pullbacks, does not rush to sell on small rebounds, leaves structured volume-price traces.
- 散户: small fragmented buying, chase-rally/sell-drop behavior, sells into small rebound or dead-holds without logic.

When evidence is ambiguous, write `无法确认主力未出货` and downgrade.

### 6. Invalidation Rules

For each candidate, define what would prove the thesis wrong.

Invalidate when:

- The market mainline changes or the sector falls out of the front row.
- The original policy/industry/earnings/news driver is falsified.
- Volume-price shows distribution, a key negative candle, failed reclaim, or obvious sell-pressure expansion.
- The stock violates the planned support/low-risk area.
- Auction behavior shows withdrawal/spoofing/sell-pressure signals.
- Regulatory or ST/financial risk becomes material.

If the mainline or individual volume-price logic breaks, mark `剔除` even if the story still sounds attractive.

## Anti-Patterns

Reject these by default:

- 评论区战法, 听消息流, blindly following influencers
- 财经博主抄底 without independent thesis
- 追涨杀跌 after a large completed move
- Pure indicator trading without theme and volume-price context
- Buying a fourth-tier theme while a clearer mainline exists
- Buying because the stock "looks cheap" while sell pressure has not exhausted
- Treating 9:15-9:20 auction behavior as reliable

## Output Format

Use this structure for market scans:

```text
证据边界
- 数据日期:
- 数据来源:
- 不能确认:

主线候选
| 题材 | 主线证据 | 驱动原因 | 阶段 | 结论 |

个股筛选
| 股票 | 题材映射 | 位置/成本 | 量价证据 | 风险收益比 | 失效条件 | 结论 |

剔除清单
| 股票/题材 | 剔除原因 | 需要什么变化才重新观察 |

观察计划
- 明日/下个交易日要验证:
- 竞价重点:
- 复盘重点:
```

Use `候选`, `观察`, and `剔除`; avoid unqualified `买入`/`卖出` wording unless the user explicitly asks for trade execution language and has supplied their own risk rules.

## Evidence Reference

Read `references/source-notes.md` when the user asks where the framework came from, asks for citations, or disputes a rule.
