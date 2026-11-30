# Output Template

For design reviews and results reviews. Idea mode and design help are conversational and do not use this template.

Write in the language the user is working in. Leave out any section that has nothing to say. Save the report to a file only when asked.

```markdown
## Review: <test name>

**Verdict:** <approve | approve with concerns | needs improvement> — <ready to launch? | result trustworthy for the decision?>
**Why:** <one or two sentences: the finding or findings that set the verdict, or what makes it solid>
**Top fix:** <the single most valuable next action>

| Dimension | Grade | Why |
|---|---|---|
| Decision & hypothesis | | |
| Comparison design | | |
| Metrics | | |
| Power & duration | | |
| Data validity & analysis | | |
| Risk & operations | | |
| Readout & decision | | |

**Reviewed:** <what was looked at; what was missing or unavailable; assumptions inferred if there was no design>

### Findings

**Critical**
- <what, with a pointer to the evidence>. <why it matters for the decision>. Fix: <concrete action>.

**Major**
- ...

**Minor**
- ...

### What is already good
- <specific choice> — <the risk it removes>.

### Questions for the authors
- <question whose answer would change the design or the decision>
```

Notes:

- Grades use `A`–`F` or `n/a` per `rubric.md`; one short reason each. In a design review the Readout row is `n/a` — drop it.
- The verdict follows from the findings per SKILL.md. Do not let the grades and the verdict disagree: a critical finding shows up as a low grade in its row.
- In a design review, mark each critical or major finding as **blocks launch** or **can be fixed during the test**, so the team knows what gates the start date.
- A finding backed by a recomputation shows its inputs and method.
- Keep "What is already good" to choices that reduce real risk — "randomizing by account closes the leak through repeat visits", not "thorough doc". If nothing qualifies, omit the section.
- Questions are for things the reviewer could not determine from the material. Things the reviewer can conclude are findings.
- For a short doc or a quick check, the block above the Findings heading plus the top few findings is a complete review.
