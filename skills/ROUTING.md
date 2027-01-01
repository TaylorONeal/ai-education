# Skill routing

Routing is how an agent picks the right playbook for a task instead of
improvising. This document is the routing table for AI education work in
this repository, plus the log fields every session records so routing
decisions can be reviewed and improved.

All examples in this document are synthetic.

## How routing works

1. **Name the task type** in one short phrase before starting.
2. **Consider candidate skills.** Read the candidate skill's `SKILL.md`, which is the whole skill; its folder `README.md` is only a short description. Check the table below before reaching
   for a general-purpose approach. Considering a skill and rejecting it
   with a reason is a valid routing outcome.
3. **Pick the most specific fit.** A narrow playbook for the exact task
   beats a broad one. If two skills fit, start with the one that
   constrains the riskiest step.
4. **Record the decision** in the session log (see
   `templates/session-log.md`), including when no skill was used and
   why.
5. **Improve the table.** If routing was wrong, slow, or missing a row,
   propose the fix in the same session. A routing table nobody updates
   is decoration.

## Routing table

| Task type | Skill or playbook | Use when | Skip when |
|---|---|---|---|
| Lesson or activity design | lesson-design playbook | designing a session, exercise, or assignment | the task is reviewing existing material |
| Explaining a concept | explain-at-level playbook | writing an explanation for a named audience and level | no audience is named; ask or assume and state it |
| Assessment and rubrics | assessment-design playbook | quizzes, rubrics, grading guidance | the task is grading real learner work |
| Reviewing teaching material | review checklist in docs/REVIEW-CHECKLIST.md | checking accuracy, level, and accessibility | the material is a draft the author has not finished |
| Worked examples and demos | synthetic-example playbook | creating sample prompts, outputs, or datasets | a real example is proposed; replace it with a synthetic one |
| Session wrap-up | session log in templates/session-log.md | closing any work session | never skip; an empty log is still a log |

## Log fields

Every session log entry records:

```text
skill_considered: <skills checked, comma separated>
skill_used: <skill actually followed, or "none">
skill_outcome: <what the skill produced or prevented>
improvement_made: <change proposed to the skill or this table, or "none">
why_not: <if a considered skill was not used, the reason>
```

The `why_not` field matters most. A pattern of "considered but skipped"
is the clearest signal that a skill is hard to find, hard to trust, or
written for the wrong task.

## Synthetic example

```text
skill_considered: lesson-design, explain-at-level
skill_used: lesson-design
skill_outcome: activity drafted with checks for level and timing
improvement_made: added a timing row to the lesson template
why_not: explain-at-level skipped: audience level was already specified
```

## Rules

- Route before acting, not after. Retroactive routing is bookkeeping,
  not guidance.
- One primary skill per task. Supporting skills are named in
  `skill_considered`, not silently blended.
- If no row fits, say so in the log and propose a new row. Do not force
  a near-miss skill onto a task it does not cover.
- Keep this table short enough to scan. Merge rows that always lead to
  the same playbook.
