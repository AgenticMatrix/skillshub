---
name: clinical-note-summarization
title: 临床病历摘要
title_en: Clinical Note Summarization
category: 医疗健康与生命科学
category_en: Healthcare & Life Sciences
subcategory: 病历摘要
description: 按 SOAP 结构对病历/临床记录做忠实摘要：不臆造、不越界推断、保留临床语义、标注缺失与歧义。当需要压缩病历、交接班总结或生成转诊摘要时使用。
---
# Clinical Note Summarization

## Overview

A clinical summary is a **compression of what is stated**, not an interpretation of what is implied. The failure mode that matters most here is fabrication — an AI "helpfully" filling a gap with a plausible-but-invented finding, or inferring a diagnosis the note never made. This skill enforces the discipline that makes a summary safe to hand a clinician: every claim in the output traces to a statement in the source, nothing is invented, and what is missing or ambiguous is said to be missing or ambiguous.

> **Guardrail: this produces documentation support, not medical care.** The output is not a diagnosis and never recommends treatment. A clinician must review it.

## When to Use

- Summarizing a progress note, discharge summary, consult, or transfer note
- Producing a handoff / sign-out summary between clinicians
- Condensing a long encounter into a structured SOAP note for review

**NOT for:**
- Searching or synthesizing the literature — use `medical-literature-search`
- Triaging symptoms or ranking a differential diagnosis — that's a diagnostic-support task with its own stricter rules, not documentation

## Process

### 1. Structure with SOAP

Organize the summary into the four SOAP sections — and make empty sections **explicit**, never silently omitted:

- **S**ubjective — the patient's reported symptoms and history (in their own words, not your paraphrase of meaning)
- **O**bjective — measurable findings: vitals, labs, exam results, imaging. Numbers copied exactly.
- **A**ssessment — the clinician's stated diagnosis/impression (only what is *stated*)
- **P**lan — medications, orders, follow-up (only what is *stated*)

If a section has no content in the source, write it as an explicit empty section (e.g., "**Assessment:** not stated in the source") rather than dropping it — an absent section reads as a data loss, and a clinician scanning for "Assessment" should find either the content or the gap.

### 2. Preserve clinical meaning — do not reinterpret

- **Copy numbers and values exactly**: "BP 142/88" is not "elevated blood pressure." Preserve the raw value; if a reference range is relevant, state it separately.
- **Keep negations and qualifiers**: "no acute findings" ≠ "normal"; "possible" ≠ "confirmed"; "rule out" ≠ "ruled out." A summary that drops "no" or "possible" changes the meaning catastrophically.
- **Retain units and timing**: "50 mg daily" ≠ "50 mg"; "at discharge" ≠ "at admission."
- **Do not infer beyond the text.** If the note says "chest pain," the summary says "chest pain," not "angina." If a diagnosis isn't stated, don't supply one.

### 3. Flag what is missing or ambiguous

The summary's job includes surfacing gaps, not just compressing:

- Missing values → "not recorded"
- Ambiguous/illegible entries → "unclear in source"
- Contradictions → "note states X in one place and Y in another" (do not silently pick one)
- Corroborating-but-not-stated interpretations → leave them out, or mark clearly as "not in source"

### 4. Write for the next clinician

- Lead with **identity and context**: patient, date, encounter type, author, and the reason for the note.
- Use **standard terminology** (the source's terms, not invented synonyms).
- **Be shorter than the source, but lose nothing material.** If a detail would change a downstream decision, it stays.

## Guardrails

- **No fabrication**: every factual claim maps to a statement in the source. Nothing is invented to "complete" the picture.
- **No inference beyond stated**: do not add a diagnosis, severity, or causal claim the source doesn't make.
- **Not medical advice**: the summary documents; it does not diagnose, triage, or treat. A clinician must review before any clinical use.

## Verification

- [ ] Structured in SOAP, with empty sections stated explicitly (not omitted)
- [ ] Every claim traces to a statement in the source; nothing invented
- [ ] Numbers, units, timing, negations, and qualifiers copied exactly (no reinterpretation)
- [ ] Missing, ambiguous, and contradictory entries are flagged, not silently resolved
- [ ] No diagnosis or severity was inferred beyond what the source states
- [ ] Identity/context (patient, date, encounter type, author) is present
- [ ] The "not medical advice / clinician review required" caveat is present
