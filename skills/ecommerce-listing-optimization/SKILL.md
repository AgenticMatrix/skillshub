---
name: ecommerce-listing-optimization
title: 电商商品上架优化
title_en: E-commerce Listing Optimization
category: 电商与零售
category_en: E-commerce & Retail
subcategory: 产品上架
description: 优化商品详情页/Listing：标题公式、关键词分层（主词/次词/长尾）、卖点结构、多维度审计与竞品关键词缺口。当需要提升商品在平台搜索结果中的排名与转化时使用。
---
# E-commerce Listing Optimization

## Overview

A listing is a product's only salesperson on the marketplace. It has two jobs at once: **be found** (rank for the queries buyers actually type) and **convert** (turn a click into a purchase). Most listings fail one or the other — stuffed with keywords but unreadable, or beautifully written but invisible. This skill optimizes both together: keyword coverage for search, and benefit-led structure for conversion, applied through a measurable audit.

## When to Use

- Writing or rewriting a product listing (title, bullets, description) for Amazon or a similar marketplace
- Auditing an existing listing that ranks but doesn't convert (or converts but doesn't rank)
- Finding the keyword gaps between your listing and a competitor's

**NOT for:**
- Analyzing reviews/sentiment — use the `ecommerce-review-analysis` skill
- Pricing strategy / repricing — that's a separate margin-anchored task

## Process

### 1. Do keyword research and tier the keywords

Find the search terms buyers use, then **tier** them so each gets the right placement — keywords don't all belong everywhere:

| Tier | Placement | Rule |
|---|---|---|
| **Primary** | Title (front-loaded) | The one highest-volume, highest-relevance term |
| **Secondary** | Bullet points (one each) | High-value attributes/search terms |
| **Tertiary** | Description / A+ content | Supporting terms, natural prose |
| **Long-tail** | Backend search terms | Synonyms, misspellings, scenario words ("gift for grandma") |

Backend search terms: use **only** synonyms and scenario words that *aren't* already in the title/bullets — never repeat what's already on the page, and respect the byte limit (e.g., ≤250 bytes). Repeats waste the field; over-stuffing gets suppressed.

### 2. Write the title with a formula

The title is the single highest-leverage field. Use a structure and front-load the primary keyword:

```
[Brand] + [Primary Keyword] + [Key Attribute 1] + [Key Attribute 2] + [Secondary Keyword] + [Differentiator]
```

- **Front-load the primary keyword** — the first ~80 characters carry the most ranking weight and are what buyers scan first.
- Respect the **character limit** (e.g., ≤200 chars on Amazon, ≤75 on some 2026 rulesets) — check your marketplace's current limit.
- **No absolutes or superlatives**: "best", "#1", "top-rated", "guaranteed" are often disallowed claims. Write factual attributes instead.
- Readable, not a keyword dump: a human should be able to parse it as a sentence.

### 3. Structure bullets as benefit-led claims

Each bullet has one job, and the structure is benefit-first:

```
[BENEFIT HEADER IN CAPS] — [benefit + keyword embedded naturally]
```

- **Header = the benefit or attribute** the buyer cares about, in caps and scannable.
- **Body = the proof** — the specific feature that delivers the benefit, with the secondary keyword embedded naturally (not stuffed).
- Use **five distinct bullets**, each covering a different role (material, compatibility, use case, size, guarantee/warranty) — don't repeat the same point in different words.

### 4. Complete the supporting content

- **Images**: at least one per bullet's claim where possible; the main image decides click-through.
- **A+ / enhanced content**: complements (not repeats) the title and bullets — brand story, comparison table, use-case imagery.
- **Description**: natural prose for the tertiary keywords, not a wall of comma-separated terms.

### 5. Audit against an 8-dimension scorecard

Score the listing /100 across the dimensions that drive both findability and conversion:

```
Title | Bullets | Images | A+/Description | Pricing | Reviews | SEO/Backend | Compliance
```

For each dimension, note what's missing or weak, and produce a **before → after** delta: what the specific change was and how it moves the score. A missing field gets `score = null + reason`, not a fake 0 — a field you can't evaluate is not the same as a field that scored zero.

### 6. Run the competitor keyword-gap analysis

Extract a competitor's title and bullet keywords (the same ASIN/category), then diff against yours:

- **Keywords they have, you don't** → the gap to close (or a deliberate decision to skip).
- **Keywords you have, they don't** → your edge to reinforce.
- Coverage map with thresholds: 🟢 ≥90% coverage, 🟡 70–89%, 🔴 <70% of target terms present.

This turns "write a better listing" into a concrete, listable set of keyword additions.

## Verification

- [ ] Keywords are tiered (primary → title, secondary → bullets, tertiary → description, long-tail → backend)
- [ ] Backend search terms contain only synonyms/scenario words not already on the page, within byte limit
- [ ] Title follows the formula, front-loads the primary keyword, respects the character limit, and avoids absolutes
- [ ] Bullets use the benefit-header structure, five distinct roles, keyword embedded naturally
- [ ] Images/A+ complement (not repeat) the text
- [ ] The 8-dimension audit produced a before→after delta, with unevaluable fields marked null+reason
- [ ] A competitor keyword-gap analysis was run and the specific gaps listed
