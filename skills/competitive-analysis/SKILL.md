---
name: competitive-analysis
title: 竞品分析
title_en: Competitive Analysis
category: 商业、运营与项目管理
category_en: Business & Project Management
subcategory: 竞品分析
description: 结构化竞品分析：区分直接/间接/「不消费」竞品、在客户相关维度上做功能矩阵、二维定位图、输赢归因，且每条论断都标注来源或假设。当需要系统研究竞争对手时使用。
---
# Competitive Analysis

## Overview

Most competitive analysis is a feature checklist with checkmarks — long on surface, short on insight. A useful analysis answers the questions that actually drive decisions: **who competes for this customer** (including the competitors who aren't "competitors" — spreadsheets, manual process, doing nothing), **where we can win** (a positioning map on two axes we can own), and **why we win or lose** (win/loss patterns, not opinions). And every claim is tied to a source or flagged as an assumption.

## When to Use

- Evaluating a market before entering, launching, or repositioning
- Building a "compare vs X" page or a sales enablement battlecard
- Understanding why you're winning/losing deals against specific competitors

**NOT for:**
- Researching a single prospect's situation — that's sales discovery, not market analysis
- Building a product spec — use `prd-writing` (competitive analysis *informs* it)

## Process

### 1. Define the full competitive set — including "non-consumption"

Three tiers, and most teams only see the first:

- **Direct** — same problem, same kind of solution ("another analytics SaaS").
- **Indirect** — different solution to the same problem ("spreadsheets" for analytics).
- **Non-consumption** — the customer currently does nothing or manually ("we don't track this at all").

The non-consumption tier is often your real competitor — the inertia of "just keep doing it manually." An analysis that ignores it overestimates the market and misses the true objection ("we'll just keep using Excel").

### 2. Build a feature matrix on customer-relevant dimensions

A feature matrix is only useful if the dimensions are the ones the customer actually weighs. Don't list every feature; list the ones that drive the buy decision. Rate each competitor **qualitatively**, not with a binary checkmark:

| Capability | Us | Competitor A | Competitor B |
|---|---|---|---|
| Real-time sync | Strong | Adequate | Missing |
| Offline mode | Weak | Strong | Adequate |
| Price for 10 seats | $49 | $89 | $29 |

**Use Strong / Adequate / Weak / Missing**, not ✓/✗ — "has a feature" and "has a *good* feature" are different facts, and checkmarks erase the difference.

### 3. Map positioning on two axes you can win

Choose **two axes** that (a) matter to the customer and (b) you can plausibly own, then place competitors on the resulting 2×2:

```
Price (high) x Ease of setup (low)   →   you own "low price + easy setup"
```

The value isn't the picture — it's forcing you to name the two dimensions you're competing on and find the quadrant that's winnable. If every competitor clusters in one corner and another corner is empty, that empty corner is either your opportunity or a warning that nobody wants it.

### 4. Do win/loss analysis, not just static comparison

Static matrices miss *dynamics*. Add the win/loss view:

- In deals you **won**, what did the buyer cite as the deciding factor?
- In deals you **lost**, who did you lose to, and why did the buyer say they chose them?

Look for patterns ("we lose on price to A, on integrations to B"). A single loss is an anecdote; a repeated loss reason is a strategy problem.

### 5. Tag every claim by source

Competitive claims are the most fabrication-prone data in business analysis. Tag every one:

- `[external]` — from a public, citable source (pricing page, press release, review). A competitor's *marketing claim* is `[external]`, not fact.
- `[observed]` — you tested it yourself (signed up, used the product).
- `[customer-reported]` — a buyer told you, dated and attributed.
- `[assumption]` — your best guess, labeled as such.

A "feature matrix" built from `[assumption]` presented as `[external]` is fiction. Keep the tags so the reader knows the epistemic status of every cell.

### 6. Synthesize into decisions, not just description

End with the "so what":

- **Where we're strong** (reinforce), **where we're weak** (fix or reframe), **where the gap is** (the opportunity).
- **The one insight** a reader should take away — if the analysis doesn't change a decision, it was an inventory, not an analysis.

## Verification

- [ ] Direct, indirect, and non-consumption competitors are all identified
- [ ] The feature matrix uses customer-relevant dimensions and qualitative ratings (Strong/Adequate/Weak/Missing)
- [ ] A two-axis positioning map names dimensions you can win, with competitors placed
- [ ] Win/loss patterns are analyzed, not just static features
- [ ] Every claim is tagged [external]/[observed]/[customer-reported]/[assumption]
- [ ] The analysis ends with a decision-relevant synthesis and one key insight
