---
name: data-cleaning
title: 数据清洗与画像
title_en: Data Cleaning & Profiling
category: 数据、AI 与算法
category_en: Data, AI & Algorithms
subcategory: 数据清洗
description: 用 pandas 对数据集做结构化画像与清洗（缺失值、重复、类型、异常值），产出可复现、幂等、不覆盖原始数据的清洗结果。当拿到一份陌生数据、需要在下游建模前清洗，或要审计数据质量时使用。
---
# Data Cleaning & Profiling

## Overview

"Garbage in, garbage out" is not a warning to add to a slide — it is the reason most analyses fail. Before you aggregate, model, or visualize, you must know what the data actually *is*: its shape, types, missingness, duplicates, and distributions. This skill covers two tightly-coupled activities: **profiling** (measuring data quality without changing anything) and **cleaning** (fixing the problems profiling finds, in a way that is reproducible and safe).

The non-negotiable rules: **never overwrite the source data**, and **make every cleaning step idempotent** (running it twice gives the same result).

## When to Use

- You just received a CSV/Excel/table you've never seen and need to understand it
- You need to clean data before analysis, modeling, or loading into a pipeline
- You're auditing data quality (completeness, uniqueness, validity, consistency)
- Downstream code is producing wrong results and you suspect the input

**NOT for:**
- Writing SQL to transform data in the database — use the `sql-analytics` skill
- Exploratory analysis / visualization of already-clean data — profile first, then that work begins

## Process

### 1. Profile before you touch anything

Profiling is **read-only**. Run it first, on a copy of the data in memory, and produce a report before writing any transform. A minimal profile answers, per column and for the table as a whole:

```python
import pandas as pd

df = pd.read_csv("data.csv")
print("shape:", df.shape)
print("duplicated rows:", df.duplicated().sum())
print("duplicated columns:", df.columns[df.columns.duplicated()].tolist())
print("memory:", df.memory_usage(deep=True).sum() / 1e6, "MB")

# Per-column profile
profile = pd.DataFrame({
    "dtype": df.dtypes,
    "null_count": df.isna().sum(),
    "null_pct": df.isna().mean().round(4),
    "nunique": df.nunique(),
})
```

**Normalize null tokens before counting.** A column read as strings often encodes missingness as `"", "nan", "NULL", "None", "?", "N/A", "-"`, `±inf`, or whitespace. These are all "missing" and must be normalized before you trust `null_count`:

```python
NULL_TOKENS = {"", "nan", "null", "none", "?", "n/a", "na", "-", "inf", "-inf", "infinity"}
for col in df.select_dtypes(include="object").columns:
    df[col] = df[col].astype("string").str.strip()
    df[col] = df[col].where(~df[col].str.lower().isin(NULL_TOKENS))
```

Only after this step does `df.isna()` mean what you think it means.

For numeric columns, add `min/max/mean/median/std` and flag IQR outliers; for date columns, flag parse failures and out-of-range values. For a large file (~2M+ rows), profile on a sample first and say so — the profile is then an estimate, not an exact count.

### 2. Decide, don't silently drop

For each problem the profile finds, make an **explicit decision** and record it. The default is *not* "drop rows". Common decisions and their rules:

| Problem | Options (pick deliberately) | Guardrail |
|---|---|---|
| Missing values | drop, fill (mean/median/mode/forward), flag column, leave as NULL | Never drop the whole row unless the miss is sparse AND the field is essential |
| Duplicate rows | keep first/last, drop all | Dedup on a **stable key** (id / timestamp), not position — re-sorting the file must not change which row survives |
| Wrong dtype | `pd.to_numeric(errors="coerce")`, `pd.to_datetime(errors="coerce")` | `errors="coerce"` turns garbage into NaN — then inspect *what* became NaN before moving on |
| Outliers | winsorize, cap, flag, leave | Do not delete outliers silently; they may be the signal |
| Inconsistent strings | trim, case-fold, map synonyms | Use a canonical mapping, not ad-hoc `replace` chains |

### 3. Coerce types with `errors="coerce"` — then audit the coercion

Coercion is where silent data loss happens. `pd.to_numeric(s, errors="coerce")` converts any unparseable value to `NaN`. That's fine *if* you then look at what got coerced:

```python
numeric = pd.to_numeric(df["amount"], errors="coerce")
coerced = df["amount"][numeric.isna() & df["amount"].notna()]
print("values lost to coercion:", coerced.unique())
```

If `"1,234.50"` (thousands separator) or `"$12"` is being coerced to NaN, fix the parsing, don't silently accept the loss:

```python
df["amount"] = df["amount"].str.replace(r"[$,]", "", regex=True)
```

### 4. Clean with named, reviewable steps

Structure the cleaning as a sequence of small, named functions — the same principle as SQL CTEs. Each function does one thing and can be inspected and unit-tested:

```python
def strip_string_columns(df):
    return df.assign(**{c: df[c].str.strip() for c in df.select_dtypes(include="object").columns})

def normalize_nulls(df, tokens=NULL_TOKENS):
    out = df.copy()
    for col in out.select_dtypes(include=["object", "string"]).columns:
        out[col] = out[col].astype("string").str.strip()
        out[col] = out[col].where(~out[col].str.lower().isin(tokens))
    return out

def drop_duplicates_on_key(df, key):
    return df.drop_duplicates(subset=key, keep="first")

def coerce_numeric(df, col):
    return df.assign(**{col: pd.to_numeric(df[col], errors="coerce")})
```

Compose them into a single pipeline so the whole clean is reproducible:

```python
clean = (df.pipe(normalize_nulls)
           .pipe(strip_string_columns)
           .pipe(drop_duplicates_on_key, "id")
           .pipe(coerce_numeric, "amount"))
```

### 5. Write to a named output and show a diff

Never overwrite the source file. Write the cleaned result to an **explicitly named** output path, and report what changed:

```python
clean.to_csv("data.clean.csv", index=False)

print(f"rows: {len(df)} -> {len(clean)} ({len(df)-len(clean)} dropped)")
print(f"columns: {len(df.columns)} -> {len(clean.columns)}")
# report null counts before/after for the columns you touched
```

A human reviewing your work should be able to see, at a glance, *what* you changed and *why* — not just that you produced a new file.

### 6. Make it idempotent

Running the cleaning twice on the already-clean output must not change it further. This is what makes the result safe to rerun in a pipeline:

- `drop_duplicates` on a stable key is idempotent (once deduped, deduping again does nothing).
- `strip` is idempotent; `lower()` is idempotent; but a `fill_na` that fills "missing" with a *generated* value (e.g., `-1`) is only idempotent if the fill value is itself treated as missing on the next pass.
- Avoid steps whose outcome depends on row order unless you sort by a stable key first.

## pandas discipline

Use vectorized operations over loops, and modern pandas idioms:

- **No `.iterrows()`** — it is ~100x slower and unreadable. Vectorize or use `.apply()` only as a last resort.
- **Use `.loc[]` / `.iloc[]`, not chained indexing** (`df[df.x>0]["y"] = 1` may act on a copy — `SettingWithCopyWarning`). Assign with `df.loc[df.x > 0, "y"] = 1`.
- **Call `.copy()`** when you intentionally branch a DataFrame, so downstream mutation doesn't corrupt the original.
- **Categorical dtype** for low-cardinality string columns (e.g., `country`, `status`) saves memory and speeds group-by.
- **`memory_usage(deep=True)`** — the default `memory_usage()` undercounts object/string columns.
- Avoid deprecated APIs (`.append()`, `.ix`); use `pd.concat` / `.iloc`.

## Verification

Before declaring the data clean, confirm:

- [ ] A read-only profile was produced before any transform (shape, dtypes, nulls, duplicates, distributions)
- [ ] Null tokens were normalized before null counts were trusted
- [ ] Every missing value / duplicate / outlier / dtype decision was explicit and recorded, not a silent drop
- [ ] Type coercion used `errors="coerce"` *and* the coerced-to-NaN values were inspected
- [ ] Deduplication used a stable key, not row position
- [ ] The source file was never overwritten; output went to a named path
- [ ] A before/after diff (row/column counts, key null counts) was reported
- [ ] The pipeline is idempotent — running it on its own output changes nothing
- [ ] No `.iterrows()`, no chained indexing, no deprecated pandas APIs
