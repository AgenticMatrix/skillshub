---
name: ecommerce-review-analysis
title: 电商评论分析
title_en: E-commerce Review Analysis
category: 电商与零售
category_en: E-commerce & Retail
subcategory: 评论分析
description: 从商品评论中挖掘可执行的洞察：按特征做情感分析、按频次×严重度排序痛点、提取功能需求与买家原话。当需要从评论/评价数据中提炼产品改进点或用户洞察时使用。
---
# E-commerce Review Analysis

## Overview

Reviews are free, unstructured market research — thousands of buyers telling you exactly what's wrong, what's loved, and what they wish existed. But raw review data is noise until it's mined. This skill turns a corpus of reviews into **actionable findings**: aspect-level sentiment (what specifically people praise vs. complain about), complaints ranked by frequency × severity, and feature requests captured in the buyer's own words. The output is a prioritized list a product team can act on, not a word cloud.

## When to Use

- Analyzing a product's reviews to find improvement opportunities or validate a new feature
- Understanding the "voice of the customer" before a relaunch or new version
- Comparing sentiment across products, categories, or time periods

**NOT for:**
- Optimizing the listing itself (title/bullets/keywords) — use `ecommerce-listing-optimization`
- Analyzing support tickets or general CSAT — that's a customer-support task, not product reviews

## Process

### 1. Sample across the rating spectrum — don't only read 1-star

A common failure is reading only the angry reviews and concluding the product is terrible. Instead, **stratify the sample**:

- **5-star** — what do people *love*? (your differentiators to reinforce)
- **3-star** — what's the "meh"? (the gap between expectation and reality — often the richest signal)
- **1-star** — what *breaks*? (the defects to fix)

Each rating tier answers a different question. Read all three, and say which tier each finding came from.

### 2. Do aspect-based sentiment, not just overall sentiment

"A review says 'battery life is terrible but the screen is great'" — overall sentiment flattens this into mush. Break it down by **aspect/feature**:

```
Aspect        Sentiment    Evidence
Battery life   Negative    "dies after 3 hours"  (12 mentions)
Screen         Positive    "crisp and bright"    (9 mentions)
Build quality  Negative    "hinge cracked"       (5 mentions)
```

Extract **aspect → sentiment → evidence**, with the count of mentions per aspect. This is what turns "4.2 stars" into "battery is your problem, screen is your strength."

### 3. Rank complaints by frequency × severity

Not all complaints matter equally. Rank them on two axes:

- **Frequency** — how many buyers mention it
- **Severity** — how much it blocks the core use (a scratched box is frequent-but-trivial; a safety issue is rare-but-critical)

A single safety/returns-driving complaint can outrank a dozen cosmetic ones. Produce a ranked list, not a flat tally, and say *why* something is ranked where it is.

### 4. Extract feature requests in the buyer's own words

Reviews contain explicit and implicit feature requests ("I wish it had USB-C", "bought a competitor because it lacks X"). Extract them and:

- Capture the **exact buyer phrasing** — the words they use are the words you'll use in the listing, the ad, and the product spec.
- Separate **explicit requests** ("add a strap") from **inferred needs** ("bought a case separately" → case needed) — label which is which.
- Prioritize requests by how often they appear and how many buyers are blocked without them.

### 5. Track trends and watch credibility

- **Time**: split by month/period to see whether a fix landed (complaints about a defect dropping off) or a new problem emerged.
- **Credibility of the sample**: a finding from 3 reviews is a hypothesis; from 300 it's a pattern. State the sample size and treat small-N findings as "⚠️ hypothesis", not conclusion.
- **Recency**: weigh recent reviews higher — an issue fixed two months ago shouldn't keep surfacing as a "current" problem.

### 6. Synthesize into prioritized recommendations

End with a short, prioritized brief:

```
Top praise (reinforce):  1. <aspect> — "<buyer quote>"
Top complaints (fix):     1. <aspect> (freq × severity) — "<buyer quote>"
Feature requests:         1. <request> (N mentions) — "<buyer quote>"
```

Every claim is tied to evidence (a quote and a count), so the product team can trace the recommendation back to the data — and push back with better data if they disagree.

## Verification

- [ ] The sample was stratified across rating tiers (1/3/5-star), not all-negative
- [ ] Sentiment is broken down by aspect/feature, with evidence quotes and mention counts
- [ ] Complaints are ranked by frequency × severity, with the ranking rationale stated
- [ ] Feature requests use the buyer's exact phrasing, and explicit vs inferred requests are labeled
- [ ] Findings are split by time period where relevant (did a fix land?)
- [ ] Sample size and recency are stated; small-N findings are marked as hypotheses
- [ ] The final brief ties every recommendation to a quote + count
