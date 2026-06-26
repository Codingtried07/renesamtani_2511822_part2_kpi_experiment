# Hypothesis Test Notes - Campaign Experiment

## 1. Business Context

Leadership wants to decide whether the new onboarding and activation campaign (Treatment) should be launched to all users. This analysis frames a formal statistical test to support that decision with evidence, not intuition.

---

## 2. Metric Being Tested

**Paid Conversion Rate** - the proportion of users in each group who converted to a paid subscription within 30 days.

**Why this metric?**
Paid conversion is the single most direct signal that the campaign achieves its stated objective: turning free or trial users into paying customers. All other funnel metrics (landing page visits, trial starts, onboarding completions) are leading indicators only meaningful insofar as they drive this outcome. Paid conversion also ties directly to revenue growth, making it the correct metric to anchor the business decision.

---

## 3. Hypotheses

| | Statement |
|---|---|
| **Null Hypothesis (H0)** | p_treatment ≤ p_control - the new campaign does not improve paid conversion rate |
| **Alternate Hypothesis (H1)** | p_treatment > p_control - the new campaign improves paid conversion rate |

---

## 4. Test Design

| Parameter | Choice | Rationale |
|---|---|---|
| Test type | Two-proportion Z-test | Binary outcome (converted/not), large independent samples |
| Directionality | **One-tailed** | Business question is directional: does treatment *increase* conversion? |
| Significance level (α) | **0.05** | Standard threshold; balances false positive risk with detection power |
| Robustness check | Chi-squared test of independence | Validates Z-test result without normality assumptions |

---

## 5. Observed Data

| Group | n | Conversions | Conversion Rate |
|---|---|---|---|
| Control | 690 | 22 | 3.19% |
| Treatment | 710 | 50 | 7.04% |

---

## 6. Test Calculations

```
Pooled proportion (p̂):   (22 + 50) / (690 + 710) = 0.0514
Standard error (SE):     sqrt(0.0514 × 0.9486 × (1/690 + 1/710)) = 0.01181
Z-statistic:             (0.0704 - 0.0319) / 0.01181 = 3.264
P-value (one-tailed):    1 - Φ(3.264) = 0.000549
P-value (two-tailed):    0.001099

Robustness check - Chi-squared:  χ² = 9.88,  p = 0.0017,  df = 1
```

---

## 7. Decision Rule

> **Reject H0 if p-value < 0.05**

**Result: p = 0.000549 << 0.05 → REJECT H0**

---

## 8. Interpretation

The test result is highly statistically significant. There is strong evidence that the Treatment campaign produces a meaningfully higher paid conversion rate than the existing onboarding experience. The probability of observing a difference this large (or larger) by random chance alone - assuming H0 is true - is approximately 0.055%, well below the 5% threshold.

The relative lift of **+120.9%** (from 3.19% to 7.04%) is economically material. If sustained at scale across 1,400 users, the campaign would produce approximately 28 additional paid conversions per cohort.

The Chi-squared robustness check (χ² = 9.88, p = 0.0017) independently confirms the result without relying on the normal approximation.

---

## 9. Important Caveat: Guardrail Metrics

Statistical significance on the North Star metric alone is not sufficient for a launch recommendation. The following guardrail metrics were evaluated alongside the primary test:

| Guardrail | Control | Treatment | Assessment |
|---|---|---|---|
| Refund Rate | 0.00% | 0.42% | Low; not yet significant (p ≈ 0.09) - monitor |
| **Support Ticket Rate** | **22.0%** | **37.3%** | **Statistically significant increase (Mann-Whitney p < 0.00001) - risk flag** |
| Engagement Score | 57.0 | 62.9 | Positive (+10.4%) |
| Days to Convert | 8.9 days | 6.4 days | Positive (faster conversion) |
| Avg Rev / Converted User | $1,630 | $770 | Lower per-user revenue - warrants investigation |

The support ticket rate increase is the primary risk. Treatment users generate ~70% more support contacts per user than control. This indicates the new experience may cause confusion or friction for a meaningful subset of users, which could erode the conversion gains through churn if not addressed before a full launch.

Revenue per converted user is also notably lower in Treatment. While total revenue is comparable between groups (Control: $35,862 from 22 users; Treatment: $38,521 from 50 users), the Treatment group's converted users generate less average revenue individually, likely due to the two high-value outliers in the Control group skewing that figure. This should be monitored over a longer window.

---

## 10. Conclusion

The hypothesis test supports rejecting the null hypothesis. The Treatment campaign significantly improves paid conversion rate. However, the support ticket surge is a material guardrail concern that must be resolved before a full launch is recommended. A phased rollout or targeted launch (e.g. Desktop users, who tend to generate fewer support contacts) is the evidence-based recommendation pending further investigation.
