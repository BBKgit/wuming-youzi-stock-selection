# Wuming Youzi Stock Selection Framework

[中文说明](README.md)

This repository packages an A-share stock-selection research framework distilled from public Bilibili content by the UP **无名游资**.

It was initially packaged as a Codex skill, but the core framework is not Codex-specific. You can use it with ChatGPT, Claude, Gemini, Cursor, Codex, another agent runtime, or as a manual review checklist.

This is not a stock-picking bot and does not promise returns. It is a repeatable workflow for identifying market mainlines, filtering individual stocks, and producing candidate/watch/reject decisions with invalidation rules.

## Core Idea

A stock only survives the filter when both gates pass:

1. **It belongs to a current or emerging market mainline.**
2. **Its individual volume-price structure supports the participation thesis.**

If either condition is unclear, the stock should be marked as `观察` or `剔除`, not as a candidate.

## What It Helps With

- Identify the current A-share market mainline.
- Compare several themes and decide which one deserves attention.
- Find front-row stocks or logical laggards when the leader is not tradable.
- Check whether a holding's original thesis has broken.
- Reject vague concept exposure, pure chasing, influencer tips, and unsupported dip-buying.
- Build a watchlist with explicit invalidation conditions.

## Workflow

### 1. Find The Mainline First

Use:

- ETF and sector gain rankings
- Limit-up focus, front-row stocks, sealing strength, money-making effect
- Policy, industry, earnings, commodity-price, overseas-mapping, or event catalysts
- Multi-day continuity rather than one intraday spike

Answer:

- What are the strongest 1-3 directions today?
- Why are they rising?
- Is the leader still strong?
- Is the theme just launching, diverging healthily, or already climaxing?

### 2. Filter Individual Stocks

Candidate priority:

1. Leader or front-row stock in the mainline, if not too extended.
2. Logical second-line or laggard candidate when the leader is locked or untradable.
3. Low-position stocks in a long-term macro mainline when selling pressure appears exhausted.

Do not buy a random laggard just because it loosely touches the theme. It must map directly to the mainline and show its own volume-price support.

### 3. Reject Weak Setups

Key filters:

- Theme fit
- Position and cost base
- Volume-price structure
- Opening auction behavior
- Risk-reward
- ST/regulatory/financial/liquidity risk

Opening auction note: 9:15-9:20 is cancellable and noisy; 9:20-9:25 carries more practical signal value.

## Repository Layout

```text
skill/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── source-notes.md
```

## Use With Any AI Assistant

Copy [skill/SKILL.md](skill/SKILL.md) into your AI assistant, then provide your market data.

Generic prompt:

```text
Use the Wuming Youzi stock-selection framework I provided.
Analyze strictly by mainline, theme fit, position/cost base, volume-price structure, opening auction, risk-reward, and invalidation.
Do not directly recommend buys. Classify results into candidates, watch, and reject.

Here is today's market data:
[paste index, sector, ETF, limit-up, candidate K-line/volume, news, and risk data]
```

## Install As A Codex Skill

```bash
mkdir -p ~/.codex/skills/wuming-youzi-stock-selection
cp -R skill/* ~/.codex/skills/wuming-youzi-stock-selection/
```

Restart Codex or open a new session after installation.

## Example Prompts

### Daily Market Review

```text
Use the Wuming Youzi framework to review today's A-share market.
Find the strongest 1-3 mainlines, explain their drivers, identify front-row stocks, and classify candidate stocks into 候选 / 观察 / 剔除.
Each stock must include theme fit, position, volume-price evidence, risk-reward, and invalidation.
```

### Theme Comparison

```text
Compare robotics, commercial aerospace, and healthcare using the Wuming Youzi framework.
Which one is closer to the current mainline?
Which ones are rotation or late-stage themes?
What would invalidate each direction?
```

### Holding Review

```text
I hold the following stock. Do not tell me to buy or sell.
Use the Wuming Youzi framework to decide whether the original thesis is still valid.
Check mainline status, volume-price behavior, selling pressure, and invalidation signals.
```

## Recommended Output

```text
Evidence Boundary
- Data date:
- Data sources:
- Unknowns:

Mainline Candidates
| Theme | Evidence | Driver | Stage | Conclusion |

Stock Filter
| Stock | Theme Fit | Position/Cost | Volume-Price | Risk-Reward | Invalidation | Conclusion |

Reject List
| Stock/Theme | Rejection Reason | What Would Put It Back On Watch |

Watch Plan
- Next session validation:
- Auction focus:
- Review focus:
```

## Evidence And Limits

Source notes are in [skill/references/source-notes.md](skill/references/source-notes.md).

Only public Bilibili metadata, public video frames, titles, descriptions, and publicly accessible comments were used. No login credentials, private content, or paid content were used. This framework does not verify profitability and is not financial advice.
