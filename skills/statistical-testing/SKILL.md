---
name: statistical-testing
title: 统计检验
title_en: Statistical Testing
category: 数据、AI 与算法
category_en: Data, AI & Algorithms
subcategory: 统计建模
description: 为常见数据分析问题选择并执行正确的统计检验（t 检验、ANOVA、卡方、相关性等），校验前提假设并正确解读 p 值与效应量。当需要判断组间差异或变量相关性是否显著时使用。
---
# Statistical Testing

## Overview

A statistical test is easy to *run* and easy to *get wrong*. The most common failure is not a math error — it's running the wrong test for the data (a t-test on non-normal data, a chi-square with too-small cells, a Pearson correlation on non-linear data) and then over-reading the p-value that comes out. This skill is about the discipline around tests: match the test to the question and the data's shape, check the assumptions *before* trusting the result, and interpret significance alongside effect size and sample size.

## When to Use

- Answering "is this difference real or noise?" between two or more groups
- Testing whether two variables are associated
- Checking assumptions (normality, equal variance) before choosing a test

**NOT for:**
- Forecasting or analyzing time series — use the `time-series-analysis` skill
- Cleaning/preparing data — use the `data-cleaning` skill (this skill assumes clean input)

## Process

### 1. Match the question to the test type

The test follows from three things: the **type of data** (continuous vs categorical), the **number of groups**, and whether samples are **independent or paired**. Start here:

| Question | Variables | Test |
|---|---|---|
| One group vs a known value | continuous | One-sample t-test / Wilcoxon signed-rank |
| Two independent groups, means | continuous | Independent t-test (Welch) / Mann-Whitney U |
| Two paired measures (before/after) | continuous, paired | Paired t-test / Wilcoxon signed-rank |
| Three+ groups, means | continuous | One-way ANOVA / Kruskal-Wallis |
| Two categorical variables | categorical | Chi-square / Fisher's exact (small cells) |
| Two continuous variables | continuous | Pearson / Spearman / Kendall correlation |

Decision rules:

- **Independent vs paired**: paired when the same subject is measured twice or subjects are matched; pairing changes the test entirely.
- **Parametric vs non-parametric**: parametric (t, ANOVA, Pearson) assumes normality; non-parametric (Mann-Whitney, Kruskal-Wallis, Spearman) ranks the data and doesn't. When in doubt about normality, the non-parametric test is the safer default — but state the tradeoff (loss of power when the data *is* normal).

### 2. Check the assumptions before trusting the result

Every test has assumptions. Check them, and if they fail, either transform or switch tests — don't report a result from a test whose assumptions you know are violated.

- **Normality** — Shapiro-Wilk (small N) or D'Agostino (large N) on the residuals/groups.
- **Equal variance** — Levene's test; if violated, use Welch's t-test (which doesn't assume it) instead of Student's.
- **Independence** — observations must not influence each other (repeated measures on the same subject are *not* independent).
- **Chi-square cell counts** — expected counts ≥ 5; otherwise use Fisher's exact test.

Run the assumption check *before* the test, and record the result. "I ran the t-test but didn't check normality" is where wrong conclusions come from.

### 3. Run the test with named, reviewable code

Use pre-approved, explicit code rather than ad-hoc one-liners, so the test is reproducible:

```python
from scipy import stats

# Two independent groups, assume unequal variance (Welch)
t, p = stats.ttest_ind(group_a, group_b, equal_var=False)

# Normality check first
w, p_norm = stats.shapiro(group_a)

# Non-parametric alternative
u, p_mw = stats.mannwhitneyu(group_a, group_b, alternative="two-sided")
```

Always record: the test used, the statistic, the p-value, the sample sizes, and (for correlations/ANOVA) the effect size.

### 4. Interpret p-value together with effect size and context

A p-value says "how surprising is this under the null" — it does **not** say "how big is the effect":

- Report **effect size** (Cohen's d for t-tests, η² for ANOVA, r for correlation, Cramér's V for chi-square). A p < 0.05 with a tiny effect is statistically significant and practically meaningless; a large effect with p > 0.05 may just be underpowered.
- Report **sample size** — with enough N, everything is "significant"; with too little, nothing is.
- **Multiple comparisons inflate the false-positive rate.** Running 20 tests and reporting the one with p < 0.05 is p-hacking. Correct (Bonferroni, FDR) or pre-register which comparison you care about.

### 5. State the conclusion carefully

- "Reject the null" ≠ "the effect is real and important." Phrase it as: "The difference is statistically significant (p = 0.02, d = 0.3, small effect)."
- A non-significant result is **not** "no difference" — it's "we found no evidence of a difference, given this sample size." Distinguish a true null from an underpowered null.

## Anti-patterns

| Anti-pattern | Why it's wrong |
|---|---|
| t-test on non-normal data without checking | Inflated false positives/negatives |
| Pearson on non-linear data | Misses the relationship entirely (use Spearman or plot first) |
| Chi-square with expected counts < 5 | Unreliable statistic (use Fisher) |
| "p < 0.05 therefore important" | Confuses significance with effect size |
| Running 20 tests, reporting the significant one | P-hacking; no correction |
| Treating non-significant as "no effect" | Confuses absence of evidence with evidence of absence |
| Paired data analyzed as independent | Throws away the pairing, loses power, wrong test |

## Verification

- [ ] The test matches the data type, group count, and independence/paired structure
- [ ] Assumptions (normality, equal variance, independence, cell counts) were checked *before* the test and recorded
- [ ] A named, reproducible test was run (statistic, p-value, N all recorded)
- [ ] Effect size is reported alongside the p-value
- [ ] Sample size is stated, and small-N or underpowered results are flagged
- [ ] Multiple comparisons are corrected or pre-registered
- [ ] The conclusion distinguishes significance from importance, and non-significant from "no effect"
