# Output Template

For design reviews and results reviews. Idea mode and design help are conversational and do not use this template.

The reader should be able to act after the top block alone. Everything below it is support, so keep it short.

```markdown
## Review: <test name>

**Verdict:** <verdict> — <one clause: what it means here>
**Why:** <at most two sentences: the finding or findings that set the verdict, or what makes the test solid>
**Top fix:** <the single most valuable next action>
**Decision supported now:** <results review only: what the team can and cannot conclude today>

| Dimension | Mark | Why |
|---|---|---|
| Decision & hypothesis | | |
| Comparison design | | |
| Metrics | | |
| Power & duration | | |
| Data validity & analysis | | |
| Risk & operations | | |
| Readout & decision | | |

**Reviewed:** <what was looked at; what was missing or unreadable; which numbers were recomputed and matched; assumptions made>

### Findings

**<Top level: Blocks launch | Invalidates>**
1. **<claim in one line>** (<page / section / table>). <evidence and why it matters for the decision, 2–3 sentences>. Fix: <concrete action>.

**<Middle level: Fix before results | Limits>**
2. ...

**Minor**
- <one line each>

### What is already good
- <specific choice> — <the risk it removes>.

### Questions for the authors
- <something the reviewer could not determine from the material>
```

## Rules

**Size.** At most five findings across the top and middle levels together, most important first, each three to four sentences including the fix. One root cause is one finding. If more than five things qualify, keep the five that matter most for the decision and fold or drop the rest. At most three minor items, one line each. At most three good points and three questions. No preface before the heading and no closing summary. Say each thing once: the "Why" line names the top findings, the findings explain them, nothing else repeats them.

**Language.** Write everything in the language the user is working in — headings, column names, dimension names, level names, the marks in the table, and the verdict itself. Nothing from the template stays in English in a non-English review. Use the same translation for a term throughout.

**Levels and verdict.** Use the level names and the verdict for this mode from SKILL.md. Number the main findings and put every one under a level heading; if a level is empty, omit its heading. Marks in the table are **Solid / Gaps / Problem / n/a** per `rubric.md`, and a top-level finding puts its row at Problem. In a design review, drop the Readout & decision row.

**Evidence.** Every main finding points to where in the material it comes from. A finding that rests on a recomputation shows the inputs and the result in one sentence. Recomputations that merely confirm the document go in the "Reviewed" line ("sizing table reproduces"), not in a section of their own.

**Results reviews.** Gaps in the original design that no longer change anything (no stopping rule for a test that has finished) are not findings. Collect them in one last line: "For the next test: …".

**Good points and questions.** Only choices that reduce real risk — "randomizing by account closes the leak through repeat visits", not "thorough doc" — and never something a finding contradicts. Questions are for facts the reviewer could not determine; anything the reviewer can conclude is a finding, and a question must not restate one.
