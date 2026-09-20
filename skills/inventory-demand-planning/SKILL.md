---
name: inventory-demand-planning
title: 库存与需求计划
title_en: Inventory & Demand Planning
category: 商业、运营与项目管理
category_en: Business & Project Management
subcategory: 库存管理
description: 做库存与需求计划：选择正确的预测方法、计算安全库存与再订货点、用 ABC/XYZ 分类分级管理、处理间歇性需求。当需要降低库存成本、避免缺货或设置补货规则时使用。
---
# Inventory & Demand Planning

## Overview

Inventory is money sitting still, and demand is the only thing that tells you how much of it should be there. The two failure modes are symmetric and both expensive: **too much** (cash tied up in stock that turns slowly, plus carrying cost) and **too little** (stock-outs, missed sales, expedited freight). This skill is about matching inventory to *uncertain* demand: pick a forecast method that fits the data, size safety stock for the actual variability, and manage the exceptions (the "long tail" of intermittent items) differently from the predictable core.

## When to Use

- Setting reorder points, safety-stock levels, or order quantities
- Choosing and evaluating a demand forecast method
- Classifying inventory for differential management (ABC/XYZ)
- Reducing excess inventory or preventing recurring stock-outs

**NOT for:**
- Production sequencing — use the `manufacturing-scheduling` skill
- One-off purchasing decisions without a demand signal — this is about *recurring* planning

## Process

### 1. Understand the two numbers: how much, and how variable

Demand is not a single number; it's a **distribution** with a level and a spread:

- **Level** — the average rate (units/week).
- **Variability** — how much it swings (standard deviation), plus **lead time** and its own variability.

Safety stock exists *only because of variability*. If demand and lead time were perfectly predictable, you'd carry no safety stock at all. So measure the variability before you size anything — a safety-stock number built on a guessed variability is a guess wearing a formula.

### 2. Pick the forecast method to fit the data

No single method is "best"; the right one depends on the data's shape:

| Method | Fits | Notes |
|---|---|---|
| **Moving average / SES** | Flat, no trend/season | Simple exponential smoothing |
| **Holt** | Trend, no season | Level + trend |
| **Holt-Winters** | Trend + season | Level + trend + seasonality |
| **STL / ML** | Complex, multiple seasonalities | More power, more data needed |
| **Croston's** | **Intermittent** demand (many zeroes) | Specialized for the long tail |

**Evaluate on error, not on fit.** Measure forecast accuracy out-of-sample with **MAPE** (mean absolute % error) and **WMAPE** (volume-weighted) plus **bias** (is it systematically high or low?). A forecast that looks great in-sample but blows up on holdout data is overfit. Report the error alongside the forecast — a point forecast with no error band is a false precision.

### 3. Size safety stock and reorder point for the variability

The classic model, applied to the actual numbers:

```
Safety stock  = Z × σ_demand_during_lead_time
Reorder point = (avg demand × lead time) + safety stock
```

- **Z** is the service level (Z = 1.65 for ~95%, 2.33 for ~99%). Higher service level → more safety stock; it's an explicit tradeoff, so make it one ("we accept a 5% stock-out risk on A-items").
- **σ during lead time** combines demand variability *and* lead-time variability — if your supplier's lead time swings wildly, that's real risk to cover, not noise to ignore.
- **Intermittent items (Croston's)** need a different approach — a normal-distribution safety stock overstates what you need for items that sell 0, 0, 0, 5, 0.

### 4. Set order quantities with EOQ — and know its assumptions

**Economic Order Quantity** balances ordering cost against holding cost:

```
EOQ = √(2 × D × S / H)     D = annual demand, S = setup/order cost, H = holding cost/unit
```

EOQ is a useful starting point but it *assumes* constant demand and constant cost — if demand is lumpy or order costs are negligible (common with cheap digital ordering), EOQ misleads. Use it as a sanity check, not a rule, and note when its assumptions don't hold.

### 5. Classify with ABC/XYZ and manage differently

Not all SKUs deserve equal attention:

- **ABC** (by value): A = few items, most of the value → manage tightly. C = many items, little value → automate, don't over-manage.
- **XYZ** (by demand predictability): X = stable, Y = variable, Z = erratic. An A-Z item (high value, erratic) needs real attention; a C-X item (low value, stable) needs almost none.

The point is **differential management**: apply your scarce planning effort where the value and the uncertainty intersect (A-Y, A-Z), and let the trivial many run on simple rules. A one-size-fits-all rule over-manages the cheap items and under-manages the expensive ones.

### 6. Track and correct

- **Monitor bias**: if the forecast is consistently high, inventory climbs; consistently low, you stock out. Correct the method, not just the numbers.
- **Review the classification** periodically — an item's ABC/XYZ class changes as demand does.
- **Act on the exceptions**: the long tail of slow/erratic items is where most dead stock lives — set explicit disposal/discount triggers.

## Verification

- [ ] Demand variability and lead-time variability were measured before safety stock was sized
- [ ] The forecast method matches the data shape (flat / trend / seasonal / intermittent)
- [ ] Forecast error (MAPE/WMAPE/bias) is reported alongside the forecast
- [ ] Safety stock and reorder point use an explicit service level (Z), stated as a tradeoff
- [ ] EOQ is used only as a sanity check, with its assumptions noted
- [ ] Inventory is classified ABC/XYZ and managed differentially (effort where value × uncertainty is high)
- [ ] Bias is monitored and classification reviewed on a schedule
