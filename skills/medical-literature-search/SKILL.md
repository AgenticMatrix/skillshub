---
name: medical-literature-search
title: 医学文献检索
title_en: Medical Literature Search
category: 医疗健康与生命科学
category_en: Healthcare & Life Sciences
subcategory: 医学文献
description: 用 PICO 与 MeSH/布尔检索式在 PubMed 等多库中检索医学文献，并对每条引用做 PMID/DOI 核实，杜绝编造引用。当需要检索临床证据、做系统综述或循证决策时使用。
---
# Medical Literature Search

## Overview

In medicine, the cost of a wrong citation is not embarrassment — it's a clinical decision made on a reference that doesn't exist. This skill is about searching the biomedical literature rigorously and, just as importantly, about **verifying every citation before you present it**. The core discipline: a reference is only as good as the PMID/DOI you have confirmed, and anything you cannot confirm is marked `[UNVERIFIED]` rather than passed off as fact.

## When to Use

- Building the evidence base for a clinical question, guideline, or systematic review
- Searching PubMed / Semantic Scholar / bioRxiv-medRxiv / CrossRef for studies
- Verifying a set of references (checking that PMIDs, DOIs, titles, and authors actually match)

**NOT for:**
- Summarizing a patient's chart or writing a note — use the `clinical-note-summarization` skill
- Non-medical literature review — use the `literature-review` skill (this skill is the clinical/MeSH-specific variant)

## Process

### 1. Frame the question with PICO

Translate a vague clinical question into a structured, searchable one:

- **P** — Patient/Population/Problem
- **I** — Intervention (or exposure)
- **C** — Comparison (if any)
- **O** — Outcome

"Does aspirin prevent heart attacks in diabetics?" becomes: P = adults with diabetes, I = low-dose aspirin, C = placebo/no aspirin, O = myocardial infarction. Each element becomes a cluster of search terms.

### 2. Build the search string: Boolean + MeSH

Combine **controlled vocabulary (MeSH)** with free text, linked by Boolean operators:

```
("Diabetes Mellitus"[MeSH] OR "diabetes"[tiab] OR "diabetic"[tiab])
AND
("aspirin"[MeSH] OR "acetylsalicylic acid"[tiab] OR "antiplatelet"[tiab])
AND
("myocardial infarction"[MeSH] OR "heart attack"[tiab] OR "cardiovascular events"[tiab])
```

Rules:

- Use **MeSH terms** for concepts the database indexes, plus **free-text `[tiab]`** (title/abstract) to catch un-indexed or recent records.
- **Truncation** (`prevent*`) and **phrase quotes** (`"heart attack"`) expand recall.
- Balance **sensitivity** (broad, more results) vs **specificity** (narrow, more relevant) — state which you're optimizing for.

### 3. Search multiple databases

One database is not enough for a defensible search. At minimum: **PubMed** (E-utilities API for reproducibility) plus at least one of **Semantic Scholar**, **bioRxiv/medRxiv** (preprints), and **CrossRef**. Record, for each database: the exact query, the date, and the result count — this is what makes the search reproducible.

### 4. Verify every citation (the anti-hallucination rule)

**Never cite from memory.** Every reference you present must be verified against a source:

- For each PMID/DOI, **fetch and confirm** that the title, authors, venue, and year match what you intend to cite.
- Do a **DOI read-back**: resolve the DOI and check it returns the paper you think it does, not a different one.
- Mark any citation you cannot fully verify as `[UNVERIFIED]` — and do not present it as established.

Store verification explicitly in the bibliography so it is auditable:

```
verified = true/false
verified_by = <source queried, e.g. PubMed E-utilities>
verified_on = <date>
```

### 5. Rank by evidence, not by convenience

When synthesizing, weight sources by design, from strongest to weakest:

```
Systematic review / meta-analysis
  > Randomized controlled trial
    > Cohort study
      > Case-control
        > Case series / case report
          > Expert opinion / narrative
```

A single RCT does not outweigh a well-conducted systematic review on the same question. Say *what kind of evidence* each source is, not just that it exists.

### 6. Snowball deterministically

Backward (references of included papers) and forward (papers citing them) snowballing is standard, but do it **deterministically**: a fixed rule (e.g., "check references of all included RCTs; forward-cite the 5 most-cited included papers"), not ad hoc. Record what you snowballed so the review is reproducible.

## Guardrails

- **No fabricated citations.** If a reference can't be verified, it is `[UNVERIFIED]` or it is dropped — never invented.
- **Distinguish preprint from peer-reviewed.** bioRxiv/medRxiv are preprints; label them as such.
- **This is not clinical advice.** Searching and synthesizing literature is not diagnosing or treating a patient. Do not present search results as a treatment recommendation.

## Verification

- [ ] The question is framed in PICO before searching
- [ ] The search uses MeSH + free text, linked by Boolean operators, with a stated sensitivity/specificity tradeoff
- [ ] At least two databases were searched, with query/date/count recorded for each
- [ ] Every presented citation has a verified PMID/DOI with matching title/authors/venue/year
- [ ] `[UNVERIFIED]` flags are applied to anything not fully confirmed, and none are presented as established
- [ ] Evidence hierarchy was applied (SR > RCT > cohort > …), and source types are labeled
- [ ] Snowballing was deterministic and recorded
- [ ] Preprints are labeled; no treatment recommendation is made
