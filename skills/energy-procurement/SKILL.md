---
name: energy-procurement
title: 能源采购
title_en: Energy Procurement
category: 行业垂直与公共部门
category_en: Industry & Public Sector
subcategory: 能源
description: 为企业制定能源采购策略：解析电费账单构成（电度/需量/容量/输配/附加费）、选择定价方式、管理需量电费、评估可再生能源 PPA。当需要降低企业能源成本或评估购电方案时使用。
---
# Energy Procurement

## Overview

Buying energy for a business is not like buying a commodity off a shelf — the "price" you see on a headline is only one slice of a bill that also charges you for *how much you use at peak* (demand), *how much the grid reserved for you* (capacity), and a stack of delivery charges and riders. Most organizations overpay because they optimize the slice they understand (the per-kWh rate) while the other slices — often half the bill — go unmanaged. This skill is about reading the whole bill, choosing a buying strategy matched to your risk tolerance, and attacking the demand charge, which is the most common hidden cost.

> **Guardrail: figures must be sourced from actual bills or market data with an as-of date — never from memory.** This produces analysis for decision support, not a binding recommendation.

## When to Use

- Reducing a facility's energy spend or reviewing a renewal
- Choosing among fixed, index, or block-and-index supply contracts
- Evaluating a renewable Power Purchase Agreement (PPA)
- Deciding whether demand-charge management (storage, load shifting) will pay off

**NOT for:**
- Analyzing a power *plant's* generation economics (LCOE, capacity factor) — that's generation analysis, a different lens
- Carbon accounting / RECs as a compliance question — adjacent, but a separate discipline

## Process

### 1. Read the full utility bill, not just the headline rate

The bill is several charges stacked. Identify each component and what drives it:

| Component | What it is | What drives it |
|---|---|---|
| **Energy ($/kWh)** | The commodity | Total kWh used |
| **Demand ($/kW)** | The peak power you drew in a window | Your *peak* usage (often highest 15–30 min) |
| **Capacity** | Grid reserve held for you | Peak during the system's peak |
| **Transmission & distribution** | Delivery of power | Peak and/or energy |
| **Riders / surcharges** | Regulatory add-ons | Varies |

The key insight: **demand and capacity charges are driven by your peak, not your total.** Two facilities using the same total kWh can have very different bills if one spikes and the other is flat. You can't manage what you can't see — pull 12 months of bills and itemize.

### 2. Choose a buying strategy for your risk tolerance

The supply (commodity) portion can be bought several ways:

| Strategy | How it works | Best when |
|---|---|---|
| **Fixed** | Lock one rate for the term | You need budget certainty |
| **Index** | Float with the market | You can absorb volatility, expect prices to fall |
| **Block-and-index** | Fix a % (the "block"), float the rest | Middle path — some certainty, some upside |
| **Layered / tranche** | Buy in slices over time (dollar-cost averaging) | Large loads, avoiding betting on one moment |

The tradeoff is always **certainty vs upside**: a fixed price is insurance (you pay a premium to remove volatility); index is a bet. Match the strategy to the *consequence* of a spike for your business — a manufacturer with thin margins wants more fixed; a speculative buyer with a strong balance sheet can float.

### 3. Attack the demand charge

Demand charges are the single most common hidden cost, and they're controllable without changing *how much* you use — only *when*:

- **Peak shaving** — cut the highest spikes (dispatch a battery or generator during your peak minutes, or sequence large loads so they don't overlap).
- **Load shifting** — move deferrable loads (HVAC pre-cooling, pumping, EV charging) off-peak.
- **Rate-structure check** — a different tariff (time-of-use, or a demand ratchet vs non-ratchet) can change the economics entirely.

Model the demand charge *before* investing in a fix: a battery to shave demand only pays off if the avoided demand-charge dollars exceed its cost of capital.

### 4. Evaluate renewable PPAs carefully

A Power Purchase Agreement (PPA) fixes a clean-energy price for years. Evaluate it like any long-term financial commitment:

- **Term and escalation** — how long, and does the price escalate each year (and by how much)?
- **Settlement type** — physical (you take the energy) vs financial/virtual (a hedge settled in cash) — very different risk profiles.
- **Curtailment and basis risk** — is the "price" delivered at your meter, or at the project's node, leaving you exposed to the gap between them?
- **Shape risk** — renewables generate when the sun/wind allow; if your load peaks at a different time, you're still buying the shortfall at market.

A PPA's headline "$/MWh" is only meaningful after you account for term, escalation, settlement, and shape.

### 5. Source and tag every number

Energy analysis lives or dies on data provenance:

- Pull **actual bills** (not averages) — 12 months minimum.
- Market prices from a source **with an as-of date**; a price without a date is a guess.
- Tag each input `[sourced]` (from a bill/quote) vs `[assumption]` (your estimate of future load or price).

## Verification

- [ ] The full bill was itemized into energy / demand / capacity / T&D / riders, with each driver identified
- [ ] 12 months of actual bills (not averages) were used
- [ ] The buying strategy (fixed/index/block/layered) is matched to the business's risk tolerance, with the certainty-vs-upside tradeoff stated
- [ ] Demand charges were attacked (shaving / shifting / rate-structure), and any storage investment was justified against avoided demand dollars
- [ ] Any PPA was evaluated on term, escalation, settlement type, curtailment, and shape risk — not just the headline $/MWh
- [ ] Every number is tagged [sourced] with an as-of date or [assumption]
