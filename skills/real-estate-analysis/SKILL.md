---
name: real-estate-analysis
title: 房地产投资分析
title_en: Real Estate Investment Analysis
category: 行业垂直与公共部门
category_en: Industry & Public Sector
subcategory: 房地产
description: 评估房地产投资：净营业收入（NOI）、资本化率、可比销售法调整、现金回报率与偿债覆盖比，并识别红旗。当需要评估一处房产的投资价值或做购置分析时使用。
---
# Real Estate Investment Analysis

## Overview

Real estate analysis is about answering one question three ways: what is a property **worth** (valuation), how much cash does it **produce** (income), and does that cash **cover the debt** (leverage). Most mistakes come from mixing the three — a property can be cheap on a price-per-square-foot basis and still be a cash-flow loser once you account for the income it actually produces and the debt you'll carry. This skill separates the three lenses and gives you the standard ratios to evaluate each.

> **Guardrail: this produces analysis for decision support, not financial advice.** Figures must be sourced (with an "as of" date) or explicitly marked as assumptions. It never makes a purchase recommendation.

## When to Use

- Evaluating a property before purchase (residential or small commercial)
- Comparing two investment properties on a like-for-like basis
- Estimating a property's value, income, or financing feasibility

**NOT for:**
- Analyzing a company's financials — use the `financial-statement-analysis` skill (different asset class, different ratios)
- Valuing a business or project — different frameworks entirely

## Process

### 1. Establish the income: Net Operating Income (NOI)

NOI is the property's core operating profit, *before* debt service (mortgage) and taxes. It is the number every income-based ratio builds on:

```
NOI = Gross Potential Rent (GPR)
      − Vacancy & credit loss
      + Other income (parking, laundry, storage)
      − Operating expenses
```

- **Use market rents, not in-place rents** when valuing — a below-market lease understates the property's true earning power (and vice versa).
- **Vacancy & credit loss**: apply a realistic vacancy rate (market, not 0%) — a property with 0% vacancy modeled is a fantasy.
- **Operating expenses**: property taxes, insurance, maintenance, utilities, management (3–10% of rent), and **reserves for replacement** (capex — roof, HVAC) — a number amateur analyses forget and then get surprised by.
- **Exclude** mortgage (debt service) and income taxes — NOI is *pre*-financing by definition.

### 2. Value it three ways and reconcile

| Approach | Method | When it's the anchor |
|---|---|---|
| **Income (cap rate)** | Value = NOI ÷ Cap Rate | Income-producing property |
| **Sales comparison** | Adjust recent comps | Residential / active markets |
| **Cost** | Land + construction − depreciation | New or unique property |

**Capitalization rate (cap rate)** is the income approach's key number:

```
Cap Rate = NOI ÷ Property Value   →   Value = NOI ÷ Cap Rate
```

- A **lower** cap rate means a **higher** price for the same income (buyers accept a lower yield for lower risk/prime locations).
- Benchmark the cap rate against **recent comparable sales in the same submarket** — a cap rate you can't anchor to a comp is a guess.
- **Gross Rent Multiplier (GRM)** = Price ÷ Gross Annual Rent — a quick screening ratio; cheap and dirty, but useful for a first pass.

**Sales comparison** adjusts comps, never just averages them:

```
Comp sold at $300k; your subject has one more bedroom (+$15k), worse condition (−$10k),
and a smaller lot (−$5k) → adjusted value = $300k + $15k − $10k − $5k = $300k
```

Adjust for the features that actually move value (size, condition, location, bedrooms/baths, lot, age), and say *why* each adjustment has its size. A raw average of comps without adjustments is not a valuation.

### 3. Check the cash and the leverage

Two more ratios, because NOI and value don't tell you whether *you* can afford the property:

**Cash-on-cash return** — the actual cash yield on the cash you put in:

```
Cash-on-Cash = Annual Pre-Tax Cash Flow ÷ Total Cash Invested
Annual Pre-Tax Cash Flow = NOI − Debt Service (principal + interest)
```

This is what an investor actually earns on their down payment. NOI can look healthy while cash-on-cash is negative because the debt service eats it — the ratio surfaces that.

**Debt Service Coverage Ratio (DSCR)** — whether the income covers the loan:

```
DSCR = NOI ÷ Annual Debt Service
```

- DSCR **> 1.25** is the common lender threshold; **< 1.0** means the property can't pay its own mortgage (negative leverage).
- **Negative leverage** is the key warning: if the mortgage rate *exceeds* the cap rate, borrowing *hurts* your return. Debt amplifies returns only when the cap rate beats the cost of debt.

### 4. Tag every input by provenance

Real-estate underwriting is where optimistic assumptions hide. Tag each input:

- `[sourced]` — from a listing, appraisal, rent roll, or tax record, with an as-of date.
- `[assumption]` — your estimate (rent growth, vacancy, expense ratio). State it and make it defensible.

A pro forma where the vacancy is assumed at 0% and the rent at "asking" is a sales brochure, not an analysis. The analysis is only as honest as its inputs.

### 5. Scan for red flags

- **Vacancy modeled at 0%** or below market — fantasy income.
- **No reserves for replacement** — the roof/HVAC bill that isn't in the pro forma.
- **Cap rate below the mortgage rate** — negative leverage; debt is dragging, not amplifying.
- **Rents above market** — "achievable" rent is not "achieved" rent.
- **Deferred maintenance** not priced — the seller's "minor cosmetic issues" become your capex.
- **Comps from a different submarket or more than ~6 months old** — not comparable.
- **In-place lease far below market with no renewal insight** — the upside may not be realizable soon.

## Verification

- [ ] NOI built from GPR − vacancy − opex − reserves, with market (not in-place) rents
- [ ] Vacancy is realistic and non-zero; reserves for replacement are included
- [ ] Cap rate is benchmarked against recent same-submarket comps; GRM used only as a screen
- [ ] Sales comps are *adjusted* (with stated reasons), not averaged raw
- [ ] Cash-on-cash and DSCR are computed, and negative leverage (cap rate < mortgage rate) was checked
- [ ] Every input is tagged [sourced] with an as-of date or [assumption]
- [ ] Red flags (0% vacancy, no reserves, above-market rents, stale comps, deferred maintenance) were scanned
- [ ] The output is analysis for decision support, not a purchase recommendation
