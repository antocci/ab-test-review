# Changelog

## 1.3.1

Statistical corrections contributed in #6, with wording tightened afterwards.

- Fixed an arithmetic error in a worked example: at an 18% baseline and 4,100 per arm the detectable effect is about 2.4 pp, not 3.4 pp.
- An interval and a p-value are compared only when they share the quantity, null value, sidedness, and method.
- A proportion formula applied to a ratio-of-sums metric can err in either direction; power is reported as unverifiable when the variance inputs are missing.
- With incomplete delivery, the effect of assignment and the effect of receiving the treatment are kept apart; comparing by receipt is a diagnostic only.
- Example review: insufficient duration for the effect the decision depends on is a launch blocker, consistent with the skill's own rule.

## 1.3.0

- New mode: consolidated review. On explicit request, several independent runs (or reviews the user brings) are merged into one, with every finding and number re-checked against the document. Never the default.

## 1.2.1

- A concern the document itself gives grounds for is a finding (conditional if needed), not a question; questions are for things the material gives no sign of.

## 1.2.0

- Findings are written for a reader who has to act: plain-language consequence first, and a fix that gives the wording and the number, with options where the author must choose.

## 1.1.0

- Findings beyond the five detailed ones are no longer dropped: blockers are never capped, and remaining real problems are listed one line each under "Also noted".

## 1.0.1

- Number check now requires recomputing any quoted change from the two values quoted.

## 1.0.0

First stable version. The modes, the verdict scale, and the output format are now considered fixed.

- Four modes sized to what the user brings: idea, design help, design review, results review.
- Verdict derived from the highest-level finding, with separate scales for design reviews (ready / ready after fixes / not ready) and results reviews (trustworthy / trustworthy with limits / cannot be trusted).
- Two-part review: a standalone summary of about 150 words, then details per finding with evidence and a concrete fix. At most five findings.
- Core checks are domain-neutral. Cluster and switchback designs, quasi-experiments, delayed outcomes, and treatments delivered by people or AI agents live in one optional reference.
- Checks added during testing: metrics the treatment distorts, proxy metrics when the outcome is not detectable, non-inferiority with partial delivery, guardrails without power, many balance checks at once, control levels against history, consistency between text, diagrams, and sizing.
- Recomputation of sizing, SRM, and intervals, with a final pass comparing every quoted figure against its source.
- Removed: letter grades and the gradecard, author verdicts, mandatory attribution line, automatic saving of a scorecard file.

See README for known limits.

## 0.3.1 and earlier

Initial versions: a ten- and then eleven-dimension gradecard with letter grades, a verdict computed from the grade average, and extensive guidance for operational pilots.
