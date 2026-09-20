---
name: contract-review
title: 合同审查
title_en: Contract Review
category: 法律、合规与安全
category_en: Legal, Compliance & Security
subcategory: 合同审查
description: 按风险分级逐条审查合同：完整性检查、立场与权力分析、关键条款基准、红旗清单、修订建议与谈判优先级。当需要审阅 NDA、SaaS/MSA、采购、并购等合同时使用。
---
# Contract Review

## Overview

A contract is a machine for allocating risk between two parties, and your job in review is to find out *where* the risk lands — specifically, where it lands on *your* side. This skill provides a clause-level methodology: verify the document is complete, understand who you are and the power dynamic, review each material clause against market benchmarks, and produce a risk-rated redline with negotiation priorities.

> **Guardrail: this skill supports human review, it does not replace it.** It produces a structured risk analysis and suggested redlines. A licensed attorney must make the final call. Never fabricate clauses, never claim a clause exists that isn't in the text, and always quote the exact language you are flagging.

## When to Use

- Reviewing a contract before signing (NDA, SaaS/MSA, purchase, employment, partnership, M&A)
- Comparing a draft against a negotiation playbook or your standard positions
- Redlining a counterparty's paper and preparing a negotiation strategy

**NOT for:**
- Providing legal advice to a client as an attorney — that's an ethical boundary this skill stays behind
- Drafting a contract from scratch — review and redline assume an existing draft

## Process

### 1. Completeness check first

Before reviewing any clause, verify the document is even a complete, coherent contract:

- **Blank fields / placeholders** (`[Party Name]`, `[Date]`, `$____`) — flag every one.
- **Missing exhibits / schedules / appendices** that the body references.
- **Signature status** — is it signed, by whom, and does the signer have authority?
- **Defined-terms consistency** — is every defined term actually used, and used consistently (same capitalization/meaning)?
- **Cross-reference integrity** — do "as set forth in Section 7.2" references point to the right places?

A contract with unresolved placeholders is not reviewable; stop and resolve those first.

### 2. Determine your position and the power dynamic

The same clause is a risk or a benefit depending on which side you are:

- **Customer vs vendor**, **buyer vs seller**, **startup vs enterprise**, **regulated vs unregulated**.
- Is this **standard-form** (take-it-or-leave-it, low negotiability) or a **negotiated** agreement (high negotiability)?
- Which party has leverage? A clause you'd demand as the larger party may be one you'd refuse as the smaller.

State your position explicitly — every risk rating is relative to it.

### 3. Review each material clause against benchmarks

Work through the material clauses. For each, identify what it says, compare it to a **market benchmark**, and rate the risk. The core clauses and typical market positions:

| Clause | What to check | Common market benchmark |
|---|---|---|
| **Limitation of liability** | Cap amount, carve-outs, consequential-damages exclusion, per-claim vs aggregate | Cap ≈ 12 months' fees; mutual consequential-damages waiver |
| **Indemnification** | Mutuality, scope, control-of-defense, relation to LoL | Mutual for third-party IP claims; uncapped indemnity is a red flag |
| **IP ownership / license** | Pre-existing vs developed, work-for-hire, feedback grants | Customer keeps its data; vendor licenses (not assigns) its platform |
| **Confidentiality** | Duration, residual-knowledge clause, return/destruction | 3–5 years; no perpetual confidentiality |
| **Warranties** | Scope, disclaimer, survival | 90-day–1-year survival of reps/warranties |
| **Term & termination** | Auto-renewal, convenience, cause, cure period, survival | Auto-renewal notice ≥ 60–90 days; cure period ≥ 30 days |
| **Data protection** | DPA, controller/processor roles, sub-processors, breach notice | 72-hour breach notification (GDPR); SCCs where personal data crosses borders |
| **Payment / pricing** | Fees, invoicing, late payment, price-change rights | No unilateral price increase mid-term |
| **Assignment / change of control** | Either party can assign on CoC? | Either party on notice/consent; no unilateral assignment |
| **Governing law / venue** | Which state, arbitration vs courts | Home jurisdiction of the weaker party; watch offshore venues |
| **Insurance** | Required coverage, limits | Liability coverage matching the cap |

### 4. Apply a traffic-light risk rating

For each material clause, rate severity relative to your side:

- 🟢 **GREEN** — at or better than market; accept.
- 🟡 **YELLOW** — deviates from market but tolerable or tradable; propose a fix or use as a concession.
- 🔴 **RED** — materially adverse; must negotiate or walk.

### 5. Run the red-flag quick scan

Beyond individual clauses, scan for these structural red flags — any one of which should stop you:

- **Uncapped liability or indemnity** on your side
- **Unilateral amendment rights** for the other party
- **No termination for convenience** for you (you're locked in)
- **Perpetual obligations / tail** surviving termination indefinitely
- **One-sided assignment** or change-of-control trigger that burdens only you
- **No cure period** — instant termination on any breach
- **Offshore / inconvenient governing law or arbitration venue**
- **Automatic renewal with a short opt-out window**
- **Residual-knowledge clauses** that let the counterparty keep your confidential info
- **M&A-specific**: broad sandbagging waiver, pro-sandbagging vs anti-sandbagging, "MAC" definition that's too favorable to the other side

### 6. Produce the redline with rationale and fallbacks

For every issue you flag, produce a redline in a fixed, reviewable format:

```
Clause:    12.4 Limitation of Liability
Issue:     Cap set at 3x annual fees; consequential damages not waived.
Severity:  RED
Proposed:  "…liability shall not exceed [12 months' fees paid in the prior 12 months]…"
           and mutual waiver of consequential damages.
Rationale: Cap materially exceeds market (12-month fees); uncapped consequential
           damages exposure for a data-heavy service.
Fallback:  Cap at 18 months' fees if the other side won't move on consequential waiver.
Priority:  Tier 1 (must-have)
```

A redline without a rationale and a fallback gives the counterparty no room to concede — and gives your own side no way to trade.

### 7. Set negotiation priorities

Bucket every issue into three tiers:

- **Tier 1 — must-haves**: non-negotiable for you (uncapped liability → cap; no cure period → 30 days).
- **Tier 2 — should-haves**: important but tradable.
- **Tier 3 — nice-to-haves**: leverage for concessions.

**Strategy: trade Tier 3 to win Tier 2, and never concede Tier 1.** Pre-deciding this prevents you from being nibbled down clause by clause.

## Guardrails

- **Quote exact language.** Flag the precise clause and quote the words you object to — never paraphrase a clause into a strawman.
- **Express uncertainty.** If a clause is ambiguous or its import depends on jurisdiction, say so rather than asserting a confident reading.
- **No hallucination.** Never invent a clause that isn't in the document; never assert a "standard" position you can't support.
- **Not legal advice.** End with the caveat that a licensed attorney must review before execution.

## Verification

- [ ] Completeness checked (placeholders, exhibits, signatures, defined terms, cross-references)
- [ ] Position and power dynamic stated, and every rating is relative to that side
- [ ] Each material clause reviewed against a stated market benchmark
- [ ] Every finding carries a traffic-light severity rating and a quoted clause
- [ ] Red-flag quick scan run, and any red flag escalated
- [ ] Each redline includes rationale, fallback, and priority tier
- [ ] Issues bucketed into Tier 1/2/3 with an explicit negotiation strategy
- [ ] Guardrails honored: exact quotes, uncertainty expressed, no fabricated clauses, not-legal-advice caveat present
