---
name: prd-writing
title: 产品需求文档（PRD）
title_en: PRD Writing
category: 商业、运营与项目管理
category_en: Business & Project Management
subcategory: 产品管理
description: 撰写以问题为先、证据支撑、可量化的产品需求文档：锁定问题陈述、定义成功指标与反指标、P0/P1/P2 优先级、非目标与验收标准。当需要把想法变成可执行的 PRD 时使用。
---
# PRD Writing

## Overview

The most common PRD mistake is starting from the *solution* ("build dark mode") and working backward to justify it. A good PRD starts from the **problem** — a customer pain expressed in evidence, not in a feature request — and derives every section from that. This skill enforces the outside-in discipline: lock the problem statement, define a measurable success metric (plus a counter-metric against gaming it), then and only then write the requirements, scoped and prioritized with explicit non-goals.

## When to Use

- Turning a feature idea into a specification the team can build against
- Tightening an existing PRD that's really a feature list
- Pushing back on solution-first requests ("what problem does this actually solve?")

**NOT for:**
- Breaking a spec into tickets — use the `to-tickets` skill after the PRD exists
- Long-form decision docs — a PRD is a specific artifact with a specific shape

## Process

### 1. Lock the problem statement (no solution language)

Write the problem in the user's terms, with the solution language stripped out. A good test: **a stranger should be able to read the problem statement and describe what "solved" looks like.**

```
Weak:   "We need dark mode."
Strong: "Users reading at night report eye strain and stop using the app after
         9pm; 34% of mobile sessions occur after dark, and night-time retention
         is 22% below daytime."
```

If the problem statement names the solution ("we need X"), it's not a problem statement — it's a feature wearing a costume. Rewrite it until it describes a *pain*, not a *build*.

### 2. Back it with evidence and tag the facts

Lead the problem with real customer evidence where possible (quotes, support tickets, data), and tag each claim by its reliability so the doc is honest about what's known vs assumed:

- `[data]` — measured ("34% of sessions after 9pm")
- `[hunch]` — believed but unproven ("users probably want…")
- `[assumption]` — a premise the plan depends on ("users will grant notification permission")

A PRD that launders `[hunch]` into a confident `[data]` claim is the root of most bad roadmaps. Keep the tags.

### 3. Define the success metric — and a counter-metric

A measurable goal makes the PRD falsifiable:

- **Success metric** — the number that proves the problem got better ("increase night-time retention from 55% to 70%").
- **Baseline** — where it is today (you need this to measure the delta).
- **Counter-metric** — the guardrail that catches gaming ("without increasing overall session count through re-engagement spam"). A metric without a counter-metric invites the team to hit the number by any means, including bad ones.

### 4. Write the requirements with priorities, not just a list

Every requirement is a *user-facing* capability, traceable back to the problem, and prioritized:

- **P0** — must ship or the problem isn't solved.
- **P1** — important, ships soon after.
- **P2** — nice-to-have, explicit backlog.

If a requirement can't trace back to the problem statement, it's scope creep — cut it or justify it separately. A PRD where "everything is P0" has no priorities at all.

### 5. Write non-goals (the out-of-scope section)

The **non-goals** section is what keeps the PRD honest and bounded:

```
Non-goals:
- Redesigning the entire settings UI (only the display theme)
- A system-wide OS theme sync (v2)
- Any change to notification frequency
```

Explicit non-goals prevent the scope from ballooning during build and give the team a place to point when "one more thing" appears.

### 6. Add acceptance criteria and open questions

- **Acceptance criteria** — the observable conditions that mean "done" (given/when/then for each P0).
- **Open questions / risks** — what's still unknown, and who resolves it by when. A PRD with no open questions is a PRD pretending certainty it doesn't have.

### 7. Keep it tight

A PRD is not a novel. Target **under ~1,200 words** for the core. If a section can't be written concisely, the thinking isn't done — compress, don't pad. Every section should earn its length.

## Verification

- [ ] The problem statement is solution-free and passes the "stranger can define solved" test
- [ ] The problem is backed by evidence, with every claim tagged [data]/[hunch]/[assumption]
- [ ] A success metric with baseline and a counter-metric are defined
- [ ] Requirements are user-facing, traceable to the problem, and prioritized P0/P1/P2
- [ ] Non-goals / out-of-scope are explicit
- [ ] Acceptance criteria exist for P0 items
- [ ] Open questions/risks are listed with owners and dates
- [ ] The core PRD is concise (< ~1,200 words), not padded
