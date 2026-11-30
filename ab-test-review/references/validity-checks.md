# Validity Checks

Use this to find what could make the test give a confident wrong answer. Check the design's claims and, when results exist, the actual logs, queries, and numbers. Severity definitions are in SKILL.md; anything here that invalidates the comparison is critical.

## Checklist

**Assignment**
- Random at the stated unit, by a verifiable mechanism (hash, platform record) rather than a hand-split list.
- Observed arm ratio matches the designed split (SRM); a mismatch is explained before any result is read.
- No unit lands in both arms: same user across devices, accounts, or sessions.
- Arms were comparable before the test (A/A or pre-period balance), especially when the sample is small.

**Population and exposure**
- The analysed population is defined the same way in both arms — everyone assigned (intent-to-treat), or everyone triggered by a condition that does not depend on the arm.
- Triggering is used where only part of the traffic can see the change; otherwise the effect is diluted and the test is underpowered for no reason.
- Filters, exclusions, joins, and data loss are symmetric; drop rates are compared across arms.
- Bots, internal traffic, and extreme outliers are handled by a rule set before results.

**Interference**
- Units in different arms cannot affect each other through a shared resource: marketplace supply, inventory, ad budget, social graph, rankings trained on both arms, a shared support queue.
- No overlap with a concurrent test that changes the same surface or metric.

**Time**
- Duration covers full weekly cycles and is not picked to end on a good day.
- Novelty and primacy effects are considered: does the effect hold when early days or pre-existing users are separated out?
- The outcome has had time to mature for every unit counted; late entrants are truncated consistently.
- Nothing external hit the arms asymmetrically (release, outage, campaign, holiday).

**Analysis**
- Fixed-horizon or sequential — stated in advance and followed. Stopping early on a good p-value under a fixed-horizon plan is critical.
- Variance is computed at the randomization unit. Page-view or order-level tests on user-level randomization, and ratio metrics, need the delta method, bootstrap, or user-level aggregation.
- Many metrics or segments looked at: a hierarchy, a correction, or an explicit "exploratory" label. A significant segment in a flat test is a hypothesis, not a result.
- A segment result that reverses the overall result is checked for mix differences (Simpson's paradox).
- "No effect" is claimed only when the interval excludes effects that would matter for the decision.
- A surprising result is checked for bugs before it is believed.

**Treatment**
- What was delivered is what was designed, and it did not change mid-test; if it did, the change is logged and its impact assessed.

## Design versus results

When both a design and results are available, differences between them are findings in either direction:

- The readout leads with a metric other than the declared primary.
- The test stopped earlier or ran longer than planned, with no pre-committed rule covering it.
- The analysed population, exclusions, or segments differ from the plan.
- The unit of analysis differs from the unit of randomization.
- A check the design promised (SRM, guardrail monitoring) has no evidence of having been run.
- A guardrail crossed its threshold with no recorded response.
- The analysis applied something sensible the design never mentioned (capping, a maturity window, an exclusion). Fine if disclosed; ask for it to be written into the plan next time.

With no design at all, the reviewer cannot tell planned analysis from choices made after seeing the data. Say this once, as a finding sized to how much the decision depends on it, and list the assumptions inferred. A scrappy first test is not faulted for lacking a polished doc; a test carrying a large decision with its metric and stopping rule only in someone's memory is.

## Cheap fixes worth suggesting

- One paragraph: the decision, the hypothesis, and what happens on win / loss / flat.
- A metric table: primary, guardrails with thresholds, measurement window.
- Power math at the randomization unit; a spreadsheet is enough.
- An SRM check and a one-day dry run of exposure logging before ramp.
- A stopping rule: fixed horizon or sequential, plus kill criteria with an owner.
- Three to five segments declared up front; everything else labelled exploratory.
- The readout date put in the calendar at design time, set by outcome maturity.
- The plan saved somewhere findable before launch. A one-page plan written before results beats a perfect doc written after.

## Order of fixes

1. Anything that makes the comparison invalid.
2. The link to the decision: hypothesis, primary metric, actions per outcome, whether a test is needed.
3. Power, duration, and outcome maturity.
4. Logging verification and a fixed analysis plan.
5. Guardrails, stopping rules, ownership.
6. Polish.
