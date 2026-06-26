Executive Summary

The new onboarding and activation campaign (Treatment) more than doubled paid conversion rate from 3.19% to 7.04%, a +120.9% lift that is statistically significant at p = 0.00055. Across 1,400 users, every stage of the funnel improved: more users visited the landing page, more started a trial, more completed onboarding, and more converted to paid. Engagement scores rose and users converted about two days faster on average.

That said, one guardrail metric is badly off. Treatment users filed support tickets at a 37.3% rate versus 22.0% in Control, a 70% increase that is highly statistically significant. That is not a rounding error; it is a signal that something about the new experience is confusing or breaking for a meaningful chunk of users, most likely on Mobile.

Recommendation: Launch to Desktop users now. Hold the Mobile rollout until the support ticket issue is diagnosed and fixed.


1.Business Problem Statement

The company ran a controlled experiment to test whether a new onboarding and activation campaign converts more users to paid subscriptions than the existing experience. Every new user who enters the funnel going forward is affected by this decision, so getting it wrong in either direction has real cost - missed revenue if we are too cautious, or an overwhelmed support team and churned users if we move too fast.

The primary question is straightforward: does the new campaign improve paid conversion rate by enough to justify replacing the existing experience? The secondary questions matter too - does it do so without increasing refund requests, without generating an unsustainable support burden, and without degrading the quality of revenue coming in? Both need satisfactory answers before a full launch.


2.North Star Metric: Paid Conversion Rate

Paid conversion rate is the share of users in each group who became paying customers within 30 days. It was chosen as the single North Star metric for a few concrete reasons.

First, it directly measures what the campaign was designed to do. A campaign built to improve "onboarding and activation" presumably exists to get users to pay - not just to visit a landing page or click through a trial flow. Measuring anything short of actual payment means we could declare victory while the company makes no more money.

Second, it is hard to manipulate unintentionally. Landing page visit rate goes up if you send more emails. Trial start rate goes up if you remove friction from the sign-up form. Onboarding completion rate goes up if you shorten the onboarding. Paid conversion requires a user to hand over money, which filters out a lot of noise from the earlier funnel steps.

Third, paid conversion ties directly to subscription MRR. More conversions at a stable average order value means more recurring revenue. That connection is short and clean, which is what a North Star metric should have.

The other funnel metrics - visit rate, trial start rate, onboarding completion rate - are all tracked as supporting indicators. They help explain why conversion moved, but they are not the decision variable.

One thing to watch: optimising for conversion rate without monitoring revenue quality can bring in users who convert cheaply but churn quickly or generate lower revenue. This experiment shows that risk is not hypothetical - Treatment's average revenue per converted user ($770) is substantially lower than Control's ($1,630), which is worth investigating before declaring full success.


3.KPI Tree

The North Star breaks down into four drivers, each of which can be traced to more granular sub-metrics. This structure helps the team know where to look when conversion moves or stops moving.

Guardrail metrics: Refund Rate | Support Ticket Rate | Engagement Score | Days to Convert | Revenue Quality

The guardrails sit outside the conversion funnel because they measure whether the campaign is winning cleanly. A campaign that doubles conversion by confusing users into clicking "pay" and then triggers a wave of refunds and support tickets is not a good campaign. The guardrails catch that.


4.Experiment Result Summary

The funnel picture is consistently positive - each stage improved, which suggests the campaign is doing something real rather than gaming one specific step. When only one stage lifts and everything else stays flat, it usually means the intervention was cosmetic. Here, the gains compound from landing page through to payment.

The revenue per converted user gap is the uncomfortable number. Treatment converts roughly twice as many users, but each one brings in about half the revenue on average. Part of this is explained by two Control users with exceptionally large orders ($6K and $8K) pulling the Control average up, the medians tell a calmer story ($813 vs $452). Even so, the gap is wide enough to track over a longer window.


5.Hypothesis Test Interpretation

The primary statistical test was a one-tailed two-proportion Z-test. One-tailed because the business question is directional - we are not asking whether conversion rates are different, we are asking whether Treatment is better.

A Z-statistic of 3.264 means the observed difference is more than three standard deviations away from what we would expect if the campaign had no effect. The p-value of 0.000549 means there is roughly a 0.055% chance of seeing a gap this large by random variation alone. Both the Z-test and a separate Chi-squared test reach the same conclusion independently, which rules out any concern about the approximations underlying either test. This is not a borderline result. The conversion improvement is real.


6.Guardrail Analysis

The support ticket rate is what blocks a full launch. Going from 22% to 37% is not noise it is a statistically significant result with a p-value below 0.00001. In practical terms, for every 1,000 Treatment users, roughly 150 more support tickets would land in the queue than under the existing experience. At scale, that translates directly to support headcount, response time degradation, and user frustration if tickets go unanswered.

The most likely explanation is that the new onboarding flow works well on Desktop where there is screen space, hover states, and easier navigation but creates friction on Mobile, where the same experience may feel cramped or unclear. Mobile represents about 62% of the dataset, so even a moderate friction problem there would dominate the ticket numbers.

The refund rate is worth watching but not yet alarming. Three refunds is a small number and the test is underpowered for that metric at this sample size.


7. Segment-Level Insights

Region: Conversion improved across North, South, East, and West. North and East showed the strongest absolute gains under Treatment. No region showed a decline, which reduces the risk that the result is being driven by a single geographic outlier.

Device type: This is the most important segment finding. Desktop and Tablet users convert well under Treatment with no obvious friction signals. Mobile users show a smaller relative conversion lift and are disproportionately represented in the support ticket volume. Given that Mobile is the majority of the user base, this is where the support ticket problem almost certainly lives.

Traffic source: Paid Search and Organic users responded most strongly to the campaign. Email-acquired users showed a smaller lift. This could mean the campaign is better suited to users who arrived with genuine product curiosity rather than users responding to a direct push - but it is too early to draw strong conclusions from this alone.

Plan type: Free-plan users showed the strongest conversion lift under Treatment. This is a good sign - converting free users to paid is the highest-value conversion journey, and the campaign appears to be particularly effective there.


8. Final Recommendation

Launch Treatment for Desktop users immediately. Delay the Mobile rollout.

The conversion result is real, consistent, and large. Desktop users benefit from the campaign with no meaningful guardrail concerns. Launching to Desktop now captures that value without taking on the support ticket risk.

The Mobile rollout needs to wait. Sending the current Treatment experience to the full Mobile user base would generate a support ticket volume that is operationally difficult to absorb, and the users filing those tickets are having a worse experience than they would under the existing flow. Higher conversion does not help if a chunk of those users then churn because onboarding was confusing.

Before launching to Mobile:


Pull the support ticket data and identify which step in the Mobile onboarding flow generates the most contacts. The problem is almost certainly specific and fixable.
Make targeted changes - a simplified Mobile layout, contextual tooltips, or a progress indicator - and run a Mobile-only re-test.
Track refund rate and revenue per converted user over 60 days for the Desktop cohort to understand whether Treatment converters retain at comparable rates to Control.


Timeline: Desktop launch this week. Mobile re-test in approximately 8 weeks assuming the fix is scoped and shipped within 4 weeks of this memo.


9. Risks and Limitations


Experiment duration is unknown. If this ran for less than four weeks, the results could be influenced by day-of-week or seasonal patterns. Longer experiments are more reliable.
Revenue is measured at 30 days. Whether Treatment converters stay, upgrade, or churn at different rates than Control converters is an open question. The 30-day window is enough to confirm conversion happened, not enough to confirm it was durable.
Two large Control orders skew the revenue averages. USR-100103 ($3,888) and USR-100106 ($8,611) together significantly inflate Control's average revenue per converted user. Medians ($813 Control vs $452 Treatment) are a fairer comparison, but even those suggest a gap worth investigating.
Segment sample sizes are small in places. Tablet has roughly 56 users per group. Conclusions drawn from that sub-segment are directional at best.
Multiple metrics were tested. The primary test was pre-specified as paid conversion rate, so the core decision is sound. Secondary metric results - particularly guardrail p-values - should be read as signals to investigate, not as definitive conclusions in their own right.



10. Next Steps

The immediate priority is shipping the Desktop launch - that decision is supported by the data and there is no reason to delay it. In parallel, the UX and Product teams should pull the support ticket logs for Treatment Mobile users and identify which onboarding step is generating the most contacts; without that diagnosis, any fix is a guess. Once the problem step is identified, Engineering should build and deploy a targeted fix - a simplified layout, clearer progress indicators, or contextual help - with a target of four weeks from now. That fix then needs its own Mobile-only A/B test running for at least four weeks before any conclusions can be drawn, putting the earliest credible full-launch decision at around week 13. While all of that is in motion, Analytics should be tracking the Desktop cohort's 60-day retention and upgrade rates, because if Treatment converters churn faster or upgrade less than Control converters, the revenue per converted user gap becomes a bigger problem than it currently appears.

