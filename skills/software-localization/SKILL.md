---
name: software-localization
title: 软件本地化
title_en: Software Localization
category: 翻译与本地化
category_en: Translation & Localization
subcategory: 本地化
description: 将软件做好国际化与本地化：字符串外部化、ICU 复数与插值、RTL/双向文本、伪本地化测试、术语一致性审查。当需要让应用支持多语言或审计现有 i18n 实现时使用。
---
# Software Localization

## Overview

Localization (l10n) is an **architecture** problem, not a translation problem. A codebase that hardcodes English strings and concatenates them with `+` is already broken for every other language, and retrofitting it costs more than doing it right from the start. This skill covers two distinct layers: **internationalization (i18n)** — making the code *capable* of supporting many languages — and **localization (l10n)** — actually producing and reviewing the translations for a specific locale. Most teams fail at i18n long before a translator ever sees a string.

## When to Use

- Adding multi-language support to an app (or auditing whether an existing app is even i18n-ready)
- Reviewing a PR for locale-bound bugs (hardcoded strings, concatenation, RTL)
- Reviewing translation quality (terminology consistency, placeholders, truncation)
- Setting up a pseudo-localization / RTL test pass

**NOT for:**
- Translating documentation or markdown — that's document translation (different rules: code blocks and identifiers stay untranslated)
- Interpreting between people — this is software, not interpreting

## Process

### 1. Audit the codebase for locale-bound code

Phase 1 is a **grep-based audit** for the patterns that break under other languages. Search for:

- **Hardcoded user-visible strings**: any literal string shown to a user (`"Welcome!"`), not going through a translation function.
- **String concatenation**: `"Hello, " + name` — breaks word order in languages where the greeting follows the name ("名前さん、こんにちは").
- **Hand-built plurals / dates / numbers**: `"You have " + n + " message(s)"` or manual date formatting — plural and date rules differ per locale.
- **Fixed widths / physical spacing**: a hard-coded pixel width or `margin-left` that assumes the text is a certain length.
- **Text embedded in images**: a logo or button rendered as a PNG with baked-in words.
- **Raw `sort()` / collation**: string sorting that ignores locale collation rules.
- **Physical direction**: CSS `left/right` and `text-align: left` instead of logical `start/end`.

Each hit is a candidate bug. Produce the list, then fix by externalizing.

### 2. Externalize strings correctly

Every user-visible string moves into a **source-of-truth locale file** (JSON, gettext `.po`, or ICU), referenced by a stable key:

```json
{
  "order.confirmation": "Your order {count} has been placed",
  "profile.greeting": "Hello, {name}"
}
```

- **Never use the English string as the key** (e.g., `"Welcome": "Welcome"`) — keys must be stable identifiers so a text change doesn't orphan translations.
- **Never concatenate at the call site** — the full sentence (with placeholders) lives in the file so translators control word order.
- **Use ICU MessageFormat for plurals and gender**, not ad-hoc `if (n == 1)`:

```
{count, plural, =0 {No messages} one {# message} other {# messages}}
{gender, select, male {He} female {She} other {They}}
```

CLDR plural rules define what "one"/"other" mean per language (English: 1 vs many; Russian: 1 / few / many / other; Arabic: six categories). Ad-hoc `n == 1` is wrong for a large fraction of the world's languages.

### 3. Format locale-aware, not hand-rolled

Dates, times, numbers, currency, and units must go through the platform's locale-aware APIs (`Intl` in JS, `NumberFormat`/`DateFormat` in Java, ICU elsewhere), never hand-formatted. A hardcoded `MM/DD/YYYY` or `1,234.56` is wrong for most locales (`DD.MM.YYYY`, `1 234,56`).

### 4. Test with pseudo-localization

Pseudo-localization replaces source strings with visibly-modified copies (accented characters, longer text, brackets) to expose bugs *before* real translations exist:

- **Android**: the `en-XA` (pseudo) and `ar-XB` (RTL) locales are built in.
- **Assume +30% text expansion.** German and Arabic routinely run 20–40% longer than English. A button that fits "Save" will not fit "Speichern" or "حفظ". Check truncation and wrapping at +30%.

What pseudo-localization reveals: remaining hardcoded strings (they don't get the accent treatment), concatenation artifacts, truncation/overflow, and encoding problems.

### 5. Test RTL / bidirectional layout

For Arabic, Hebrew, Persian, Urdu:

- Use **logical CSS properties** (`margin-inline-start`, `padding-inline-end`, `inset-inline-start`) instead of physical `left/right` — so a mirrored layout doesn't break spacing.
- Mirror the **layout**, not the **content**: icons, numbers, and progress direction stay directional; only the reading order and layout mirror.
- Set `lang` and `dir` attributes (`<html dir="rtl" lang="ar">`) so the browser applies correct bidi.
- Test mixed content (English brand names inside Arabic text) — the bidi algorithm handles it, but only if markup is correct.

### 6. Review translation quality

When real translations arrive, review them against a quality bar — this is where "translated but wrong" gets caught:

- **Terminology consistency**: the same concept uses the same term everywhere (e.g., always "账户" not sometimes "帐号"). Enforce with a **glossary / term base**.
- **Placeholder preservation**: `{name}` and `{count}` survive, in the right positions, with correct plural categories.
- **HTML tag / entity preservation**: inline markup (`<b>`, links) must be preserved and correctly positioned inside the translated string.
- **Translation memory reuse**: don't retranslate strings that already have approved translations; reuse and stay consistent.
- **Formality register**: match the product's tone per locale (Japanese です/ます vs plain, Spanish tú vs usted).

### 7. Track translation state

For anything beyond a handful of strings, track per-string state — `untranslated / pending / accepted / needs-review` — and a coverage audit (what fraction of keys are done). Bulk translation without a review/acceptance state silently ships machine-translated errors as if approved.

## Verification

- [ ] Grep audit found and fixed hardcoded strings, concatenation, hand-built plurals/dates, fixed widths, text-in-images, raw sort, and physical direction
- [ ] All user-visible strings externalized to a locale file with stable keys (not English-as-key)
- [ ] Plurals/gender use ICU MessageFormat, not `n == 1`
- [ ] Dates/numbers/currency go through locale-aware APIs
- [ ] Pseudo-localization run (en-XA or equivalent), and +30% expansion checked for truncation
- [ ] RTL verified with logical CSS properties and correct `lang`/`dir`
- [ ] Translation review checked terminology consistency, placeholders, and tag preservation
- [ ] Translation state (untranslated/pending/accepted) is tracked with a coverage audit
