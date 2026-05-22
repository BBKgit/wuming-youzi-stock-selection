# Wuming Youzi Stock Selection Skill

This repository packages a Codex skill distilled from public Bilibili content by the UP **无名游资**.

The skill is a repeatable A-share stock-selection research framework. It helps Codex scan themes, identify candidate stocks, reject weak setups, and explain invalidation rules using the UP's public methodology.

## What It Does

- Finds the current or emerging market mainline before choosing individual stocks.
- Filters candidates by theme fit, position, cost base, volume-price structure, auction behavior, and risk-reward.
- Separates candidates into `候选`, `观察`, and `剔除`.
- Forces every candidate to include a concrete participation logic and invalidation condition.
- Treats the output as research/watchlist reasoning, not guaranteed investment advice.

## Core Framework

A stock only survives the filter when both gates pass:

1. It belongs to a current or emerging market mainline.
2. Its individual volume-price structure supports the thesis and does not show obvious distribution or logic failure.

The framework rejects unsupported dip-buying, pure chasing, comment-section strategies, influencer tips, and vague theme associations.

## Repository Layout

```text
skill/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── source-notes.md
```

## Install

```bash
mkdir -p ~/.codex/skills/wuming-youzi-stock-selection
cp -R skill/* ~/.codex/skills/wuming-youzi-stock-selection/
```

Restart Codex or open a new session so the skill can be discovered.

## Example Prompts

```text
用无名游资选股框架复盘今天A股市场，筛出可观察的主线题材和候选股。
```

```text
用无名游资的选股策略分析机器人、商业航天、医药这三个方向，哪些只能观察，哪些应该剔除？
```

```text
把这几只股票按无名游资的主线、量价、竞价、风险收益比框架做一个候选/观察/剔除表。
```

## Evidence And Limits

Source notes are in [skill/references/source-notes.md](skill/references/source-notes.md).

Only public Bilibili metadata and publicly accessible video frames/comments were used. No login credentials or private content were used. The skill does not verify profitability and should not be treated as financial advice.

For the Chinese README, see [README.zh-CN.md](README.zh-CN.md).
