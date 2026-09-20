---
name: time-series-analysis
title: 时间序列分析
title_en: Time Series Analysis
category: 数据、AI 与算法
category_en: Data, AI & Algorithms
subcategory: 数据分析
description: 分析与变换时间序列数据：重采样、滚动/滞后特征、平稳性检验、趋势与季节性分解、自相关分析与朴素预测。当需要分析带时间维度的数据（销量、指标、传感器）时使用。
---
# Time Series Analysis

## Overview

Time-series data breaks the core assumption of ordinary statistics — that observations are independent. In a series, each point depends on the points before it, and ignoring that structure (treating a trend or seasonality as noise, or a lag as a causal effect) produces confident wrong answers. This skill covers how to handle time correctly: set the index, handle irregularity, decompose into trend/seasonality/residual, test stationarity, and read autocorrelation — the foundations you need before any forecasting or modeling.

## When to Use

- Analyzing any metric over time: sales, traffic, sensor readings, financial series, DAU
- Preparing time data for forecasting or modeling (lags, rolling features, stationarity)
- Diagnosing whether a "change" is a real shift or just seasonality/noise

**NOT for:**
- Statistical tests on independent observations — use the `statistical-testing` skill
- Cleaning missing/duplicate data — use `data-cleaning` first, then this skill

## Process

### 1. Set a proper datetime index and handle irregularity

The first step is making time *first-class*:

```python
df["ts"] = pd.to_datetime(df["ts"])
df = df.set_index("ts").sort_index()
```

Then audit the series for **irregularity**:

- **Duplicate timestamps** — aggregate them (mean/sum) before any analysis.
- **Gaps** — missing periods. Decide whether to leave them (most models need a regular grid) or reindex:

```python
df = df.asfreq("D")   # or: df.resample("D").asfreq()
```

- **Irregular sampling** — if the series isn't on a fixed interval, resample to one (`"H"`, `"D"`, `"W"`, `"M"`) with an aggregation rule (`sum`, `mean`, `last`).

A series with gaps or duplicates silently corrupts every downstream rolling/lag computation. Fix this first.

### 2. Decompose before you model

Split the series so you can see its parts:

```
Series = Trend + Seasonality + Residual
```

- **Trend** — the long-run direction (up/down).
- **Seasonality** — a fixed, repeating cycle (daily, weekly, yearly).
- **Residual** — what's left (ideally noise).

Use `seasonal_decompose` or STL (better with strong/evolving seasonality):

```python
from statsmodels.tsa.seasonal import seasonal_decompose
res = seasonal_decompose(df["value"], model="additive", period=7)
```

The decomposition tells you whether a "spike" is a real anomaly (in the residual) or just seasonality (in the seasonal component). **Don't model what seasonality already explains.**

### 3. Check stationarity

Most classical models (ARIMA) require a **stationary** series — one whose statistical properties don't depend on when you look. Trend and seasonality violate stationarity.

- **ADF test** (Augmented Dickey-Fuller): null hypothesis is "non-stationary"; a p < 0.05 suggests you can reject non-stationarity.
- If non-stationary, **difference** it (first-difference for trend; seasonal-difference for seasonality) until it's stationary, and record what you did.

### 4. Understand autocorrelation (ACF/PACF)

The defining feature of a time series is that points near each other in time are correlated:

- **ACF** — correlation between the series and its lags (how long past values influence today).
- **PACF** — the *direct* correlation at each lag, after removing the effect of intermediate lags.

Plot both. They tell you:
- Whether there's **structure to model** (significant spikes) or it's **white noise** (everything within the bands → nothing to forecast).
- Which **lag structure** a model should use (the PACF cut-off hints at the AR order; the ACF at the MA order).

### 5. Engineer the features models actually need

- **Lags / leads**: `df["value"].shift(1)` — yesterday's value, last week's value.
- **Rolling / expanding windows**: `df["value"].rolling(7).mean()` — the 7-day moving average smooths noise; expanding windows give cumulative stats.
- **Differences**: `df["value"].diff()` — period-over-period change (turn a trend into a signal about *rate of change*).

These are the inputs to forecasting models and the features for any "predict the next period" task.

### 6. Start with a naive baseline before anything fancy

Before any model, establish a **naive forecast** and beat it:

- **Persistence**: next value = last value.
- **Seasonal naive**: next value = value one season ago (e.g., "next Monday = last Monday").

If your sophisticated model can't beat the seasonal-naive baseline, it's not earning its complexity. Report the baseline always.

## Verification

- [ ] The index is a sorted datetime index; duplicates aggregated and gaps handled (reindex/resample)
- [ ] The series was decomposed into trend/seasonality/residual and each examined
- [ ] Stationarity was tested (ADF) and differencing applied if needed, with the transform recorded
- [ ] ACF/PACF were plotted and interpreted (structure vs white noise; lag order)
- [ ] Lags, rolling/expanding windows, and differences were engineered as needed
- [ ] A naive/seasonal-naive baseline is reported and any model is compared against it
- [ ] Seasonality is not mistaken for anomaly, and vice versa
