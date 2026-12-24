# Direction for version 3 of the guide: a proposal for agreement

Date: 2026-12-24. Based on the guide at `450c446` (v2.3.1). Author: Claude, in a Claude Code session, at the request of the guide's author. Companion: `2026-12-24_comparison-of-all-audits.md` (K ids, findings, measurements).

Status: a proposal, not the text of v3. It was assembled from four independent design proposals (subtract-first, parallel-first, project-agnostic-first, agent-freedom-first) that three judges attacked with probes in scratch repositories. Their reports are in `2026-12-24_working-papers/`. **No structural element below has run on a project.** Where the source project already does something, it says so.

References such as `02:11` mean chapter file 02, line 11; `template` is `templates/agent-prompt.template.md`.

## 1. Short answer

1. v3 is chapter 0 made complete. The one-page workflow becomes the method and the lowest risk tier. Higher tiers add a few named items. Everything else in chapters 1 to 7 has to justify itself against three questions: which verified failure does it prevent, what shows that it works, and does a mechanical check already cover it.
2. Four changes carry most of the gain, and each removes more than it adds:
   - A step owns its files. No step edits a line that another step also edits.
   - The checks and their inputs are out of the coding agent's reach, and the result that counts is produced outside the agent's session.
   - The agent is free in how it works. It stops for a short list of reasons defined by a property, not by a list of cases.
   - The method text is neutral. The source project's practice moves to `examples/`.
3. By a design count, a step then needs 2 files and the PR body where v2.3.1 needs 11 to 12 documents. Nobody has measured the effect on operator time.
4. The first decision is yours: must v3 let two or more steps be in flight? If not, the reconciliation's 17 edits with "one step at a time" stated openly are the smaller change, and most of sections 4 and 7 can wait.

## 2. What the evidence supports, and what it does not

Supported (confirmed by the reconciliation or by this round's two-lens check):

- As written, the method allows one step in flight. Two branches from the same `main` conflict in three shared files and the second fails its version gate (K34; reproduced).
- A code step asks for 11 to 12 documents at every tier. Of 68 per-step items, a script reads 6, and none of those checks a deliverable.
- The agent writes the verdict and grades on its own work, and writes the list the scope gate reads (K13, K02).
- The closed file list also binds intent steps, where the agent writes the code and cannot know every file in advance (Carbon RS-2).
- Of 33 constraints on the agent, 14 have no incident or evidence behind them in the guide.
- Every size budget is prose, and the source project overran all of them within 37 days (K52, K53).
- 36 lines in the templates adopters copy assume the source project (version file, GitHub keywords, device evidence).

Not supported:

- That adopting v2 reduced code output. On the source project, days per step rose from 1.4 to 4.1, but steps became about six times larger and code lines per calendar day roughly doubled. Paperwork per step grew twelvefold. Operator time was not recorded, so the claim "it slows the operator down" is plausible and unmeasured.
- That any structural change proposed here makes development faster. That is what the trials in section 11 are for.

## 3. The kernel

Eight statements. The first is the guide's own rule (README:22-26, 00:26); the rest say how v3 keeps it with less.

1. Nothing an AI produced is built on until a check that was defined beforehand has confirmed it.
2. The party being checked cannot edit the check or its inputs, and does not produce the result that counts.
3. State is what is in the repository and what the running system reports. Memory and chat are hints.
4. A step owns its files. Shared files change at planning or at release, not in every step.
5. The agent is free in how it does the work. It stops when a precondition of its task is false, before an action that reverting its branch would not undo, and when a check still fails after one repair.
6. Risk is set by reversibility. A step that a revert undoes is low. The lowest tier is the whole method; higher tiers add named items.
7. Each fact has one home. Chapters explain, templates carry what agents and tools read, examples hold the source project's practice.
8. Nothing is added to the method without its check, or without removing something. Size limits are checks.

## 4. A step under v3

Low tier:

1. **Task.** One file with five blocks: goal and what done means; tier, limits and any irreversible action it permits; what it needs (dependencies as checkable preconditions); acceptance checks as commands; paths it may change. The operator approves it. It is on `main` before the branch is cut (decision 2).
2. **Start.** The agent branches, opens the change request as a draft, and runs the preconditions. A false one is a stop.
3. **Work.** The agent reads what it needs, writes the code and runs the acceptance checks. If a check fails on its own edit it repairs once and runs the same check again. A second failure is a stop.
4. **Record.** One file in the branch: what changed, what the agent decided beyond the task, what it did not check, what a later step must know, and the changelog line. No verdict and no grades. Check output and evidence go into the change-request body and name the commit they came from.
5. **Checks that count.** Continuous integration or the operator runs the scope gate, the build, the tests and the acceptance checks on the head. The gate takes the path list from the task as it stands on `main` and runs from the copy on `main`.
6. **Review.** At least one independent reviewer. The agent assesses the findings and lists every high finding it declines first; the operator decides those.
7. **Merge.** The human merges. After the merge: tag and close, nothing else.

Medium adds evidence from the running system and the reviewer count the project set for that tier. High adds one independent read of the task before dispatch (one re-read at most), a rollback that was run once before any production target changes, and the operator's go before each irreversible action.

Constant text (branch and PR conventions, review instruction, reviewer checklist, forbidden actions, the rules of 4.9) lives once in the project's agent instruction file, which `templates/README.md:19` already requires.

## 5. What goes, what shrinks

| In v2.3.1 | In v3 | Basis | What still catches the failure |
| --- | --- | --- | --- |
| Three-file bundle per step (04:9-13) | One task file | ceremony inventory; K03, K18 | The same checks, now in one place |
| Per-step setup-and-review file | Once, in the agent instruction file | Its text is a per-project constant | Unchanged content |
| Handoff written inside the previous step's PR (03:64) | Dropped. A step names what it needs; the record says what later steps must know | K21, K22, K32 | The precondition on the dependency |
| Session log, agent-written consolidated audit, round summary | One record file; no verdict, grades or batch numbers | K13, K18, K55; Carbon RS-3 | Reviewers, the operator, checks on the head |
| State-file edits in every PR: last verified, next action, what shipped, what is next | The state file keeps slow facts: constraints, architecture reference, targets, stale documents. Status is read from git, records and the tracker | K34, K52, K53; Carbon GT-4.2b | Trial 3 tests whether a fresh session still finds its place |
| "Unimplemented recommendations" table, "no third option" | A tracked issue, or declined with a reason in the PR | K53 (reconciled change 10) | The tracker |
| Version bump and changelog edit in every step | Set at release from the records. Evidence names the commit | K34, K05 | Decision 3 |
| `cat VERSION` equality gate | A precondition on what the step needs (a record, a symbol) | K21, K34 | Fails when the dependency is missing |
| Build per target kept in a state-file table | Read from the target | K32; judges' probe: adjacent rows conflict | The target's own report |
| Exact file list for every step, written by the agent into `.git` | Path list in the task, directory entries allowed, read from `main` | K02; Carbon RS-2 | The same gate, fails closed on unlisted paths |
| "Execute literally" preamble for both prompt styles (template:14) | Kernel statement 5 | K19; agent-constraints inventory | Checks on the head; stops by property |
| Exact usage counts after the agent's own edits (template:84-88) | Checks of behaviour, or of an old pattern being gone | K19 (reconciled change 13) | Build, tests, acceptance checks |
| Five reviewers fixed across tiers (02:62, 06:19) | Count set per tier in advance; low is one independent review | K14, raised by all six audits | The project's own escape record |
| Agent-typed process numbers and KPI targets taken from the source project (06:70-75) | Per-phase numbers the operator computes from git and the platform, against the project's own baseline | K55, K56 | Not applicable |
| Incident narrative and source-project specifics in templates and chapters | `examples/`; templates hold placeholders only | applicability inventory (36 template lines) | Not applicable |
| Fragments plus assembly as general advice (01:35) | Conditional advice: only where the toolchain needs one file | Carbon RS-4 | Not applicable |
| Precedence line in the agent prompt (template:7) | Dropped | K07 | "If an instruction seems wrong, stop and flag it" stays |
| Batch production of prompts (01:48) | A task is written when what it needs is on `main` | K21 | The precondition |
| Open-ended audit of prompts (audit template:7) | At most one re-read; then run it | K24 (reconciled change 8) | Execution finds the next defect (05:64) |

Kept as they are, because they are neutral and no audit refuted them: truth-seeking (2.6), the assumption audit before a plan (2.7), "every embedded fact is a liability" (4.5), permissions and release (4.9), restart after a pause (3.5), the decision log with a row limit, the freeze rule, and lint for a rule only after its class has recurred.

## 6. The coding agent: one description

| Free | Gated |
| --- | --- |
| Read any file in the repository | Change a path outside the task's list: stop, the operator widens the task on `main` |
| Choose files inside the listed paths, create new ones there | Edit the task, its checks, the gate or CI configuration: never |
| Write the code from the intent | Merge: never |
| Repair its own slip once and re-run the same check | Any action a branch revert does not undo (deploy to a shared or production target, data migration, anything that spends or publishes), unless the task names it |
| Fix a failing test it wrote | Weaken an existing or supplied test: never (reviewers see the diff; no mechanical check in v3, see section 12) |
| Assess review findings and fix the warranted ones | Decline a high finding: the operator decides |

The rule that an instruction which seems wrong is flagged and not silently fixed (template:17) stays.

This changes one of the three constraints README:14 calls mandatory: "checkpoints stop the agent" becomes "a false precondition stops the agent; a failed check of its own work is repaired once, then stops". The source project has run this form since 2026-11-22; its effect was not measured.

## 7. Parallel work

A step can start from any `main` that holds what it names under "needs". Two steps with no dependency between them share no edited line, so their merges do not conflict textually (scratch probes by three designers; not tried on a project).

What stays serial, by necessity: a step and the steps it needs; the human merge; a target that only one build can occupy; irreversible actions; planning, which edits the plan and the decision log.

Not solved by v3: two steps that are each green and break `main` together (a judge reproduced this). That is the ordinary merge problem of any team. The method should not add a rule for it; a project can use its platform's "branch up to date" setting where steps touch related code (decision 6).

## 8. Use outside the source project

- Tiers by reversibility replace the tier examples (02:56-60).
- "Evidence from the running system, naming the build" replaces device evidence, and the adaptation table in the README shrinks to a pointer.
- Templates contain placeholders and no fixed project text: no `cat VERSION`, no platform keywords, no device rows.
- Version per step, fragments, five reviewers on three platforms, KPI targets and the shipped lint patterns become one worked example.
- Reviewer count, review platform and CI are the project's choice. The method states the property each must have.

## 9. From the playbook

Six ideas, each already placed above: reversibility as the stop criterion (kernel 5), only mechanically failing gates count (kernel 2 and 8), the author never grades itself, for every role (section 4, step 4), bounded claims (the "not checked" line in the record), the implementer cannot edit the checks (step 5), one home per fact with a stopping rule for review rounds (kernel 7, High tier). The playbook is not adopted as a document.

## 10. Decisions for the author

| # | Question | Recommendation [opinion] |
| --- | --- | --- |
| 1 | Must v3 support two or more steps in flight? | Yes, since the guide names a small team. If no, take the reconciled patch path and stop here. |
| 2 | How does a task file reach `main` before the branch: through a planning change, or as the first commit of the step branch? | A planning change, which can carry several independent tasks. The source project already merges prompt PRs. The second option is lighter but lets the agent's branch hold its own gate input. |
| 3 | Is a version per step part of the method? | No. Set it at release; evidence names the commit. A project whose builds must report a version can derive it from git. |
| 4 | May the agent repair its own failed check once? | Yes. It is the only form with any observation behind it. |
| 5 | Finished code in a High-tier task: default, option, or gone? | Option, with the compile check, until the trial 04:95 asks for has run. No data favours either style. |
| 6 | Must a branch contain current `main` before merge? | Leave to the project; no method rule. |
| 7 | Checks of a task before dispatch at Medium and High: how many readers? | One independent reader at High, the project decides at Medium; one re-read at most in both. |
| 8 | Does the starter linter ship with active rules? | No active project-specific rule; the source project's rules become the example. |

## 11. Trials before v3 claims anything

1. **Two steps in flight.** One phase with two independent steps open at once. Count textual conflicts, stops by kind, and human actions per step, from git and the platform. Record operator time as it happens.
2. **Intent against prescribed code at High tier.** The trial 04:95 already asks for: one High step each way, escapes and review rounds counted.
3. **Cold start.** A fresh session gets the slim state file, the records and the tracker, and answers fixed questions (what is deployed, what is next, what blocks). Compare with the repository.

Until a trial has run, v3 labels the corresponding element "proposed", as the README's legend already distinguishes observed from recommended.

## 12. What v3 should refuse

- The playbook as a boot document, and its extra review waves, blind rounds and holdout checks.
- A glossary, rule register or artifact table as new files (my own earlier recommendations 8 and 9). With two files per step, most of the terms they untangle are gone.
- Templates for a producer contract, a session log and a full agent instruction file: placeholders for files v3 removes or shortens.
- Per-workstream state files, a rebase rule, target locks, a separate hotfix lane. The low tier is the hotfix lane.
- Per-tier reviewer numbers, diff-size budgets and new KPI rows. None was observed.
- A protected-path gate in place of the path list. In the judges' probes it failed open on files nobody listed (a replaced build target, a test-configuration file). It can be trialled; it is not the default.
- A mechanical guard against weakened tests. None of the proposals had one that held; it stays a reviewer's job, as today.

## 13. Relation to the reconciled 17 changes

- Apply as written, inside v3: 1 (tests that fail when a check breaks), 2 (executable expectations, now the precondition block), 3 (linter fails closed), 10 (size checks, tracker instead of the ledger), 11 (corrected evidence), 12 (reviewers per tier), 13 (checks correct code passes; no weakened tests), 15 (trust rules where the agent reads them).
- Superseded by structure: 4 (the list now comes from `main`), 5, 6, 7 (the lifecycle is rewritten), 9 (the contract shrinks to the kernel and the task template), 16 (numbers per phase, by the operator), 17 in part.
- Excluded if decision 1 is yes: 14 ("one step at a time").
- 8 survives only for audits of tasks; the agent-written audit it amends is gone.

## 14. Limits

- The designs and their probes are agent work in scratch repositories. I checked the judges' findings against the proposals and resolved the conflicts they listed; I did not re-run their probes.
- A v3 text written from this must be checked for dropped rules: each rule of v2.3.1 marked kept, moved or retired, with the reason. The guide's own warning applies (01:21): shortening drops the safety constraints first.
- How the source project and `Planning-Workflow` arrived where they are is the next question and is not answered here.
