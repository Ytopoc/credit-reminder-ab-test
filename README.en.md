# Credit Reminder A/B Test

**Language:** [Українська](README.md) · **English**

A/B test of a pinned chat reminder shown when a user has a low credit balance, in a product where users pay with in-app credits to chat. The goal of the onboarding zone is to increase conversion to the first payment.

---

## Contents

1. [Context and hypothesis](#1-context-and-hypothesis)
2. [Baseline from historical data](#2-baseline-from-historical-data)
3. [Sample size and required test duration](#3-sample-size-and-required-test-duration)
4. [Test integrity checks](#4-test-integrity-checks)
5. [Results](#5-results)
6. [Stability of the effect over time](#6-stability-of-the-effect-over-time)
7. [Recommendation](#7-recommendation)
8. [Repository structure](#repository-structure)
9. [How to reproduce](#how-to-reproduce)

---

## 1. Context and hypothesis

**Product context.** Users chat using an in-app currency (credits). On sign-up they get 20 bonus credits. When credits run out, trying to send a message in chat triggers a "not enough credits" message.

**Hypothesis.** Showing a pinned reminder in the chat to users whose balance has dropped to ≤5 credits will push them to make their first payment before they hit the frustrating "not enough credits" wall and churn.

**Treatment.**
- Control (`match=0`): unchanged.
- Test (`match=1`): a pinned message appears once the balance falls to ≤5 credits and stays until the user makes their first payment; after the payment it disappears permanently.

**Split:** 50/50 on new registrations.

**Metrics.**
- *Primary (ITT):* conversion to first payment over the full registered cohort.
- *Secondary:* conversion among users who reached the trigger (`date_spent_15_credits is not null`) - the actual audience of the treatment.

---

## 2. Baseline from historical data

Pre-launch data (9 days, ~60k registrations):

- **Overall conversion to first payment:** **5.45%**.
- **Share of users who reach the trigger** (spent ≥15 credits → ≤5 left): **37.3%** - the potential audience of the reminder.
- **Conversion among eligible users:** **14.4%** - 2.6x higher than the overall rate.

**Time from registration to first payment (among paying users):**

| Time since registration | Share of payments |
|---|---:|
| ≤ 1 day | 53% |
| ≤ 7 days | 74% |
| ≤ 14 days | 80% |
| ≤ 30 days | 86% |
| tail | up to 100+ days |

**Implication for test design:** to evaluate a cohort reliably, give it at least 14 days to "mature" (21-30 days is better).

![Time from registration to first payment](reports/figures/01_time_to_payment.png)

---

## 3. Sample size and required test duration

**Parameters:** two-sided z-test for proportions, alpha = 5%, power = 80%, 50/50 split.
**Baseline conversion:** 5.45% (from historical data, primary ITT).
**Daily traffic:** median of full days in current data - **~3,500/day**.

| MDE (rel.) | n per group | Total | Days @ 3,500/day |
|---|---:|---:|---:|
| 3% | 306,832 | 613,664 | ~175 |
| 5% | 111,474 | 222,947 | ~64 |
| 7% | 57,389 | 114,777 | **~33** |
| 10% | 28,496 | 56,991 | ~16 |
| 15% | 12,940 | 25,879 | ~8 |
| 20% | 7,431 | 14,862 | ~4 |

**Recommended test duration: 28-35 days.**

- Reliably detects **MDE 7%**.
- Covers at least 2 full weekly cycles (neutralizes day-of-week effects).
- Gives ≥14 days of "maturation" for most registered cohorts.

> Smaller MDEs (3-5%) require 2-6 months and are not justified for a reminder - it is unlikely to deliver <5% lift; larger MDEs (15-20%) are not cautious enough for a product decision.

![Required test duration](reports/figures/02_sample_size_curve.png)

---

## 4. Test integrity checks

- **SRM (sample ratio mismatch):** 50.03% of users in test (62,649 of 125,217), chi² p = **0.82** → no imbalance.
- **Treatment delivery:**
    - Control: 0.2% of eligible users saw the reminder (essentially zero - likely instrumentation noise).
    - Test: **57.7%** of eligible users saw the reminder.
    - The remaining eligible test users likely paid before the trigger fired or hit edge cases (348 and 352 users in the respective groups paid before the `spent_15_credits` event).
- **Duration:** registrations span March 14 to April 18 - **36 days**, sufficient for the planned MDE ~7%.

**Verdict:** the test is technically valid, the intended audience received the treatment, results can be analyzed.

---

## 5. Results

### Primary metric: overall conversion to first payment (ITT, full cohort)

| Group | Users | Payments | Conversion | 95% CI |
|---|---:|---:|---:|---|
| Control | 62,568 | 3,506 | **5.60%** | [5.43%, 5.79%] |
| Test | 62,649 | 3,731 | **5.96%** | [5.77%, 6.14%] |

- **Absolute lift:** +0.35 pp, 95% CI [+0.09, +0.61]
- **Relative lift:** **+6.28%**
- **p-value (two-sided):** **0.0076** → statistically significant at 5%.

### Secondary: conversion among eligible users (those who could actually see the reminder)

| Group | Eligible | Payments | Conversion |
|---|---:|---:|---:|
| Control | 25,695 | 3,463 | **13.48%** |
| Test | 25,858 | 3,682 | **14.24%** |

- Lift: +0.76 pp = **+5.65% rel.**, p = **0.012** → also significant.

**Both metrics move in the same direction; the effect is consistent.**

![Main results: control vs test](reports/figures/03_main_results.png)

---

## 6. Stability of the effect over time

Checking that the effect is not a one-off blip or a novelty effect:

- **Cumulative conversion** of both groups stabilizes after ~2 weeks; the 5.60% vs 5.96% gap holds until the end of the test.
- **Weekly conversion** for control fluctuates 5.0-5.9%, while test stays above 5.7%. The gap does not shrink over time → novelty effect unlikely.
- **By day of week** the effect is present in almost every day (control 5.2-5.9%, test 5.8-6.3%) - a stable pattern.

**Risks to monitor after release:**

- Long conversion tail (up to 3+ months) - part of the effect may still materialize.
- Seasonality or external product-level events.
- Cannibalization by other UX prompts if they appear nearby.

![Cumulative conversion over time](reports/figures/04_cumulative_over_time.png)

---

## 7. Recommendation

### Decision: roll the pinned reminder out to 100% of traffic

**Arguments in favor:**

1. The test was run cleanly: the split is balanced (SRM p=0.82), treatment delivery hit the intended audience, and 36 days of registration cover the planned power for MDE ~7%.
2. The primary metric shows **+6.28% relative lift** in conversion to first payment, p=0.0076. The 95% CI on absolute lift [+0.09 pp, +0.61 pp] does not contain zero.
3. The secondary metric (conversion among eligible) consistently shows **+5.65%**, p=0.012 - the effect is not an artifact of ITT averaging.
4. The effect is stable across time and across days of the week; no novelty detected.
5. The treated audience is ~37% of registrations, so a full rollout implies an expected annual uplift of about **+6% to first-payment conversion**, which is material for the onboarding zone.

**To do before/after release:**

- **Monitor for 4 weeks post-ramp:** conversion to first payment, ARPU, retention D7/D30 (to confirm we are not "squeezing" weak users at the expense of future retention).
- **Investigate the delivery gap:** only 57.7% of eligible users in the test saw the reminder - worth digging into and fixing (potential additional lift).
- **Roadmap follow-ups:** A/B variations on copy/CTA, on the threshold (show at ≤10 credits instead of ≤5), and on the channel (push + pinned message).

---

## Repository structure

```
credit-reminder-ab-test/
├── README.md                  # Ukrainian version
├── README.en.md               # this file (EN)
├── requirements.txt
├── data/
│   ├── ab_test_task_historical_data.csv   # pre-launch data
│   └── ab_test_task_data.csv              # in-experiment data
├── notebooks/
│   └── ab_test_analysis.ipynb             # full analysis code
└── reports/
    └── figures/
        ├── 01_time_to_payment.png
        ├── 02_sample_size_curve.png
        ├── 03_main_results.png
        └── 04_cumulative_over_time.png
```

### Data dictionary

Both tables hold per-user data and user actions in the product.

| Column | Description |
|---|---|
| `id_user` | unique user id |
| `date_reg` | registration timestamp |
| `date_spent_15_credits` | timestamp when the user spent 15 credits (paid + bonus) |
| `date_first_payment` | timestamp of the first payment |
| `date_reminder` | timestamp when the user first saw the reminder (current data only) |
| `match` | split group id: 0 - control, 1 - test (current data only) |

---

## How to reproduce

```bash
pip install -r requirements.txt
jupyter notebook notebooks/ab_test_analysis.ipynb
```

Or run the notebook headlessly:

```bash
jupyter nbconvert --to notebook --execute notebooks/ab_test_analysis.ipynb --output ab_test_analysis.ipynb
```

**Stack:** Python 3.12, pandas, numpy, scipy, statsmodels, matplotlib.
