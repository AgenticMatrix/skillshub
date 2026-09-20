---
name: travel-planning
title: 旅行规划
title_en: Travel Planning
category: 生活、旅行与个人助理
category_en: Lifestyle & Personal Assistant
subcategory: 旅行规划
description: 生成可执行、可回退的旅行计划：偏好采集、签证/季节约束、路线优化、逐日安排与突发应对。当需要规划一段行程或为某一天补全安排时使用。
---
# Travel Planning

## Overview

A bad itinerary isn't missing attractions — it's full of them, packed into impossible days with no room for the trip to actually happen. Good travel planning is **constraint-first**: collect what matters (budget, pace, companions, hard dates, visas), design a route that minimizes wasted movement, fill each day realistically, and build in the fallbacks so that when one thing breaks (a missed train, rain, a closed site) the whole trip doesn't collapse. The plan is a **decision aid**, not a booking service.

> **Guardrails: this skill never books, pays, or collects personal data.** It produces a plan. Prices, hours, and entry requirements are *facts* that must be sourced with an "as of" date — never from memory.

## When to Use

- Planning a multi-day trip (route + day-by-day plan)
- Filling a gap day in an existing itinerary ("I have Thursday free in Tokyo")
- Re-planning live when something breaks ("my flight was cancelled — what now?")
- Auditing a draft itinerary for impossible days or backtracking

**NOT for:**
- Booking flights, hotels, or tickets, or handling payment/personal data
- Single-fact lookups ("what's the best hotel in X") — that's a search, not a plan

## Process

### 1. Collect constraints before designing anything

The plan is built on constraints, so gather them first — and if any are missing, ask rather than assume:

- **Hard dates and anchors**: arrival/departure, fixed events, meetings.
- **Budget** (total and per-day), and what it must cover.
- **Pace and style**: relaxed vs packed, city vs nature, solo/partner/family.
- **Companions and needs**: mobility, dietary, health, ages — these are real constraints, not footnotes.
- **Entry requirements**: visa for each country **including transit countries**, passport validity (many countries require 6 months), and health requirements (e.g., yellow-fever vaccination certificates / ICVP for certain transit routes).

A plan built on assumed preferences is a plan the user will rewrite. Spend the effort here.

### 2. Build the route as a line or a loop — no backtracking

The route is the skeleton. Optimize it before filling in days:

- **Route as a line or a loop**: arrive city A, depart city B (open-jaw) — avoid returning to A just to fly home. Compute whether **open-jaw** (multi-city ticket) beats a **round-trip** once you factor the backtracking cost.
- **Base + day-trips**: when a destination is <90 minutes away, consider staying in one base and day-tripping rather than re-packing. This is usually the difference between a relaxing trip and a moving-in/out chore.
- **Nights-per-place**: at least 2 nights per base unless a stop is a genuine transit point. One-night-everywhere itineraries are moving days, not travel days.
- **Fly vs rail**: below ~5 hours city-center-to-city-center, rail often beats flying once you add airport time. Above that, fly.
- **Transit realism**: a "half day" only if you land before ~15:00; otherwise count arrival day as a travel day, not a sightseeing day.

### 3. Fill each day realistically, with buffers

A realistic day has **1–3 anchor activities plus transit and meals**, not 8 attractions back to back:

- Cluster activities **by geography** — plan a day around one neighborhood/area, not criss-crossing the city.
- Respect **opening hours, closed days** (museums are often closed Mondays), and **seasonality/holidays** (many countries shut down for major holidays; some sites are seasonal).
- Add **explicit buffers** between timed things (a train, a booked entry). A plan with zero slack has zero resilience.
- Mark each item with its **priority tag** (see contingency below) — this is what makes the plan recoverable.

### 4. Source facts, never guess

Every price, schedule, and entry requirement is a fact to verify with an "as of" date:

- **Prices/hours**: pull from live tools/sites, and record the retrieval date. A price without a date is a guess.
- **Exchange rates**: use a source (e.g., Frankfurter / ECB, open.er-api) and **verify the currency wasn't silently dropped** (some aggregators quietly omit minor currencies — check the returned list).
- **Entry/visa rules**: verify against an official or current source — these change and are consequential.
- Where a fact can't be verified, **say it's unverified** rather than inventing a plausible number.

### 5. Build in contingency (the fallback map)

No plan survives contact with the trip. Build resilience *into* the plan rather than bolting it on:

- **Priority tags** on every item: `must-do` / `nice-to-have` / `skippable`. When time runs short, you drop from the bottom, not by agonizing.
- **Per-day fallback**: a rain-plan (indoor alternative) and a "what if the anchor is closed/cancelled" alternative for each key day.
- **Cancellation classes**: know which bookings are refundable/flexible and note deadlines — the free-cancellation window is a real planning input.
- **Live re-plan path**: keep the plan in a form (e.g., a single structured file) that can be quickly re-sorted when something breaks, and re-run the same day-filling logic on the surviving constraints.

### 6. Produce the plan as a single source of truth

Output one structured plan (JSON or a clear markdown doc) — not scattered messages — containing: the route, the day-by-day breakdown, the priority tags, the sourced facts with dates, and the contingency map. This is the artifact the user takes on the trip and the one that gets re-planned when things change.

## Quick modes

- **Gap-filler** ("I have Thursday free in X"): skip route design; run steps 3–5 for that single day against the user's existing plan.
- **Single-day**: full day plan for one location — same structure, no route.
- **Live re-plan** ("my flight was cancelled"): re-run from step 2 onward on the *current* position and remaining constraints; don't re-ask what you already know.

## Verification

- [ ] Constraints (dates, budget, pace, companions, needs) collected — missing ones asked, not assumed
- [ ] Visa/entry rules checked for every country **including transit**, plus passport validity and health requirements
- [ ] Route is a line or loop with no backtracking; open-jaw vs round-trip was compared
- [ ] Nights-per-place ≥2 for bases; day-trip vs re-pack decided by the <90-min rule; fly-vs-rail by the ~5h rule
- [ ] Arrival day is treated as a travel day unless landing before ~15:00
- [ ] Each day is geographically clustered, with 1–3 anchors, buffers, and hours/closed-days respected
- [ ] Every price/hour/rate is sourced with an "as of" date; nothing guessed; FX source verified for dropped currencies
- [ ] Every item has a priority tag, each day has a fallback, and cancellation/refund deadlines are noted
- [ ] The plan is a single structured artifact that can be re-sorted for live re-planning
