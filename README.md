# AI Teaching Toolkit

Choose a teaching task. Give your AI the relevant instructions and materials. Review the draft before it reaches a student.

**No coding or installation required.** Start with [the visual guide](web/dist/index.html) after downloading this repository, or follow [your first task](GETTING-STARTED.md). The guide also works offline: open `web/dist/index.html` in a browser.

## Why this exists

Teaching is full of work that is necessary and invisible. Rewriting the same announcement
every week. Checking whether an exam actually covers what you taught. Writing feedback
specific enough to be useful, forty times over. None of it is teaching, and all of it eats
the hours you would rather spend on the course.

These are instructions you hand your AI for those specific jobs. A human reads every draft
before it reaches a student. That part is not optional.

## Choose your starting point

| You want to... | Start here |
|---|---|
| Try one task in ChatGPT, Claude, Gemini, Copilot, or another chat | [First task, no install](GETTING-STARTED.md) |
| Browse tasks, copy prompts, and download skills visually | [Visual guide](web/dist/index.html) |
| Install or update skills in a desktop, terminal, or editor agent | [Installation](INSTALL.md) |
| Use connected tools or a browser agent | [Agent operating guide](guides/agents.md) |
| Evaluate the toolkit for a department or teaching team | [Team rollout](docs/TEAMS.md) |
| Maintain the code, packages, or website | [Contributor guide](CONTRIBUTING.md) and [documentation index](docs/INDEX.md) |

## Plan or refresh a course

Start with [prof-brain](skills/prof-brain/SKILL.md) to organize sources without moving originals, then [class-content-analysis](skills/class-content-analysis/SKILL.md) to identify gaps. Draft the syllabus and schedule before creating pages, question banks, or exam revisions. Review each artifact before publishing. For one urgent task, go straight to that skill.

![Course workflow: organize sources, diagnose gaps, build materials, check exams, review readiness with evidence, and make the final human decision.](docs/images/course-building-workflow.svg)

- New to the toolkit? Use [start-here](skills/start-here/SKILL.md) first; it is optional.
- [Course page generator](skills/canvas-page-generator/SKILL.md) and [quiz-builder](skills/quiz-builder/SKILL.md) work independently. You do not need to create a page before building questions.
- Use [exam-rebalance](skills/exam-rebalance/SKILL.md) before an exam. Use [exam-predictor](skills/exam-predictor/SKILL.md) only once graded coursework exists; numerical forecasts also require validated historical outcomes.
- **Human review is the final step:** read, revise, and approve every artifact before it reaches students.

## Pick the work you need done

| Task | Skill | Review before using |
|---|---|---|
| Find a first task | [Start here](skills/start-here/SKILL.md) | The selected task and smallest useful input |
| Draft a class update | [Announcement writer](skills/announcement-writer/SKILL.md) | Dates, links, tone, and policy |
| Format a course page | [Course page generator](skills/canvas-page-generator/SKILL.md) | Meaning, accessibility, and LMS preview |
| Draft rubric-based feedback | [Grading assistant](skills/grading-assistant/SKILL.md) | Every proposed score and its evidence |
| Review participation evidence | [Participation scoring](skills/participation-scoring/SKILL.md) | Coverage, identity matching, and published rubric |
| Check claims and calculations | [AI output checker](skills/ai-output-checker/SKILL.md) | Sources and recomputations, never authorship guesses |
| Draft a question bank | [Quiz builder](skills/quiz-builder/SKILL.md) | Correct answers and target import format |
| Inspect an exam | [Exam rebalance](skills/exam-rebalance/SKILL.md) | Coverage, ambiguity, and point totals |
| Plan pre-exam support | [Exam readiness](skills/exam-predictor/SKILL.md) | Missing evidence and any forecast validation |
| Audit course materials | [Class content analysis](skills/class-content-analysis/SKILL.md) | Sources behind gaps and overlap |
| Organize course knowledge | [Prof brain](skills/prof-brain/SKILL.md) | Extraction, term conflicts, and restricted material |
| Draft a syllabus | [Syllabus creator](skills/syllabus-creator/SKILL.md) | Policies, assessment weights, and dates |
| Plan the term | [Schedule generator](skills/schedule-generator/SKILL.md) | Calendar conflicts, pacing, and prerequisites |
| Operate Canvas | [Canvas LMS](skills/canvas-lms/SKILL.md) | Exact destination, reviewed content, and saved result |

## Four ways to use the same skills

1. **Chat:** copy a prompt and supply the minimum materials yourself.
2. **Installed skills:** your agent can discover the same instructions without repeated pasting.
3. **Connected tools:** an authorized connector or API can retrieve material and prepare drafts.
4. **Browser or desktop agent:** use the visible interface where supported, within your existing access.

These are options, not levels everyone needs to climb. Installing instructions does not connect accounts, grant permissions, create a scheduler, or make an agent more accurate. Tool availability varies by product, account, and institution.

## The human review rule

AI drafts. You decide. Nothing reaches a student without a human reading it first. Keep identifiable student records in approved private systems; do not upload them to this public repository or the visual guide. Read [the principles](PRINCIPLES.md) before using real records.

The website is a static guide. It copies instructions and downloads files; it does not call a model, process submissions, or install software on your computer.

## Customize and maintain

Skills are the source of truth. Each skill folder holds a `SKILL.md` with the whole skill (method, prompt, examples, checks, and guardrail) and a short `README.md` that describes it and points back. The website catalog, portable downloads, and [cookbook](cookbook/AI-Teaching-Cookbook.docx) are generated from them. Subject packs and scenario companies are optional examples; use your own field and objectives. See [contributing](CONTRIBUTING.md), [FAQ](FAQ.md), and [glossary](GLOSSARY.md).


---

## More from me

I'm Taylor O'Neal. I teach digital analytics at Miami University and write about doing it
honestly, which is most of why this repo exists.

- [thinkermetrics.com](https://thinkermetrics.com) for the analytics playbooks these came from
- [@thinkermetrics](https://www.youtube.com/@thinkermetrics) on YouTube for analytics walkthroughs
- [tayloroneal.com](https://www.tayloroneal.com) for everything else I work on
- [@businesstaylor](https://x.com/businesstaylor) on X and [@grizzpm](https://www.youtube.com/@grizzpm) on YouTube

If this saved you time, a star helps other people find it. Issues and PRs are welcome.

## License

MIT licensed. See [LICENSE](LICENSE).
