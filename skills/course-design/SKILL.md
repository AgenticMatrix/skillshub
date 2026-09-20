---
name: course-design
title: 课程设计
title_en: Course Design
category: 教育与培训
category_en: Education & Training
subcategory: 课程设计
description: 用逆向设计与布鲁姆分类法设计课程：学习目标、评估证据、学习活动三阶段对齐，产出教学大纲、单元计划与测评方案。当需要设计一门课程、培训或教学单元时使用。
---
# Course Design

## Overview

Most courses are designed *forward* — pick a textbook, list topics, then wonder why students don't hit the goals. Effective course design runs the other way. This skill uses **backward design** (Wiggins & McTighe's Understanding by Design) and **constructive alignment** (Biggs): start from what learners must be able to *do* by the end, then design the assessment that proves they can do it, and *only then* choose the content and activities that get them there. The output is a coherent plan where goals, evidence, and teaching all point the same direction.

## When to Use

- Designing a new course, training program, workshop, or learning module
- Reorganizing an existing course whose assessments don't match its goals
- Writing learning objectives that are actually measurable
- Building a rubric or assessment plan for a unit

**NOT for:**
- Tutoring a single learner through a specific question — that's teaching-in-the-moment, not design
- Generating quiz questions in bulk without a goal — assessment design (below) starts from objectives, not from the quiz

## Process

### 1. Write measurable learning objectives (Stage 1 — desired results)

An objective must specify a **behavior you can observe**, not a topic you'll cover. Use the **ABCD** form:

- **A**udience — who ("the learner will be able to…")
- **B**ehavior — an observable verb (never "understand", "know", "appreciate" — those can't be observed)
- **C**ondition — under what circumstances ("given a dataset…")
- **D**egree — the standard ("…with ≥90% accuracy")

Choose the verb from **Bloom's revised taxonomy** at the right cognitive level:

| Level | Sample measurable verbs |
|---|---|
| Remember | define, list, recall, identify |
| Understand | explain, summarize, classify, compare |
| Apply | use, compute, implement, solve |
| Analyze | differentiate, organize, attribute, debug |
| Evaluate | critique, judge, prioritize, defend |
| Create | design, construct, plan, compose |

A weak objective ("understand object-oriented programming") becomes strong when it names the behavior and level: "Given a specification, the learner will be able to **design** (Create) class hierarchies that model it."

Each course should have a small number of **big-picture goals** (enduring understandings) decomposed into **enabling objectives** per unit.

### 2. Design the assessment evidence (Stage 2)

Before choosing any activity, decide **what evidence would prove** each objective is met. This is the backward step most people skip.

- **Formative** assessment (during learning, low-stakes): quizzes, exit tickets, in-class checks — tells you *and the learner* what's landing.
- **Summative** assessment (end of unit/course, graded): project, exam, portfolio — the final evidence.
- For each objective, there must be **at least one assessment item that directly measures it**. If an objective has no assessment, it's a wish, not a goal. Map them explicitly:

```
Objective 2 (Apply: "implement a REST endpoint")  ←  Summative: project Milestone 2
Objective 4 (Evaluate: "critique a schema design") ←  Summative: design-review essay + rubric
```

### 3. Build the rubric with the assessment

For any performance task, define the **criteria, levels, and descriptors** *before* learners do the work:

- **Analytic rubric**: one scale per criterion, summed — best for grading and feedback.
- **Holistic rubric**: one overall judgment — fast, but coarse feedback.
- **Single-point rubric**: describes only the proficient level, with columns for "above"/"below" — best for growth-focused feedback.

A rubric must describe what performance *looks like* at each level in concrete terms ("uses at least three distinct sources with correct citations"), not vague adjectives ("good analysis").

### 4. Plan the learning activities (Stage 3)

Only now choose content and activities — and only those that directly prepare learners for the Stage 2 evidence. This is **constructive alignment**: every activity serves an objective.

- **Chunk** content into small, coherent units (working-memory limits; Mayer's cognitive-load principles).
- **Scaffold** toward independence: model → guided practice → independent practice, fading support (Vygotsky's ZPD).
- A single lesson follows a **timed arc**: hook (engage, ~5 min) → review/activate prior knowledge → new content (chunked) → guided practice → independent work → debrief → preview next.
- For each unit, plan a **differentiation** row: how to scaffold *down* for struggling learners and extend *up* for fast ones.

### 5. Assemble the syllabus and scope-and-sequence

Produce the deliverable artifacts:

1. **Syllabus** — course description, learning objectives (the ABCD list), grading weights aligned to objectives, and a weekly schedule.
2. **Scope-and-sequence** — the units in order, each with its objectives, assessment, and a line justifying the ordering (prerequisites, spiraling complexity).
3. **Assessment map** — objective → assessment item → rubric.

### 6. Self-check the alignment

The single most valuable check: walk every objective and confirm it has (a) a measurable verb at the right level, (b) assessment evidence, and (c) activities that teach to it. If any link is missing, the course is misaligned — fix that before polishing.

## Verification

- [ ] Every learning objective is in ABCD form with an observable verb at a named Bloom's level
- [ ] Big-picture goals are decomposed into enabling objectives per unit
- [ ] Every objective maps to at least one assessment item that directly measures it (no orphan objectives)
- [ ] Formative and summative assessments are both planned, with rubrics defined *before* learners work
- [ ] Rubrics describe concrete performance at each level, not vague adjectives
- [ ] Every activity can be traced to an objective (constructive alignment); content is chunked and scaffolded
- [ ] Lessons follow the timed arc (hook → review → new content → guided → independent → debrief → preview)
- [ ] Differentiation (scaffold down / extend up) is planned per unit
- [ ] A syllabus, scope-and-sequence, and assessment map are produced
