---
name: financial-statement-analysis
title: 财务报表分析
title_en: Financial Statement Analysis
category: 金融与财会
category_en: Finance & Accounting
subcategory: 财务分析
description: 从三大报表出发做公司财务分析：报表勾稽、五类比率（盈利/流动性/杠杆/效率/估值）、杜邦分解与红旗识别。当需要评估一家公司的财务健康、解读财报或做尽调时使用。
---
# Financial Statement Analysis

## Overview

Financial statements are a company's scorecard — but only if you can read how the three of them interlock and know which numbers are telling you the truth. This skill covers how to analyze a company from its income statement, balance sheet, and cash-flow statement: how they articulate, how to compute and interpret the five families of ratios, how to decompose return on equity, and how to spot the red flags that mean a number should be distrusted.

This skill covers **analysis of reported results**. For projecting future value (DCF, multiples), use the `company-valuation` skill.

## When to Use

- Evaluating a company's financial health before an investment, loan, or partnership
- Reading an earnings report or annual report and extracting what matters
- Due diligence on a target, vendor, or borrower
- Writing or reviewing a credit memo, equity research note, or business case

**NOT for:**
- Valuing a company (DCF / comps) — see `company-valuation`
- Building a financial model from scratch with projections — that's a separate modeling task that starts from this analysis

## Process

### 1. Get the three statements and understand how they articulate

You need all three, and you need to understand that they are one system:

- **Income statement** (a *period*): revenue → expenses → net income. Accrual-based, so "profit" ≠ "cash".
- **Balance sheet** (a *point in time*): assets = liabilities + equity.
- **Cash-flow statement** (a *period*): reconciles net income back to actual cash, split into operating / investing / financing.

Key articulation checks (a statement that doesn't tie out is a red flag before you do anything else):

- **Net income** flows into **retained earnings** on the balance sheet.
- **Non-cash items** (depreciation & amortization, stock-based compensation) are **added back** in the cash-flow statement.
- **Working-capital changes** (receivables, inventory, payables) are **adjusted** in operating cash flow.
- **Capex** is an investing-cash outflow; depreciation is the non-cash proxy that appears on the income statement.

If operating cash flow and net income diverge persistently in one direction, that is itself a finding — usually the accrual quality is the story.

### 2. Recast and normalize before computing ratios

Ratios are only meaningful on comparable inputs. Before computing, normalize:

- Separate **operating** from **non-operating** items (one-time gains/losses, impairments, disposal gains).
- Identify **non-GAAP adjustments** and be skeptical of them (see Red Flags).
- Annualize partial-year figures for comparability, and use average balance-sheet values (not year-end) when a ratio mixes a flow and a stock.

### 3. Compute and interpret the five ratio families

| Family | Question it answers | Key ratios |
|---|---|---|
| **Profitability** | Is it earning a return? | Gross margin, operating margin, net margin, ROA, ROE |
| **Liquidity** | Can it meet short-term obligations? | Current ratio, quick ratio, cash ratio |
| **Leverage / solvency** | Is debt a risk? | Debt/Equity, Debt/EBITDA, interest coverage, debt-service coverage |
| **Efficiency** | Is it using assets well? | Asset turnover, inventory turnover, receivables turnover, DSO/DIO/DPO, cash conversion cycle |
| **Valuation** | Is the price justified? | P/E, P/B, P/S, EV/EBITDA, EV/Revenue, PEG |

**Interpret against a benchmark** — a ratio is a number, not a verdict. Compare to: the company's own history (trend), peers in the same industry, and industry norms. A 1.2 current ratio is fine for a retailer with fast inventory turns and dangerous for a heavy-machinery maker with slow receivables.

**Cash conversion cycle** is one of the most informative composites:

```
CCC = DSO + DIO − DPO
     (days to collect + days to sell inventory − days to pay suppliers)
```

A shortening CCC means the company is converting sales to cash faster; a lengthening CCC is often the first sign of channel stuffing or slowing demand.

### 4. DuPont decomposition — find *where* the return comes from

ROE alone hides the mechanism. Decompose it:

```
ROE = Net Margin × Asset Turnover × Equity Multiplier
    = (NetIncome/Sales) × (Sales/Assets) × (Assets/Equity)
```

This isolates whether a high ROE comes from **margin** (pricing power), **efficiency** (asset-light model), or **leverage** (borrowing). A 25% ROE achieved purely through a 5× equity multiplier is a *different* — and riskier — company than one achieving it through a 25% margin. Always say which.

### 5. Look for the red flags

A ratio can look healthy while the underlying accounting does not. Flag these:

- **Revenue recognition aggression**: revenue growing faster than cash collections (DSO rising); channel stuffing (big sales push at period end); bill-and-hold or barter arrangements.
- **Working-capital deterioration**: receivables/inventory growing faster than sales.
- **One-time items** masquerading as recurring (a "one-time" gain that recurs every year).
- **Non-GAAP abuse**: always excluding the same real costs (SBC, restructuring) to flatter "adjusted" EBITDA.
- **Stock-based compensation** excluded from earnings — it is a real cost to shareholders.
- **Off-balance-sheet items**: operating leases (pre-ASC 842), securitizations, guarantees.
- **Related-party transactions** and other signs of self-dealing.
- **Going-concern language** or a qualified auditor opinion — read it; do not skip the audit report.
- **Debt covenants** that are close to breaching (check interest coverage trend).

## Guardrails

- **Report facts, and separate them from interpretation.** "Gross margin fell from 40% to 33%" is a fact; "the company is losing pricing power" is an interpretation — label which is which.
- **Do not invent numbers.** If a figure is not in the statements or notes, say it's not disclosed rather than estimating it silently.
- **Cite the source period** (fiscal year, quarter) for every figure. Ratios are point-in-time.

## Verification

- [ ] All three statements were obtained and the articulation checked (net income → retained earnings; cash-flow reconciliation)
- [ ] Non-operating / one-time items were separated before ratio computation
- [ ] Ratios cover all five families, computed with average balances where flow-vs-stock applies
- [ ] Every ratio was interpreted against trend, peers, and industry norms — not as a standalone number
- [ ] ROE was decomposed (DuPont) and the source of return identified
- [ ] Red flags were explicitly checked (revenue recognition, working capital, non-GAAP, SBC, off-balance-sheet, going-concern)
- [ ] Facts are separated from interpretation, and every figure cites its source period
