# Example: design review

A made-up test, to show the shape of the output. The input was a one-page design doc for making the annual plan the pre-selected option on a pricing page.

The doc said, in short: sessions are split 50/50; the primary metric is the share of annual plans among paid subscriptions; baseline paid conversion is 4.0%; about 15,000 visitors per arm per week; run for two weeks; "the test must be able to detect a +5% relative lift in paid conversion for the rollout decision".

---

## Review: Annual plan pre-selected on the pricing page

### Summary

**Verdict:** not ready — as written, one visitor can see both versions, and two weeks of traffic cannot answer the question the rollout depends on.
**Why:** the split is by session while people return to a pricing page several times before paying. The planned sample also misses the paid-conversion sensitivity required for the rollout decision, and annual-plan share can rise while revenue falls.
**Top fix:** randomize by user (account, or a persistent visitor ID before sign-up) and keep the assignment for the whole test.

**Findings**
1. [Blocks launch] The same visitor can land in both arms because assignment is per session.
2. [Fix before results] The primary metric ignores visitors who did not pay, so it can improve while total revenue drops.
3. [Blocks launch] Two weeks do not provide the required sensitivity for paid conversion; the test would need about ten.
4. [Fix before results] There is no rule for what happens on a flat or negative result.

### Details

**1. The same visitor can land in both arms** (section "Split")
Assignment is per session, and a visitor who comes back the next day is assigned again. Someone who saw annual pre-selected on Monday and monthly on Tuesday belongs to neither arm, and their purchase is credited to whichever session it happened in. Re-analysis cannot separate these visitors afterwards without a filter that depends on behaviour.
Fix: hash a persistent visitor ID, carry the assignment over at sign-up, and analyse per visitor.

**2. The primary metric ignores visitors who did not pay** (section "Metrics")
"Share of annual plans among paid subscriptions" is computed only over payers. If a pre-selected annual price scares off some visitors who would have bought monthly, the share of annual goes up while the number of subscriptions goes down.
Fix: make revenue per visitor (or paid conversion plus revenue per visitor) the primary metric, and keep the annual share as a diagnostic.

**3. Two weeks fall short of the required sensitivity** (section "Duration")
Assuming independent visitors and the stated traffic, a 4.0% baseline and 30,000 visitors per arm give an approximate MDE of 0.45 percentage points, or 11% relative. The required +5% relative lift (0.2 percentage points) needs about 150,000 visitors per arm.
Numbers: two-sided alpha 0.05, power 80%, 15,000 per arm per week → about 10 weeks for +5%; 2.5 weeks for +10%.
Fix: plan about ten weeks at the stated traffic and verify the weekly count of unique visitors after changing the assignment unit. If that duration is infeasible, agree on a decision the available traffic can support before launch.

**4. No rule for a flat or negative result** (section "Decision")
The doc says "ship if annual share grows" and nothing else. With the current metric that condition is almost guaranteed, so the test cannot change the decision.
Fix: add a three-line decision table, for example: "revenue per visitor up, interval above zero → ship; interval includes zero → keep the current default; paid conversion down by more than 0.3 pp → roll back even if revenue is up".

**Also noted**
- Refund rate for annual plans is not tracked; a pre-selected plan may be bought by mistake.

**What is already good**
- A single isolated change: only the default selection differs, so the result can be attributed to it.

**Questions for the authors**
- How many visitors view the pricing page more than once before paying?

**Reviewed:** the one-page design doc in full. The sizing was recomputed from the baseline and traffic stated in the doc and does not support the required sensitivity.
