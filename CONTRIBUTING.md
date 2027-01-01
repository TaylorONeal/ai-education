# Contributing

This toolkit gets better when teachers add their own subjects, fix what trips them up, and share the lessons they learned the hard way. You do not need to be a developer to help. The most valuable contribution is often a subject pack for a field that is not covered yet.

## The one rule, for contributors too

AI does the draft, a human makes the call, and nothing reaches a student without a person reading it first. Every skill ends with a guardrail enforcing this. If a change you propose would let an AI grade, sanction, or message a student without a human in the loop, it will not be merged.

## Easiest contribution: add your subject

The quiz-builder ships subject packs in [`skills/quiz-builder/domains/`](skills/quiz-builder/domains/). Adding yours takes about an hour and helps every teacher in your field.

1. Open an existing pack, for example [`business.md`](skills/quiz-builder/domains/business.md), to see the five sections it uses.
2. Copy it to a new file named for your subject, like `nursing.md` or `music-theory.md`.
3. Rewrite the five sections for your field: the core concepts, the kinds of scenarios that fit, the common student misconceptions, the terms an answer must name, and a few example questions.
4. Add a line for your pack in [`skills/quiz-builder/domains/README.md`](skills/quiz-builder/domains/README.md).
5. Keep it generic: no real student names, no institution branding, no course or quiz IDs. Use placeholders.
6. Open a pull request, or open a "new subject pack" issue and paste your draft if you would rather not use Git.

The company catalog in [`skills/quiz-builder/companies.md`](skills/quiz-builder/companies.md) works the same way if you want to add or refresh the example companies your scenarios use.

## Reporting a problem or suggesting a skill

Open an [issue](https://github.com/TaylorONeal/ai-education/issues). There are templates for a bug, a new skill idea, and a new subject pack. The more concrete you are about what you tried and what happened, the faster it gets fixed.

## Changing or adding a skill

If you are comfortable with the repo structure, the full conventions live in [`AGENTS.md`](AGENTS.md). The essentials:

1. Each skill is a folder under `skills/<name>/` with a `SKILL.md` (the complete skill: problem, what you need, the method, examples, the prompt, what to check, the guardrail) and a `README.md` (a short description of what it does and what is in the folder, not a second copy of the skill).
2. Keep skills platform-neutral. Put platform specifics in a [guide](guides/) and link to it.
3. Every teaching skill keeps its section structure: the problem, what you need, the prompt, what to check, the guardrail, the automated version, and automate even better.
4. If it is a copy-paste teaching skill, add it to the `ORDER` array in [`cookbook/build-cookbook.js`](cookbook/build-cookbook.js) so it appears in the cookbook. Operational skills (canvas-lms, prof-brain) stay out of the cookbook.
5. Regenerate the cookbook: `cd cookbook && npm install docx && node build-cookbook.js`. Never hand-edit the `.docx`; it is generated from the skills so the two cannot drift.

## Voice

This repo has a consistent voice. Match it.

- No em dashes, ever.
Use the voice rules in AGENTS.md: conversational, specific language and no inflated wording.
- Write the way you would explain something to a smart colleague over coffee: concrete, plain, lived-experience. Specific over polished.

## The four gates before a change is done

Run these before opening a pull request:

1. PII scan: no real name, course code, institution reference, or file path anywhere in a skill, guide, the cookbook, or an article.
2. Voice sweep: zero em dashes, none of the banned words except where a prompt deliberately lists them as words to cut.
3. Cookbook integrity: if you changed a prompt, you regenerated the cookbook so the `.docx` matches the skills word for word.
4. Structure: every skill still has its sections, including the guardrail, and its `README.md` is still a short description rather than a duplicate of the skill.

## Code of conduct

Be decent. This is a community of teachers trying to get time back and treat students fairly. Assume good faith, give specific feedback, and keep student privacy sacred. Harassment of any kind is not welcome and will get you removed.

## License

By contributing you agree your contribution is licensed under the repo's [MIT license](LICENSE).

## Rebuild and verify after changes

Use Python 3.9+ and Node.js. Prompts stay in the skills; do not edit generated files by hand.

```sh
python3 scripts/build-toolkit.py
node cookbook/build-cookbook.js
python3 scripts/check-toolkit.py
python3 -m unittest discover -s tests
```

Install cookbook dependencies with `npm ci --prefix cookbook` when they are missing. The build creates portable ZIP and `.skill` downloads and the website catalog. Checks cover structure, voice, local links, prompt parity, package contents, and cookbook text. Inspect scan results for sensitive information; automated scans cannot prove absence of PII.

Update [the index](docs/INDEX.md), and [review log](docs/REVIEW.md) for significant changes. See [web development](web/README.md) for local preview and static hosting.

Use double-quoted JSON-compatible strings for YAML descriptions in SKILL.md. This keeps colons valid and lets the dependency-free catalog builder read metadata consistently.

## Skill quality bar

A skill should be synthetic but specific. Do not remove detail to make it open-source safe. Replace real student, school, course, section, quiz, assignment, URL, and file-path details with realistic placeholders.

Use the file roles from `AGENTS.md`:

- `SKILL.md` is the whole skill: the installed-agent runbook, the prompt source, and the method, examples, and edge cases a teacher needs.
- `README.md` is a short description that points back to `SKILL.md`, never a second copy of it.
- `examples/` contains concrete synthetic artifacts when an example would help an agent imitate the workflow.
- `_shared/` contains reusable patterns.
- `_template/` is the starting point for new skills.

Definition of done:

1. The skill keeps its task-specific detail.
2. The agent knows what to check before asking the teacher for more material.
3. Copy-paste users can still get one small result.
4. The output artifact is clear enough to review.
5. Student-impacting items stop at a human decision point.
6. `./scripts/audit-content.sh` passes.

# CONTRIBUTING addendum

Add this section to the repository `CONTRIBUTING.md`. Do not replace
the existing file. This addendum is a proposal for the maintainer to
merge by hand, so existing contribution guidance stays intact.

## Working with agents on AI education contributions

Contributions prepared with agent help are welcome here when they meet
the same bar as any other contribution. The agent is a tool; the
contributor owns the result.

1. **Route first.** Check `skills/ROUTING.md` before starting and note
   which playbook applies. If none fits, say so in the pull request
   description.
2. **Log the session.** Include a session log based on
   `templates/session-log.md` in the pull request description or a
   linked note: skill considered, skill used, outcome, improvement
   made, and why not when a skill was skipped.
3. **Review for concrete harm.** Run `docs/REVIEW-CHECKLIST.md` before
   requesting review. Report real findings with locations. Do not pad
   the list to look thorough.
4. **Synthetic examples only.** Examples, fixtures, screenshots, and
   sample data must be invented and labeled synthetic. Never commit
   real learner, client, account, or dataset material, even anonymized,
   if the shape could identify a person or organization.
5. **Evidence over assertion.** Claims in docs and code comments trace
   to a source a reviewer can open. State uncertainty in plain words.
6. **Small, reviewable changes.** One concern per pull request. Batch
   mechanical edits; separate behavior changes from formatting.
7. **Verify, do not assert.** State how the change was checked and
   what the check showed. A clean exit code is not verification by
   itself.

## Education-specific notes

- Name the audience and level in every contribution: beginner,
  intermediate, or advanced, and for whom.
- Date AI capability claims. Model names, limits, and prices change;
  an undated claim becomes misinformation quietly.
- Learner work is private by default. Do not commit real submissions,
  grades, or classroom recordings, even with names removed.
- Prefer synthetic prompts and outputs in examples, labeled as such,
  so readers can tell illustration from evidence.

## Pull request checklist

- [ ] Routing checked and noted
- [ ] Session log included
- [ ] Review checklist run, findings listed or explicitly none
- [ ] Examples synthetic and labeled
- [ ] No private data anywhere in the diff or its history
- [ ] Docs updated where behavior or guidance changed
