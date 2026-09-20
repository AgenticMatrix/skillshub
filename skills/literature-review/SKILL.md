---
name: literature-review
title: 系统性文献综述
title_en: Literature Review
category: 科研与学术
category_en: Research & Academia
subcategory: 文献综述
description: 按可复现流程完成文献综述：问题界定、多库检索、去重与筛选、质量评价、批判性综合与写作。当需要系统梳理某个研究主题、撰写综述章节或背景调研时使用。
---
# Literature Review

## Overview

A literature review that merely *summarizes* papers one by one is a reading list, not a review. A real review **synthesizes** — it finds patterns, contradictions, and gaps across the literature, and argues toward a conclusion the individual papers cannot reach alone. This skill encodes the reproducible workflow (planning → search → screen → assess → synthesize → write) used in systematic and narrative reviews, so the result is defensible and auditable.

## When to Use

- Writing a thesis chapter (e.g., "Chapter 2: Literature Review") or the background of a paper
- Conducting a systematic / scoping / narrative review of a research question
- Needing an evidence map of what is known and what is contested in a field
- Building the foundation for a research proposal or grant application

**NOT for:**
- Reading a single paper deeply — that's critical reading, a sub-step you use here, not the whole task
- Retrieving one specific paper — use the `research-papers` skill for focused literature search

## Choose the review type first

| Type | Purpose | Rigor |
|---|---|---|
| **Narrative** | Broad overview of a topic | Flexible, no strict protocol |
| **Systematic** | Answer a precise question with a reproducible, exhaustive method | Protocol, PRISMA reporting |
| **Scoping** | Map the breadth of a field or clarify concepts | PRISMA-ScR |
| **Rapid** | Time-constrained synthesis for decisions | Shortened systematic method |

Say which type you are doing up front — it determines how strict the search and screening must be.

## Process

### 1. Frame the question

A vague topic ("AI in education") produces an unfinishable review. Frame a precise, answerable question. Use a framework:

- **PICO** (clinical): Population, Intervention, Comparison, Outcome
- **PICOS**: + Study design
- **SPIDER** (qualitative): Sample, Phenomenon of Interest, Design, Evaluation, Research type
- **FINER**: Feasible, Interesting, Novel, Ethical, Relevant

Write the question down. It anchors every downstream decision.

### 2. Define inclusion / exclusion criteria before searching

Decide *a priori* (before seeing results — otherwise you bias toward what you find) what qualifies:

- Date range, language, publication type (peer-reviewed vs preprint vs grey literature)
- Study design (RCT, cohort, qualitative, etc.) and population/context
- Relevance threshold to the question

### 3. Search multiple databases with a documented strategy

Two databases is a minimum; three or four is standard. Use the database-specific syntax and controlled vocabulary (e.g., MeSH terms in PubMed) rather than free text alone:

- **Boolean operators**: `("machine learning" OR "deep learning") AND (education OR teaching)`
- **Truncation**: `educat*` (matches educate, education, educator)
- **Phrase search**: `"flipped classroom"`
- **Field tags**: `ti,ab` (title/abstract), `[MeSH]`

Keep a **search log**: for each database, the exact query string, the date searched, and the number of results. This is what makes the review reproducible (and is required by PRISMA-S for reporting).

### 4. Deduplicate and screen

- **Deduplicate** across databases by DOI/PMID/title. Overlap between databases is expected; count it.
- **Screen in two stages**: title/abstract first (fast reject), then full text for the survivors. Record *reasons for exclusion* at the full-text stage.
- **Snowball both directions**: backward (check the references of included papers) and forward (find papers that cite them). This catches work the search missed.

Track the flow with the **PRISMA diagram** — four stages with counts:

```
Identification → Screening → Eligibility → Included
   (records)      (after dedup)  (full text)   (final set)
```

### 5. Assess quality, don't treat all papers equally

For each included study, appraise its quality and risk of bias with the right tool:

- **Cochrane RoB 2** — randomized trials
- **ROBINS-I** — non-randomized intervention studies
- **Newcastle-Ottawa Scale** — cohort / case-control
- **AMSTAR 2** — appraising systematic reviews themselves
- **CASP / JBI checklists** — qualitative and mixed methods

A paper's *weight* in your synthesis should reflect its quality, not its length or prestige.

### 6. Read critically (three-pass method)

For each included paper, read in three passes (Keshav's method):

1. **First pass** (~5–10 min): title, abstract, intro, conclusions, references. Decide if it's worth a second pass.
2. **Second pass** (~1 hr): read figures, tables, and section structure; annotate the main argument and evidence. Be able to summarize it to someone else.
3. **Third pass** (for the core papers only): reconstruct the work — question the assumptions, re-derive the key result, find what's missing.

Take notes in a structured, *linked* form (e.g., one atomic note per claim, not one giant document), so claims can be regrouped by concept during synthesis.

### 7. Synthesize — do not summarize

This is where most reviews fail. A synthesis is organized by **concept/theme**, not by paper:

| Summary (wrong) | Synthesis (right) |
|---|---|
| "Smith (2020) found X. Jones (2021) found Y." | "Approaches split into two camps: model-centric (Smith 2020) and data-centric (Jones 2021); the field has not reconciled them." |

Use a **synthesis matrix** (rows = papers, columns = themes/variables) to find the structure: which papers cluster on which themes, where they agree, where they contradict, and — crucially — **what no one has done yet** (the gap).

Explicitly name the gap(s). A review without a stated gap has no argument.

### 8. Write with structure and citation integrity

- Use **IMRaD** (Introduction / Methods / Results / Discussion) for empirical reviews, or a thematic structure with a clear argument for narrative reviews.
- Introduction follows the **CARS** three moves: establish the territory (what's known) → establish the niche (what's missing) → occupy the niche (this review).
- Cite precisely and **verify every citation** — title, authors, venue, year, DOI — against the source (CrossRef/DOI lookup). A fabricated or misattributed citation is disqualifying.
- Keep `references.bib` as the single source of truth; every in-text `\cite{}` must resolve to an entry, and every entry must be cited.

## Guardrails

- **No fabricated references.** If you cannot verify a citation exists, do not include it. This is a hard rule.
- **Label provenance.** Distinguish peer-reviewed / preprint / grey literature / opinion in your notes and your write-up.
- **Report the search faithfully.** If a database was not searched or a screen was single-reviewer, say so — do not imply a rigor you did not perform.

## Verification

- [ ] The review type is stated, and the question is framed precisely (PICO/SPIDER/etc.)
- [ ] Inclusion/exclusion criteria were fixed before searching
- [ ] A search log exists (query, database, date, result count) for each database searched (≥2)
- [ ] Deduplication and two-stage screening were performed, with exclusion reasons recorded
- [ ] Snowballing (backward + forward) was done
- [ ] A PRISMA-style flow diagram records counts at each stage
- [ ] Quality/risk-of-bias was assessed with an appropriate named tool
- [ ] The synthesis is organized by concept, with a stated gap — not a paper-by-paper summary
- [ ] Every citation is verified and resolvable in `references.bib`
