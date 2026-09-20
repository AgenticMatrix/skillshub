---
name: resume-screening
title: 简历筛选与评估
title_en: Resume Screening
category: 人力资源与招聘
category_en: HR & Recruitment
subcategory: 简历筛选
description: 结构化筛选简历：ATS 解析审计、JD 关键词对齐、人工速读、真实性与一致性核查，输出证据支撑的评分卡与入围名单。当需要从一批简历中筛选候选人时使用。
---
# Resume Screening

## Overview

Screening a pile of resumes by "feel" is how you hire the person who writes a good resume, not the person who does the job. This skill makes screening **structured and evidence-based**: every score is backed by a quote from the resume, every candidate is judged against the same weighted criteria derived from the job, and the output is a defensible shortlist plus an interview kit — not a vibe.

> **Guardrail: the hiring decision stays human.** This skill produces a ranked shortlist and flags inconsistencies as open questions. It never invents facts, never predicts who will be hired, and never uses protected attributes (gender, age, ethnicity, disability, etc.) as criteria.

## When to Use

- Screening a batch of resumes against a job description
- Auditing whether a specific resume will parse cleanly through an ATS
- Building a structured, weighted scorecard for a role before screening begins

**NOT for:**
- Designing the interview itself — use the `structured-interviewing` skill (this skill ends at the shortlist)
- Writing a resume for a candidate — that's a different task entirely

## Process

### 1. Derive the scorecard from the job — before reading any resume

The single most important step: build a **weighted scorecard** from the job description *first*, so you don't anchor on the first strong resume you see. For each requirement, define a weight and what "evidence" looks like:

```
Role: Senior Backend Engineer (Java/Spring)
Dimensions (weights sum to 100):
  - Java + Spring depth          30
  - Distributed systems / DB      25
  - System design / architecture  20
  - Production experience (scale) 15
  - Communication / leadership    10
Evidence rule: a point is awarded only for a specific, dated, quantified
claim in the resume — a bare keyword mention earns zero.
```

Translate the JD's must-haves and nice-to-haves into explicit "exact / synonym / absent" terms so keyword matching is systematic, not vibes.

### 2. Audit ATS / machine parsing

Most resumes first pass through an ATS that converts them to text — and that conversion silently drops content. Check for the common failure modes:

- **Headers/footers** are skipped by parsers (contact info there is lost)
- **Tables and multi-column layouts** scramble reading order
- **Text boxes and images** (e.g., a skills "chart") are invisible to parsers
- **Non-standard section headings** (e.g., "My Journey" instead of "Experience") break section detection
- **Date-format inconsistency**, non-standard file formats, and fancy Unicode characters corrupt fields

If a resume has these problems, note that its *content* may be stronger than its *parsed text* suggests — and flag the risk rather than silently scoring only what parsed.

### 3. Score against the JD with evidence

For each dimension, extract the *specific evidence* — not just keywords. Distinguish:

| Signal | Meaning |
|---|---|
| Keyword in a skills dump ("Java, Spring, Kafka") | Weak — self-asserted, no proof |
| Keyword in a dated role bullet ("Led migration of 12 services to Spring Boot, cut p99 by 40%") | Strong — placed in context, tied to outcome |
| Quantified result ("…reduced AWS spend 30%") | Strongest — the Google XYZ formula: "Accomplished X as measured by Y by doing Z" |

Weight placement too: a skill proven in the **top third of page one and inside role bullets** counts more than one buried in a keyword list. Give a point only when there's a quote to support it — **"no quote, no points."**

### 4. Apply the human-skim lens

A recruiter will spend ~7 seconds on the first pass. Check what that first pass sees:

- Is the **most relevant experience visible in the first screen**? Or buried on page two?
- Does it pass the **six-second test** — can you tell role, level, and trajectory instantly?
- **Quantified-bullet ratio**: what fraction of bullets have numbers? A resume of pure responsibilities with zero outcomes signals a candidate who thinks in duties, not results.
- **Buzzword audit**: inflated language ("synergy," "world-class," "rockstar") with no specifics underneath.

### 5. Run the truth & consistency pass

Before finalizing a score, check internal consistency — and flag, don't silently "fix":

- **Dates overlap or contradict** across jobs and education (e.g., two full-time roles the same year)
- **Title inflation** — does the claimed title match the described scope?
- **Gaps and short stints** — note them as *open questions* for the interview, not as disqualifiers (there are legitimate reasons)
- **Company/role description mismatch** — does the bullet's responsibility plausibly fit the stated title?

Record these as questions on the interview kit, phrased neutrally ("I noticed a gap between 2021 and 2022 — can you tell me about that?").

### 6. Output the shortlist + interview kit

Produce, for each candidate above the bar:

1. A **weighted scorecard** — score per dimension, with the supporting quote for each.
2. A **verdict** (advance / borderline / decline) with the one-line reason.
3. An **interview kit** — the open questions from the consistency pass, plus the gaps to probe.

And a ranked shortlist across the batch, so the hiring manager sees *why* one candidate outranks another — every rank tied to evidence, not a feeling.

## Guardrails

- **No fabrication**: never invent a skill, number, or job for a candidate. If it's not in the resume, it's not scored.
- **No prediction**: never estimate "probability of getting hired" or make offer decisions.
- **No protected attributes** as criteria, explicitly.
- **Inconsistencies are questions, not verdicts** — surface them, don't assume the worst.

## Verification

- [ ] The weighted scorecard was defined from the JD *before* any resume was read
- [ ] ATS parse risks were flagged where present
- [ ] Every point awarded has a specific, quoted, dated piece of evidence ("no quote, no points")
- [ ] Truth/consistency pass checked dates, titles, gaps, and mismatches
- [ ] Inconsistencies were recorded as neutral interview questions, not disqualifiers
- [ ] The output includes a weighted scorecard, verdict, and interview kit per candidate
- [ ] The shortlist ranking is justified by the scorecard, not by a narrative impression
- [ ] Guardrails honored: nothing fabricated, no predictions, no protected attributes
