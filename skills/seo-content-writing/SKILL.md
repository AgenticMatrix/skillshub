---
name: seo-content-writing
title: SEO 内容创作
title_en: SEO Content Writing
category: 市场营销与销售
category_en: Marketing & Sales
subcategory: SEO
description: 以搜索意图为中心创作可排名的内容：关键词与意图分析、标题/元描述、E-E-A-T、页面结构、内链与 AI 搜索可见性。当需要撰写面向自然搜索的落地页、博客或内容时使用。
---
# SEO Content Writing

## Overview

Content that ranks is content that matches **search intent** — what the searcher actually wants, not just the keyword they typed. Writing for SEO is not keyword-stuffing; it is a disciplined process of (1) finding the queries people use, (2) matching each query to the right content *type and depth*, and (3) structuring the page so both the searcher and the search engine immediately see it's the best answer. This skill covers that process, including the newer reality of AI search (Google AI Overviews, ChatGPT, Perplexity) that is now competing for the same answers.

## When to Use

- Writing a landing page, blog post, or hub page intended to rank in organic search
- Auditing or rewriting existing content that isn't ranking
- Deciding what content to create to capture a topic (content strategy at the page level)
- Optimizing content to be cited by AI search / answer engines

**NOT for:**
- Technical SEO (crawlability, Core Web Vitals, schema, sitemaps) — that's a site-audit task; this skill covers the *content*
- Paid ads or conversion copywriting — see `copywriting` for persuasion; SEO and conversion copy overlap but have different goals

## Process

### 1. Find the query and identify the search intent

Start from the keyword, but don't stop there — classify **intent**, because intent determines everything downstream:

| Intent | What the searcher wants | Content form |
|---|---|---|
| **Informational** | Learn / understand | Guide, explainer, listicle, definition |
| **Navigational** | Reach a specific site | (usually not worth targeting unless it's your own brand) |
| **Commercial** | Compare options before buying | Comparison, "best X", review, vs-post |
| **Transactional** | Do/buy now | Product, pricing, landing page |

A query like "best noise-cancelling headphones" is commercial-intent — a 3,000-word explainer on *how* ANC works will not rank for it, because that's not what the searcher wants. Match the form and depth to the intent, and match the intent to the page type.

Check the **SERP itself**: what currently ranks for the query tells you the intent and the depth Google expects (are they all listicles? then write a listicle, and make yours better).

### 2. Validate and cluster keywords

- Target a **primary keyword** per page, plus a small set of **secondary/supporting** terms (semantic variations, long-tail) — not a pile of unrelated keywords.
- Don't chase raw volume: a high-volume query you can't actually satisfy wastes effort. Prioritize by **volume × relevance × achievable difficulty**.
- Group related queries into a **cluster** served by one pillar page + supporting pages, so the site covers the whole topic rather than cannibalizing itself.

### 3. Write the title and meta description

These are the ranking signals and the click-through pitch:

- **Title tag** ≈ 50–60 characters, lead with the primary keyword, front-load the most important words, and make it a *promise* ("7 Best Noise-Cancelling Headphones (2025, Tested)").
- **Meta description** ≈ 150–155 characters, summarize the value, include the keyword, and give a reason to click. It doesn't directly rank, but it drives CTR, which matters.
- One H1 per page, matching intent and (ideally) containing the primary keyword.

### 4. Structure the page for the searcher and the crawler

- **H1 → H2 → H3 hierarchy**, logical and descriptive — headings are how both readers and engines scan structure. Use the keyword naturally in H2s where it fits, never forced.
- **Answer early**: lead with the direct answer / key takeaway above the fold, then support it. Don't bury the answer under three paragraphs of throat-clearing.
- **Semantic HTML**: lists, tables, and `<strong>` where they aid scanning; write for humans, mark up for machines.
- **Readability**: short paragraphs, one idea per section, concrete specifics over abstraction.
- **Keyword density ~0.5–1.5%** is a *symptom* of natural writing, not a target — write for the topic and the keyword will appear naturally. Stuffing is a ranking penalty, not a tactic.
- **E-E-A-T signals** (Experience, Expertise, Authoritativeness, Trustworthiness): show first-hand experience, name the author with real credentials, cite sources, keep content accurate and current. For "Your Money or Your Life" topics (health, finance, legal), this is non-negotiable.

### 5. Add internal links and a CTA

- **Internal linking** distributes authority and helps engines understand topic relationships. Link *from* related pages *to* this one using descriptive anchor text, and link *out* to your supporting pages.
- End with a **clear CTA** matched to intent (read next, download, buy) — a page that ranks but doesn't advance the visitor wastes the traffic.

### 6. Optimize for AI search / answer engines

An increasing share of "search" is an AI synthesizing an answer from sources. To be the source it cites:

- **Structure for extraction**: a direct answer in a `<p>`/`<h2>` immediately after the question, with the key facts as scannable, quotable sentences.
- **Be citable**: concrete data points, named sources, clear definitions — AI models cite content that is specific, current, and authoritative.
- **Provide `llms.txt` / `llms-full.txt`** at the site root so AI crawlers and agents can read your content cleanly.
- **Agent-ready content**: keep facts machine-verifiable and unambiguous; the same clarity that helps an LLM extract helps a human too.

### 7. Review before publish

- Read it aloud — does it actually satisfy the searcher's intent, or just mention the keyword?
- Check title/meta/heading lengths and keyword placement (front-loaded, natural).
- Confirm one primary intent per page and no keyword cannibalization with another page.
- Verify every claim is accurate and dated — dated content (with a visible "updated" line) signals freshness.

## Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| Keyword stuffing | Penalized, and unreadable |
| Ignoring search intent | Wrong content type can't rank no matter how well written |
| One keyword per page, no cluster | Site cannibalizes itself; no topical authority |
| No internal links | Authority stranded, topics disconnected |
| AI-generated fluff with no experience | Fails E-E-A-T; indistinguishable from every other article |
| Targeting a keyword you can't outrank | Volume without reachability is wasted effort |

## Verification

- [ ] Primary keyword and search intent identified, and the content form matches intent
- [ ] The SERP for the query was checked to confirm the expected depth/form
- [ ] Title ≤ ~60 chars and meta ≤ ~155 chars, keyword front-loaded
- [ ] One H1; logical H2/H3 hierarchy with the keyword used naturally
- [ ] The direct answer appears above the fold
- [ ] E-E-A-T signals present (experience, author, sources, currency)
- [ ] Internal links added with descriptive anchor text; a clear CTA closes the page
- [ ] Content is extractable for AI search (quotable answer near the question; llms.txt noted)
- [ ] No keyword stuffing; no cannibalization with another page
