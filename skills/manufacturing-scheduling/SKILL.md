---
name: manufacturing-scheduling
title: 生产排程
title_en: Manufacturing Scheduling
category: 行业垂直与公共部门
category_en: Industry & Public Sector
subcategory: 制造
description: 制定与优化生产排程：有限/无限产能、正排/倒排、鼓-缓冲-绳（TOC）、SMED 换模、均衡化，并识别瓶颈与移动的约束。当需要安排生产顺序、缩短交期或提升产线吞吐时使用。
---
# Manufacturing Scheduling

## Overview

A production schedule is a plan for *where work flows* — and the central fact is that **a line's throughput is set by its bottleneck, not its average.** A schedule that keeps every non-bottleneck machine busy at 100% produces work-in-progress, not output; the bottleneck starves while the line drowns in inventory. This skill is about scheduling around that truth: find the constraint, protect it, and sequence everything else to feed it — then reduce the changeover time that eats capacity.

## When to Use

- Building or revising a production schedule for a line, cell, or plant
- Reducing lead time / work-in-progress / on-time-delivery misses
- Cutting changeover (setup) time or leveling an uneven order pattern
- Diagnosing why a line's actual throughput is far below its theoretical capacity

**NOT for:**
- Machine-level OEE measurement (availability × performance × quality) — that's *measurement*; this skill is *sequencing*
- Inventory/forecasting — use the `inventory-demand-planning` skill (scheduling consumes its output)

## Process

### 1. Map the flow and find the constraint

Before scheduling, identify the **bottleneck** — the resource whose capacity is less than the demand on it:

- Look for the operation with the longest queue, the most WIP piled in front of it, or that runs constantly while downstream idles.
- **Theory of Constraints**: throughput = the bottleneck's throughput. An hour lost *at the bottleneck* is an hour lost for the whole line; an hour saved *elsewhere* is often nothing.

Schedule the constraint first, then fit everything else around it.

### 2. Choose forward vs backward scheduling

- **Forward scheduling** — start from today, push jobs forward. Shows *when work will finish* (realistic delivery dates), but can pull in materials early.
- **Backward scheduling** — start from the due date, work backward. Shows *when each step must start*, minimizes early material staging, but can expose infeasibility (you're late before you start).

Use backward for make-to-order / meeting committed dates; use forward for make-to-stock where you want the earliest completion. State which you used and why.

### 3. Protect the bottleneck with Drum-Buffer-Rope

The Drum-Buffer-Rope (DBR) pattern is the operational core of ToC:

- **Drum** — the bottleneck sets the pace (the "drumbeat") for the whole line.
- **Buffer** — keep a *time buffer* of work in front of the bottleneck so it never starves. (Not a pile of inventory — a *time* cushion sized to absorb upstream variation.)
- **Rope** — release new work into the line only as fast as the bottleneck consumes it (tie the release to the drum). Releasing faster just piles up WIP.

The discipline is **release-gating**: don't push work into the line faster than the constraint can process it.

### 4. Reduce changeover time with SMED

Changeovers (setups) are capacity that produces nothing. SMED (Single-Minute Exchange of Die) cuts them by splitting setup work:

- **Internal setup** — work that *must* be done while the machine is stopped → convert as much as possible to:
- **External setup** — work that *can* be done while the machine is still running (staging tools, pre-heating, pre-measuring).

The four phases: (1) observe and separate internal from external, (2) convert internal to external, (3) streamline what remains internal (quick-release clamps, standardized sizes), (4) standardize and document. Shorter changeovers make smaller batches economical, which enables leveling (step 5).

### 5. Level the mix with heijunka

If demand is lumpy (big batch of A, then a big batch of B), the line sees spikes. **Heijunka** smooths production by making small, frequent batches in a repeating pattern:

```
Instead of:  AAAA...BBBB...
Leveled:     A B A B A B ...
```

Leveling requires the short changeovers from step 4. It reduces the whipsaw on upstream suppliers and labor, and stabilizes throughput. Apply it where changeover is cheap; don't force it where a long setup makes large batches genuinely economical.

### 6. Re-check the constraint as it moves

Constraints are not permanent — fix one and another appears. After each improvement, re-map the flow: the bottleneck may have shifted to a different resource. A schedule optimized for the *old* bottleneck is now wrong. Re-run the DBR logic against the new constraint.

## Verification

- [ ] The bottleneck was identified by evidence (longest queue / highest utilization / WIP pile), not assumption
- [ ] The schedule is built around the constraint (forward or backward, with the choice stated)
- [ ] Drum-Buffer-Rope is applied: bottleneck paces, a time buffer protects it, release is gated to its consumption
- [ ] Changeover time was analyzed with SMED (internal vs external separated, converted, streamlined)
- [ ] Heijunka leveling is applied only where changeover is cheap enough to justify it
- [ ] The constraint was re-checked after each change (constraints move)
