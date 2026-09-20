---
name: government-contracting
title: 政府采购与合同
title_en: Government Contracting
category: 行业垂直与公共部门
category_en: Industry & Public Sector
subcategory: 政府
description: 依据法规条款（如 FAR）编制政府采购文件：独立成本估算（IGCE）的费率叠加、SOW/PWS 撰写、市场调研，每一步都标注法规出处。当需要编制或审查政府采购/合同文档时使用。
---
# Government Contracting

## Overview

Government contracting has one rule above all: **every step traces to an enabling statute or regulation.** Unlike commercial work — where a reasonable practice suffices — a government acquisition must cite its authority (the Federal Acquisition Regulation in the US, or the equivalent procurement code elsewhere), because an uncitable step is a protest waiting to happen. This skill is about producing acquisition documents (cost estimates, statements of work, market research) that are defensible precisely because each element points at the clause that authorizes it.

> **Guardrail: this supports, not replaces, contracting officers and counsel.** Do not fabricate regulation citations — if you can't verify a clause, say so rather than inventing a FAR number.

## When to Use

- Building an Independent Government Cost Estimate (IGCE) for a procurement
- Writing or reviewing a Statement of Work (SOW) / Performance Work Statement (PWS)
- Conducting market research to justify an acquisition approach
- Preparing a grant budget or a cost-reimbursement estimate

**NOT for:**
- Commercial contracts (which don't require regulation anchors) — use the `contract-review` skill
- Legal advice on a specific procurement — that's counsel's call

## Process

### 1. Cite the authority for every step

The core discipline: no unreferenced steps. For each element of the document, name the regulation that requires or permits it:

- A cost estimate's format → the relevant cost-principles clause.
- A performance work statement's structure → the clause that mandates performance-based acquisition.
- A market-research step → the clause that requires it before certain methods.

**Never fabricate a citation.** If you're unsure of the exact clause, say "verify against the current [FAR/CFR/state code]" rather than guessing a number. A wrong citation is worse than a flagged one.

### 2. Build the IGCE with a rate-stack

An Independent Government Cost Estimate builds up the price the same way the contractor will, layer by layer:

```
Direct labor   (hours × loaded direct rate)
+ Fringe       (benefits, as a % of direct labor)
+ Overhead     (indirect costs, allocated)
+ G&A          (general & administrative)
+ Profit / fee (allowed rate, fixed by contract type)
= Total estimated cost
```

- **Match the contract type**: fixed-price (FFP) carries more risk for the contractor, so profit/risk is typically higher; cost-reimbursement and time-and-materials have different structures and fee rules.
- **Don't hardcode** a labor rate from memory — source it (prevailing wage, salary survey, or a documented estimate) and say where it came from.
- Show the arithmetic; a number with no buildup is unauditable.

### 3. Write the SOW / PWS as outcomes, not a recipe

The distinction matters and is often a compliance point:

- **Statement of Work (SOW)** — tells the contractor *how* (tasks, methods). Appropriate when the government must control the approach.
- **Performance Work Statement (PWS)** — tells the contractor *what outcome* is required, leaving the *how* to them. Required in many cases by performance-based-acquisition rules.

A PWS states the required result, the performance standard, and how it will be measured — not a step-by-step method. Verify which your authority requires for the specific acquisition; using a task-based SOW where a PWS is required is a common finding.

### 4. Do market research before the method, not after

Acquisition strategy is supposed to *follow* market research, not justify a pre-chosen approach:

- What does the commercial market actually offer? Can it be bought off-the-shelf, or is it custom?
- Is the requirement being over-specified (locking out commercial solutions)?
- What is the realistic cost, based on what others pay (public contract data where available)?

Record what you found and where — a market-research step with no source is the same as no market research.

### 5. Apply the document-completeness and traceability checks

Before the document is done:

- **Every estimate line** traces to a source or a labeled assumption.
- **Every requirement** traces to a need, not a vendor's brochure.
- **Every citation** resolves to a real, current clause.
- **Blank fields / placeholders** are filled or explicitly flagged.

## Verification

- [ ] Every step cites its authority (FAR/CFR/state code), with no fabricated clause numbers
- [ ] The IGCE is built as a rate-stack (labor → fringe → overhead → G&A → fee), with arithmetic shown
- [ ] The contract type (FFP / cost-reimbursement / T&M) matches the rate structure and risk
- [ ] SOW vs PWS is distinguished, and the correct form used for the authority
- [ ] Market research was done before the method was fixed, with sources recorded
- [ ] Estimate lines trace to sources or labeled assumptions; requirements trace to needs
- [ ] The "not legal advice / contracting-officer review required" caveat is present
