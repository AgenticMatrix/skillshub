---
name: faq-knowledge-base
title: FAQ 与知识库构建
title_en: FAQ & Knowledge Base
category: 客户服务与支持
category_en: Customer Service
subcategory: 知识库
description: 从工单、搜索日志等真实来源挖掘高频问题，构建分类清晰、答案模板化、可维护的 FAQ 与知识库。当需要搭建或重构自助服务知识库时使用。
---
# FAQ & Knowledge Base

## Overview

A knowledge base that nobody wrote with data is a graveyard of guesses — it answers the questions the *team* thinks customers have, not the ones customers actually ask. This skill builds FAQs and knowledge bases the other way around: **mine the real questions first** (support tickets, search queries, chat logs), then structure answers around them using a consistent template and a maintainable taxonomy. The result is a self-service resource that actually deflects tickets.

## When to Use

- Building a new FAQ / help center / knowledge base from scratch
- Reorganizing an existing KB that isn't reducing support volume
- Turning a backlog of support tickets into self-service content
- Auditing KB coverage against what customers actually ask

**NOT for:**
- Answering live tickets in the moment — this is about building the *resource*, not triage (though the question-mining here feeds triage)
- Designing a chat/voice bot — the taxonomy and answers here can feed one, but bot architecture is separate

## Process

### 1. Mine the real questions

Start with data, not intuition. Extract the questions customers actually ask, from:

- **Support tickets** (last 90 days) — cluster by topic; a question recurring 3+ times is FAQ material. Capture the *exact phrasing* customers use.
- **Search-query mining** — especially **zero-result searches** in your help center: these are questions your KB fails to answer at all (the highest-value gap).
- **Chat logs, forum posts, social, sales calls, NPS comments** — questions that reach you through non-ticket channels.
- **Internal tribal knowledge** — the questions your best agents answer from memory.

For each question, record the **customer's own words** — the KB must use their language, not internal jargon ("I want to cancel" ≠ "subscription churn event").

### 2. Prioritize with the 80/20 rule

The **top ~20% of questions account for ~80% of volume**. Write those first and write them well. A KB with 30 excellent answers to the questions everyone asks beats 300 shallow answers to questions nobody does. Use ticket volume and search volume to rank.

### 3. Design the taxonomy

Structure matters as much as the answers:

- **5–8 top-level categories**, each with **3–7 subcategories**, each holding **5–15 questions** — shallow enough to navigate, deep enough to be specific.
- **Search-first** navigation: most users will search, not browse, so titles and headings must use the customer's phrasing.
- Add a **"popular"** section and **contextual** links ("related articles") so users find answers from wherever they land.
- Every question belongs in exactly one place; if you can't place it, the taxonomy is wrong.

### 4. Write answers with a consistent template

A good KB answer is fast to scan and dead-ends at a resolution. Use a fixed structure:

```
Direct Answer → Explanation → Steps → (Screenshot) → Related Questions → Still Need Help?
```

1. **Direct answer** — a one-liner that fully answers the question, first, in plain language.
2. **Explanation** — the necessary context, only if needed.
3. **Steps** — numbered, imperative, each one a single action. If there's a UI, mirror the customer's screen and use their terms.
4. **Screenshot** — where a visual is genuinely faster than text (don't screenshot for its own sake).
5. **Related questions** — link to the adjacent FAQ entries.
6. **Still need help?** — the escalation path (contact channel), so a user who isn't helped has a way out.

Use a **three-tier answer depth** where appropriate:

| Tier | Content |
|---|---|
| **Summary** | One line — the direct answer |
| **Detail** | The steps / explanation |
| **Deep** | Edge cases, links to documentation |

This lets the same answer serve both a quick scan and a deep need.

### 5. Match tone and language

- **Plain language**, customer's terms, not internal jargon ("cancel" not "terminate subscription"; "your bill" not "invoice AR-14").
- **Empathetic but concise** — acknowledge the situation briefly ("We're sorry your payment failed"), then get to the fix. Don't bury the answer in empathy.
- **Active, specific, confident** — "Do this" not "You may want to consider…".

### 6. Set maintenance rules up front

A KB rots. Decide the lifecycle rules when you build it:

- **Update trigger**: when a ticket reveals an answer is wrong or missing, fix the answer as part of closing that ticket.
- **Coverage review**: periodically re-run the zero-result search mining and ticket clustering; any recurring question without an article is a gap to fill.
- **Retirement criteria**: an article that's never viewed or no longer applies is removed (or merged), not left to go stale — a stale article is worse than none, because it erodes trust.
- **Ownership**: a named owner per category who reviews it on a schedule.

## Verification

- [ ] Questions were mined from real sources (tickets, zero-result searches, chat), not assumed
- [ ] Questions are recorded in the customer's own phrasing
- [ ] The 80/20 priority is applied — top questions written first and best
- [ ] Taxonomy is 5–8 × 3–7 × 5–15 and every question has exactly one home
- [ ] Every answer follows the Direct Answer → Steps → Related → Still Need Help template
- [ ] Language uses customer terms, not internal jargon
- [ ] Maintenance rules (update trigger, coverage review, retirement, owner) are defined
- [ ] Zero-result searches were checked and their gaps closed or explicitly deferred
