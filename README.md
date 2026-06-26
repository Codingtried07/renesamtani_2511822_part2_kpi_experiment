# Part 2 - KPI Tree & Experiment Analysis

## Business Context

A subscription-based digital product company ran an A/B test to evaluate a new onboarding and activation campaign. Users were split into two groups:

- **Control (n = 690):** Existing onboarding experience
- **Treatment (n = 710):** New campaign experience

Leadership needs a data-supported decision on whether to launch the Treatment to all users.

---

## Business Problem Statement

**Decision to be made:** Whether to launch the new onboarding campaign to all users, launch to a segment only, or continue testing.

**Who it impacts:** Every new user entering the product funnel, the support team (ticket volume), and the finance function (revenue per cohort).

**Metric to improve:** Paid Conversion Rate - the proportion of users who convert to a paid subscription within 30 days.

**Risks to monitor:** Support ticket volume, refund rate, and revenue quality per converted user.

**Evidence required:** A statistically significant improvement in paid conversion rate, with no materially degraded guardrail metrics.

---

## Dataset Description

**File:** `data/campaign_experiment_data.xlsx`
**Sheet:** `experiment_data`
**Raw rows:** 1,408 | **Post-cleaning:** 1,400 users

| Column | Type | Description |
|---|---|---|
| user_id | String | Unique user identifier |
| signup_date | Date | Date user joined the experiment |
| experiment_group | String | Control or Treatment |
| region | String | North, South, East, West |
| device_type | String | Desktop, Mobile, Tablet |
| traffic_source | String | Email, Organic, Paid Search, Referral, Social |
| plan_type | String | Free, Basic, Premium |
| visited_landing_page | Binary | 1 = visited; 0 = did not |
| started_trial | Binary | 1 = started trial |
| completed_onboarding | Binary | 1 = completed onboarding |
| converted_to_paid | Binary | 1 = became a paying user |
| revenue_30d | Float | Revenue generated in 30 days ($) |
| support_tickets_30d | Integer | Number of support tickets raised |
| refund_requested | Binary | 1 = refund requested |
| days_to_convert | Float | Days from signup to conversion (NaN if not converted) |
| engagement_score | Float | Platform engagement score (0–100) |

---

## North Star Metric

**Paid Conversion Rate** was selected as the North Star metric.

It is the most direct measure of campaign success (users making a real payment decision), it ties immediately to revenue, and it cannot be gamed by simplifying steps or inflating intermediate actions. All other funnel metrics - landing page visits, trial starts, onboarding completions - are supporting indicators that matter only insofar as they drive paid conversion.

Risk of blind optimisation: focusing on conversion rate without monitoring revenue quality could lead to converting low-value, high-churn users. Guardrail metrics address this.

---

## KPI Tree Summary

```
NORTH STAR: Paid Conversion Rate
├── ACTIVATION: Landing Page Visit Rate
│   ├── Email Open Rate & CTR
│   ├── Traffic Source Mix
│   └── Device Type Reach
├── ENGAGEMENT: Onboarding Completion Rate
│   ├── Onboarding Step Completion
│   ├── Time-on-Platform (Day 1–7)
│   └── Feature Adoption Rate
├── REVENUE QUALITY: Avg Revenue / Converted User
│   ├── Plan Upgrade Rate
│   ├── Revenue by Plan Type
│   └── High-Value User Share
└── TRIAL MOMENTUM: Trial Start Rate
    ├── Trial Start by Segment
    ├── Days to Convert
    └── Trial-to-Paid Drop-off Rate

GUARDRAIL METRICS
├── Refund Rate               (< 2% threshold)
├── Support Ticket Rate       (monitor per 100 users)
├── Engagement Score          (> 55 baseline)
├── Days to Convert           (< 10 days target)
└── Revenue Quality           (exclude outlier distortion)
```

See `outputs/kpi_tree.png` for the visual diagram.

---

## Data Cleaning & Preparation

Documented in `analysis/experiment_analysis.xlsx` (Data Quality Report and Cleaning Log sheets).

| Check | Finding | Action |
|---|---|---|
| Duplicate user IDs | 8 exact duplicate rows | Removed; kept first occurrence |
| Missing: device_type | 18 nulls (1.3%) | Mode imputation per experiment group |
| Missing: traffic_source | 24 nulls (1.7%) | Mode imputation per experiment group |
| Missing: engagement_score | 14 nulls (1.0%) | Median imputation per group |
| Missing: days_to_convert | 1,336 NaN | Retained - valid for non-converted users by design |
| Binary column integrity | All values 0 or 1 | No action required |
| Revenue outliers | 2 converted users with revenue > $5,028 (3 SD) | Flagged with `revenue_outlier_flag`; not removed |
| Group balance | Control 690, Treatment 710 | Sufficiently balanced (~1.4% difference) |
| Segment distribution | Broadly proportional across groups | No rebalancing required |

---

## Experiment Analysis Approach

All metrics were computed from the cleaned 1,400-row dataset. Rates were calculated as group proportions (e.g. conversions / group n). Average revenue figures used the full group as denominator for "per user" metrics and converted users only for "per converted user" metrics. Segment analyses were run for region, device type, and traffic source, comparing Control vs Treatment on all key metrics within each sub-group.

---

## Hypothesis Test Summary

- **Test:** Two-proportion Z-test (one-tailed), α = 0.05
- **H0:** p_treatment ≤ p_control
- **H1:** p_treatment > p_control
- **Result:** Z = 3.264, p = 0.000549 → **Reject H0**
- **Robustness check:** Chi-squared χ² = 9.88, p = 0.0017 ✓
- **Relative lift:** +120.9% (3.19% → 7.04%)

The result is statistically significant at the 0.1% threshold. See `analysis/hypothesis_test_notes.md` for full detail.

---

## Guardrail Metrics

| Guardrail | Control | Treatment | Risk |
|---|---|---|---|
| Refund Rate | 0.00% | 0.42% | Low - not yet significant |
| **Support Ticket Rate** | **22.0%** | **37.3%** | **HIGH - significant (p < 0.00001)** |
| Engagement Score | 57.0 | 62.9 | Positive |
| Days to Convert | 8.9 | 6.4 | Positive |
| Rev / Conv. User | $1,630 | $770 | Moderate - investigate |

The support ticket rate is the primary guardrail concern and the key reason a phased launch is recommended rather than immediate full rollout.

---

## Final Recommendation

**Launch Treatment to Desktop users immediately. Delay Mobile rollout until the support ticket issue is investigated and addressed.**

The campaign significantly improves paid conversion across all funnel stages. Engagement improves and users convert faster. However, the ~70% increase in support tickets in Treatment - driven primarily by Mobile users - is operationally unsustainable at scale without root-cause investigation.

Full recommendation and next steps: `outputs/recommendation_memo.md`

---

## Assumptions and Limitations

- Revenue is measured at 30 days only; long-term retention and upgrade behaviour is unknown
- Two Control users with $6K–$8K revenue inflate average revenue per converted user for that group; medians are a more robust comparison
- Sub-segment sample sizes (especially Tablet, n ≈ 56 per group) are small; segment conclusions are directional
- Experiment duration is not specified; if shorter than 4 weeks, seasonal effects may be present
- Multiple metrics were evaluated but only one (paid conversion rate) was pre-specified as the primary test; secondary metric p-values are exploratory

---

## Screenshots

| File | Contents |
|---|---|
| `screenshots/kpi_tree_preview.png` | KPI tree diagram preview |
| `screenshots/summary_metrics.png` | Bar chart comparison of all key metrics |
| `screenshots/hypothesis_test_output.png` | Full hypothesis test inputs, outputs, and guardrail summary |

---

## Repository Structure

```
part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx     # Raw input data
├── analysis/
│   ├── experiment_analysis.xlsx          # Cleaned data + quality report + cleaning log
│   └── hypothesis_test_notes.md          # Hypothesis framing, test results, interpretation
├── outputs/
│   ├── kpi_tree.png                      # KPI tree diagram
│   ├── experiment_summary.xlsx           # Overall + segment metric comparisons
│   └── recommendation_memo.md            # Full recommendation memo for leadership
├── screenshots/
│   ├── kpi_tree_preview.png              # KPI tree preview
│   ├── summary_metrics.png               # Metric comparison bar charts
│   └── hypothesis_test_output.png        # Hypothesis test evidence panel
└── README.md                             # This file
```
