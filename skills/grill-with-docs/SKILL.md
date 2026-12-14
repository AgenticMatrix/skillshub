---
name: grill-with-docs
title: 带文档追问
title_en: Grill With Docs
category: 软件研发与 IT
category_en: Software & IT
subcategory: 架构设计
description: "在连番追问澄清方案的同时，同步产出 ADR（架构决策记录）与术语表（glossary），把讨论中的决策落成可追溯文档。适用于需要边评审边留痕的设计讨论。"
author: Matt Pocock
license: MIT
---
> 来源（Source）：mattpocock/skills（MIT）。合并上游 `grilling` 与 `domain-modeling` 能力，并把 `domain-modeling` 作为随附参考内联。

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.

---

## 同步产出文档（ADR 与术语表）

本技能在追问澄清的同时，把决策即时沉淀为文档（对应上游 `domain-modeling`）：

- 当某个术语模糊、冲突或过载时，立即锐化为规范术语并写入 `GLOSSARY.md`（按需惰性创建）。
- 当做出重要的、将来不应被重新讨论的架构决策时，记录 ADR 到 `docs/adr/`（如 `0001-xxx.md`）。

完整的文档规则见随附参考：`references/domain-modeling.md`，以及其中的 `ADR-FORMAT.md`、`GLOSSARY-FORMAT.md` 模板。
