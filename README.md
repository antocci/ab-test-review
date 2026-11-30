# ab-test-review

An Agent Skill that helps an analyst with a specific A/B test at any point before the decision is made: pressure-testing an idea, drafting a design doc, reviewing a design before launch, and checking results before the ship/no-ship call. Compatible with Claude Code and other Agent Skills consumers.

Based on *[Trustworthy Online Controlled Experiments](https://experimentguide.com)* by Kohavi, Tang, and Xu.

*Inspired by the [ml-system-design-review](https://github.com/ML-SystemDesign/MLSystemDesign/tree/main/skills) skill by Valerii Babushkin and Arseny Kravchenko.*

## What it does

The response is sized to what you bring:

| You have | You get |
|---|---|
| A concrete test idea | A short reply: is a test needed at all, the main risks, a sketch of a design |
| A draft design doc | Help filling the gaps, using the rubric as the list of what a design should settle |
| A design doc before launch | A review with a verdict: ready / ready after fixes / not ready |
| Results before the decision | A review with a verdict on which conclusions the data can support, checked against the design if there is one |

A review has two parts. The summary gives the verdict, the reason, the single most valuable fix, and up to five findings in one line each — enough to act on. The details repeat each finding with its evidence, calculation, and concrete fix. The verdict follows from the findings: any finding that blocks launch means "not ready". Numbers in the material (arm counts, power, intervals) are recomputed rather than taken on trust.

## Structure

```
ab-test-review/
├── SKILL.md                          # Modes, review principles, finding levels and verdict
└── references/
    ├── rubric.md                     # Seven dimensions: problem / gaps / solid
    ├── validity-checks.md            # Validity checklist, design vs results, cheap fixes
    ├── verification-computations.md  # Recomputing SRM, power, intervals; reconciliation
    ├── constrained-designs.md        # Cluster, switchback, quasi, delayed outcomes, human/AI-delivered treatments
    └── output-template.md            # Report format for the two review modes
```

## Installation

Clone the repo:

```bash
git clone https://github.com/antocci/ab-test-review.git
```

**Claude Code (or any harness that reads `~/.claude/skills/`):** copy the `ab-test-review/` folder into your skills directory (e.g., `~/.claude/skills/`).

**Claude.ai / Claude Desktop:** package the folder as a `.skill` bundle first — zip the `ab-test-review/` folder (the folder itself must be inside the archive) and rename the extension to `.skill` — then upload it in a chat and click **Save skill**, or add it via Settings → Skills.

**Other Agent Skills consumers:** point your agent at the `ab-test-review/` folder — `SKILL.md` + `references/` follow the standard Agent Skills layout.

## Usage

- "Review this A/B test design before we launch"
- "Sanity-check this readout — can we trust the uplift?"
- "We want to test a new onboarding flow — is it worth a test, and how should we set it up?"
- "Help me finish this design doc, the power section is empty"

## License

MIT — see [LICENSE](LICENSE).
