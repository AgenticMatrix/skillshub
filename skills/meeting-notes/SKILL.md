---
name: meeting-notes
title: 会议纪要
title_en: Meeting Notes
category: 办公与生产力
category_en: Office & Productivity
subcategory: 会议纪要
description: 产出可执行、可追溯的会议纪要：决策（含理由与重开条件）、行动项（单一负责人+截止日期）、开放问题与下一步。当需要记录或整理会议内容时使用。
---
# Meeting Notes

## Overview

Most meeting notes are a transcript dressed as a summary — a wall of "what was discussed" with no way to tell what was *decided* or who is doing *what by when*. A useful set of notes does the opposite: it separates **decisions** (with the reasoning behind them) from **discussion**, and turns the rest into **action items with a single owner and a concrete deadline**. If someone who wasn't in the room can't reconstruct what they need to do from your notes, the notes failed.

## When to Use

- Capturing meeting outcomes (decision, planning, review, 1:1, standup)
- Turning a raw transcript or your own rough notes into a clean summary
- Producing notes a teammate can act on without re-reading the whole meeting

**NOT for:**
- Recording a verbatim transcript — this is a *summary with structure*, not a transcription
- Analyzing your own speaking style — that's a different, self-improvement task

## Process

### 1. Put the metadata up top

Start with a header so the notes are self-contained:

```
Meeting: <topic>              Date: <date>
Attendees: <names>            Note-taker: <you>
Agenda: <the stated agenda>
```

### 2. Separate decisions from discussion

The single most important structural move. A **decision** is a commitment ("we will use Postgres, not Mongo"); **discussion** is everything that led up to it. Record decisions with three parts:

```
DECISION: <what was decided>
Rationale: <the one or two reasons that carried it>
Reopen when: <what would make us revisit this — or "none">
```

The "reopen when" line is what keeps a decision from becoming a silently-forever commitment — it records *when this should be questioned again*.

### 3. Capture action items with one owner + one deadline

An action item without an owner is a wish; without a deadline it's a hope. Format:

```
ACTION: <what> — Owner: <one name> — Due: <date>
```

Rules:

- **One named owner per action** — "the team" or "everyone" is nobody.
- **A concrete deadline** — "next week" is not a date.
- **A verb, not a topic** — "update the runbook" is an action; "runbook" is a topic.

### 4. Log open questions and the parking lot

- **Open questions** — things raised but unresolved, each with the person who'll get an answer (or a date to revisit).
- **Parking lot** — valid topics that came up but are off-agenda; they go here so they're not lost, and stay out of the decision/action flow.

### 5. Tag the provenance of facts

If a number or commitment was stated in the meeting but not verified, say so. Don't let "verbal" facts masquerade as confirmed:

```
- [verbal] "Latency is down 40%" — Jim, unconfirmed
- [confirmed] Q3 revenue = $1.2M — from the deck, slide 4
```

Distinguishing "someone said it" from "we verified it" is what keeps notes honest. When you're summarizing someone else's transcript and a fact is unclear, mark it `[unclear]` rather than guessing.

### 6. End with next steps

Close with the forward-looking list: the next meeting/checkpoint, the key actions due first, and any decision that's blocking progress. A reader should be able to act from the bottom of the notes alone.

## Per-type adjustments

- **Decision meeting**: pre-read sent, options on the table, decider named *before* debate, and the decision + reopen-when recorded. "If it wasn't recorded, it didn't happen."
- **1:1**: focus on decisions, commitments, and follow-ups — not a transcript of the conversation.
- **Sprint/planning**: decisions and blockers up top, action items with owners/dates, parking lot for deferred items.

## Verification

- [ ] Metadata (meeting, date, attendees, note-taker, agenda) present
- [ ] Decisions are separated from discussion, each with rationale and a "reopen when" condition
- [ ] Every action item has exactly one named owner and a concrete date
- [ ] Open questions and parking-lot items are logged separately
- [ ] Facts are provenance-tagged ([verbal] vs [confirmed] vs [unclear])
- [ ] The notes end with actionable next steps a non-attendee could follow
