# Session log template

Copy this template for each AI education work session. The log is short on
purpose: it records routing, evidence, and outcome so the next session
starts from facts instead of memory. Keep filled logs wherever the
project keeps its working notes. Public examples use synthetic entries
only.

## Template

```text
Date: <YYYY-MM-DD>
Task: <one short phrase>
Goal: <what done looks like, in one sentence>

skill_considered: <skills checked, comma separated>
skill_used: <skill actually followed, or "none">
skill_outcome: <what the skill produced or prevented>
improvement_made: <change proposed to a skill or routing table, or "none">
why_not: <if a considered skill was not used, the reason>

Inputs: <sources, files, or datasets used, with versions or dates>
Evidence: <what was checked directly, not assumed>
Assumptions: <what was taken on trust, stated plainly>
Output: <what was produced, with a link or path>
Verification: <how the output was checked, and the result>
Open questions: <decisions a human still owns, or "none">
Next step: <one step, or "none">
```

## Field notes

- **skill_considered / skill_used / why_not:** routing is reviewed
  through these three fields together. See `skills/ROUTING.md`.
- **Evidence vs assumptions:** if a claim rests on an assumption, it
  belongs in Assumptions, not Evidence. Moving a line between those two
  fields is often the most useful edit in the log.
- **Verification:** name the check that was actually run. "Looks right"
  is not verification.
- **Open questions:** one question per line, each answerable by a
  named human. Vague worries go in Assumptions instead.

## Synthetic example

```text
Date: 2026-01-15
Task: draft beginner activity on prompt design
Goal: a 45-minute activity with an exit quiz, ready for review

skill_considered: lesson-design, explain-at-level
skill_used: lesson-design
skill_outcome: activity drafted with level and timing checks
improvement_made: proposed a timing row for the lesson template
why_not: explain-at-level skipped, audience level already specified

Inputs: course outline v3, synthetic example prompts
Evidence: activity timed by walking through each step
Assumptions: learners have browser access, no paid accounts
Output: activities/prompt-design-intro.md (synthetic example path)
Verification: review checklist run, one prerequisite finding fixed
Open questions: none
Next step: maintainer review
```

All names, dates, and figures in this example are invented.
