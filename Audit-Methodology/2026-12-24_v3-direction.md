# Direction for version 3 of the guide: a proposal for agreement

Date: 2026-12-24. Based on the guide at `450c446` (v2.3.1). Author: Claude, in a Claude Code session, at the request of the guide's author. Companion: `2026-12-24_comparison-of-all-audits.md` (K ids, findings, measurements).

Status: a proposal, not the text of v3. It was assembled from four independent design proposals (subtract-first, parallel-first, project-agnostic-first, agent-freedom-first) that three judges attacked with probes in scratch repositories. The draft then had one round of checking by four independent checkers; their 48 findings are folded in or listed in section 14. All reports are in `2026-12-24_working-papers/`. **No structural element below has run on a project.** Where the source project already does something, it says so.

References such as `02:11` mean chapter file 02, line 11; `template` is `templates/agent-prompt.template.md`; `setup` is `templates/setup-and-review.template.md`.

## 1. Short answer

1. v3 is chapter 0 made the method. The one-page workflow becomes the standard tier. A high tier adds a few named items. Everything else in chapters 1 to 7 has to pass three questions: which verified failure does it prevent, what shows that it works, and does a mechanical check already cover it.
2. Four changes carry most of the gain, and each removes more than it adds:
   - A step owns its files. Steps do not edit the same shared lines.
   - The task, its acceptance checks and the gate are out of the coding agent's reach, and build, test and acceptance results are produced outside the agent's session.
   - The agent is free in how it works and stops for a short, fixed list of reasons.
   - The method text is neutral. The source project's practice moves to `examples/`.
3. By a design count, a step then needs 2 files and the change-request body where v2.3.1 needs 11 to 12 documents. Nobody has measured the effect on operator time.
4. The first decision is yours: must v3 let two or more steps be in flight? If not, the reconciliation's 17 edits with "one step at a time" stated openly are the smaller change.

## 2. What the evidence supports, and what it does not

Supported. "Reconciled" means confirmed by the reconciliation; "verified" means confirmed this round by two independent verifiers; "inventory" means one agent's count with every item cited.

- As written, the method allows one step in flight. Two branches from the same `main` conflict in three shared files and the second fails its version gate (reconciled K34; reproduced this round).
- A code step asks for 11 to 12 documents at every tier. Of 68 per-step items, a script reads 6, and none of those checks a deliverable (inventory).
- The agent writes the verdict and grades on its own work, and writes the list the scope gate reads (reconciled K13, K02).
- The closed file list also binds intent steps, where the agent writes the code and cannot know every file in advance (verified, Carbon RS-2).
- Of 33 constraints on the agent, 14 have no incident or evidence behind them in the guide (inventory).
- Every size budget is prose, and the source project overran the state-file and decision-log budgets within 37 days (reconciled K52, K53).
- 36 lines in the templates adopters copy assume the source project: a version file, platform keywords, device evidence (inventory).

Not supported:

- That adopting v2 reduced code output. On the source project, days per step rose from 1.4 to 4.1, but steps became about six times larger and code lines per calendar day roughly doubled. Paperwork per step grew twelvefold. Operator time was not recorded, so "it slows the operator down" is plausible and unmeasured.
- That any change proposed here makes development faster. There is no baseline for operator time; trial 1 in section 11 would create the first.

## 3. The kernel

Eight statements. The first is the guide's own rule (README:22-26, 00:26).

1. Nothing an AI produced is built on until a check that was defined beforehand has confirmed it.
2. The coding agent cannot edit its task, the acceptance checks in it, the gate or the CI configuration, and the build, test and acceptance results that count are produced outside its session. Two exceptions are stated openly: tests in the branch, which reviewers see in the diff, and evidence from a running system, which the agent collects.
3. State is what the repository holds, what the tracker holds and what the running system reports. Memory and chat are hints.
4. A step owns its files. Shared files change at planning or at closure. A step edits a shared file only when it changes the fact that file records.
5. The agent is free in how it does the work. It stops when a precondition is false, when a check still fails after one repair, when it needs a path or a target its task does not name, when an instruction or a check seems wrong, and before anything that cannot be undone.
6. Risk is set by reversibility. A step that a revert and a redeploy undo is standard. A step that includes an action they do not undo is high. The standard tier is the whole method; the high tier adds named items.
7. Each fact has one home. Chapters explain, templates carry what agents and tools read, examples hold the source project's practice.
8. Nothing is added to the method without its check, or without removing something. Size limits are checks.

## 4. A step under v3

Standard tier:

1. **Task.** One file with five blocks: goal and what done means; tier, limits and named targets; what it needs, as checkable preconditions; acceptance checks as commands; paths it may change. The operator approves it and says which branch carries it. It is on `main` before the branch is cut (decision 2).
2. **Start.** The agent branches, opens the change request as a draft, and runs the preconditions. A false one is a stop, reported in the change request.
3. **Work.** The agent reads what it needs, writes the code and runs the acceptance checks. If a check fails on its own edit it repairs once and runs the same check again. A second failure is a stop. So is a path the task does not list, or a check that seems wrong: the operator changes the task on `main`.
4. **Record and evidence.** One record file in the branch: what changed, what the agent decided beyond the task, what it did not check, what a later step must know, and the changelog line. No verdict and no grades. Check output goes into the change-request body and names the commit. Where the change runs on hardware or a live service, evidence from the running system goes there too, at any tier, as chapter 0 already requires (00:12).
5. **Checks that count.** Continuous integration or the operator runs the scope gate, the build, the tests and the acceptance checks on the head. The gate takes the path list from the task as it stands on `main` and runs from the copy on `main`. The shipped gate needs two small changes for this, neither written yet: directory entries, and reading the list out of the task.
6. **Review.** At least one independent reviewer (00:11). The agent assesses the findings and lists every high finding it declines first; the operator decides those.
7. **Merge.** The human merges a head on which step 5 passed. After the merge: close the issue, nothing else.

The high tier adds: one independent read of the task before dispatch, with one re-read at most; a rollback that was run once before any production target changes (04:117); the operator's go before each action that cannot be undone. Production release stays a separate human decision with its own evidence (04:115).

Closure (6.4) stays and is where shared files change: the version, the changelog assembled from the records, the tag, the re-verified facts of the state file, and any change to the method.

Constant text is written once per project. The agent's conventions, forbidden actions, the rules of 4.9 and the credentials rule (04:103) go into the agent instruction file that `templates/README.md:19` already requires. The review instruction and the reviewer checklist go into one file for reviewers.

## 5. What goes, what shrinks

| In v2.3.1 | In v3 | Basis | What still catches the failure |
| --- | --- | --- | --- |
| Three-file bundle per step (04:9-13) | One task file | inventory; K03, K18 | The same checks, in one place |
| Per-step setup-and-review file | Constant parts once per project; its step-specific reviewer checks (setup:39-41) become acceptance checks of the task | inventory | Step 5 runs them |
| Handoff written inside the previous step's PR (03:64) | Dropped. A step names what it needs; the record says what later steps must know | K21, K22, K32 | The precondition on the dependency |
| Session log, agent-written consolidated audit, round summary | One record file; no verdict, grades or batch numbers | K13, K18, K55; Carbon RS-3 | Reviewers, the operator, step 5 |
| State-file edits in every PR: last verified, next action, what shipped, what is next | The state file keeps slow facts: constraints, architecture reference, targets, stale documents. A step that changes one of them edits the file in its own PR. Status is read from git, the records and the tracker | K34, K52, K53; Carbon GT-4.2b | Nothing until trial 3 has run |
| "Unimplemented recommendations" table, "no third option" | A tracked issue, or declined with a reason in the PR | K53 (reconciled change 10) | The tracker |
| Version bump and changelog edit in every step | Set at closure from the records. Evidence names the commit | K34, K05 | Decision 3 |
| `cat VERSION` equality gate | A precondition on what the step needs (a record, a symbol) | K21, K34 | Fails when the dependency is missing |
| Build per target kept in a state-file table | Read from the target | K32; a judge's probe: adjacent rows conflict | The target's own report |
| Exact file list for every step, written by the agent into `.git` | Path list in the task, directory entries allowed, read from `main` | K02; Carbon RS-2 | The patched gate (step 5); it fails closed on unlisted paths, so an unlisted file still stops the step |
| Reading limits for the agent (00:8, 03:24-27) | Retired: the agent reads what it needs | inventory | Not applicable |
| "Execute literally" for both prompt styles (template:14) | Kernel statement 5 | K19; inventory | Step 5; the stop list |
| Exact usage counts after the agent's own edits (template:84-88) | Checks of behaviour, or of an old pattern being gone | K19 | Build, tests, acceptance checks |
| Five reviewers fixed across tiers (02:62, 06:19) | Set per tier in advance; the floor is chapter 0's one independent review | K14, raised by all six audits | The project's record of defects that escaped review |
| Agent-typed process numbers and KPI targets from the source project (06:70-75) | Per-phase numbers the operator computes from git and the platform, against the project's own baseline | K55, K56 | Not applicable |
| Source-project specifics and incident narrative in templates and chapters | `examples/`; templates hold placeholders only | inventory (36 template lines) | Not applicable |
| Fragments plus assembly as general advice (01:35) | Conditional: only where the toolchain needs one file | Carbon RS-4 | Not applicable |
| Precedence line in the agent prompt (template:7) | Dropped | K07 | Kernel statement 5: a wrong instruction is a stop |
| Batch production of prompts (01:48) | A task is written when what it needs is on `main` | K21 | The precondition |
| Open-ended audit of prompts (audit template:7) | One re-read at most; then run it | K24 | Execution finds the next defect (05:64) |
| Restart after a pause (3.5) | Kept; it reads each target's own report and the last closure where it now reads `Last verified` | follows from the state-file row | Not applicable |

Kept in substance, with their source-project narrative moved to `examples/` and the reconciled edits of section 13 applied: truth-seeking (2.6); the assumption audit before a plan (2.7); "every embedded fact is a liability" (4.5); the agent runs every test a shell allows (4.7); permissions and release (4.9); the decision log, appended by the session that decides, with the row limit of reconciled change 10; one role per session (02:25); the stop comment, in one copy; the rules not to remove safety constraints and to stop on context exhaustion (template:15, :18); never hand-editing generated files, where a project has them; long-running evidence (06:50); calendars from cadence (6.6); the freeze rule; lint for a rule only after its class has recurred.

## 6. The coding agent: one description

| Free | Gated |
| --- | --- |
| Read any file in the repository | Change a path the task does not list: stop; the operator changes the task on `main` |
| Choose files inside the listed paths and create new ones there | Edit the task, its checks, the gate or the CI configuration: never |
| Write the code from the intent | Merge: never |
| Repair its own slip once and re-run the same check | Act on a target the task does not name: stop |
| Run builds, tests and deploys to the targets the task names | Anything that cannot be undone, and any production release: the operator's go (04:115, 04:117) |
| Fix a failing test it wrote | Weaken an existing or supplied test: never. Reviewers see the diff; v3 has no mechanical check for it |
| Assess review findings and fix the warranted ones | Decline a high finding: the operator decides |

This changes one of the three constraints README:14 calls mandatory: "checkpoints stop the agent" becomes "a false precondition stops the agent; a failed check of its own work is repaired once, then stops". The source project has had this rule since 2026-11-22, with two uses found in its logs; its effect was not measured.

## 7. Parallel work

A step can start from any `main` that holds what it names under "needs". Two steps whose path lists do not overlap edit no common line, so their merges do not conflict textually (scratch probes by three designers; not tried on a project). The planner sequences steps whose lists overlap. Nothing in v3 compares the lists mechanically.

What stays serial, by necessity: a step and the steps it needs; steps with overlapping paths; the human merge; a target that only one build can occupy; actions that cannot be undone; planning.

## 8. Use outside the source project

- Reversibility replaces the tier examples (02:56-60).
- "Evidence from the running system, naming the commit" replaces device evidence, wherever a project has a running system. The adaptation table in the README shrinks to a pointer.
- Templates contain placeholders and no fixed project text: no `cat VERSION`, no platform keywords, no device rows.
- Version per step, fragments, five reviewers on three platforms, KPI targets and the shipped lint patterns become one worked example.
- Reviewer count, review platform and CI are the project's choice. The method states the property each must have.

## 9. From the playbook

Six ideas, each placed above and each replacing existing text: reversibility as a stop criterion (kernel 5 and 6); only checks that can fail mechanically count as gates (kernel 2 and 8); the author never grades itself, for every role (step 4); bounded claims (the "did not check" line of the record); the implementer cannot edit the checks (kernel 2); one home per fact, and at most one re-read of a task (kernel 7, high tier). The playbook is not adopted as a document.

## 10. Decisions for the author

| # | Question | Recommendation [opinion] |
| --- | --- | --- |
| 1 | Must v3 support two or more steps in flight? | Yes, since the guide names a small team. If no, take the reconciled patch path; sections 4 and 7 then wait, and the other three changes of section 1 can still be made. |
| 2 | How does a task reach `main` before the branch: through a planning change, or as the first commit of the step branch? | A planning change, which can carry several independent tasks; the source project already merges prompt PRs. Its cost: an urgent fix waits for two merges. The first-commit route is faster and lets the branch hold its own gate input. |
| 3 | Is a version per step part of the method? | No. Set it at closure; evidence names the commit. A project whose builds must report a version can derive it from git. |
| 4 | May the agent repair its own failed check once? | Yes. It is the form the source project uses. |
| 5 | Finished code in a high-tier task: default, option, or gone? | Option, with the compile check, until trial 2 has run. No data favours either style. |
| 6 | Must a branch contain current `main` before merge? | Leave it to the project; no method rule. Two steps that are each green can still break `main` together. |
| 7 | Two tiers or three? | Two. Reversibility has two outcomes. A project that wants a middle tier defines what it adds. |
| 8 | Does the starter linter ship with active rules? | No active project-specific rule; the source project's rules become the example. |

## 11. Trials before v3 claims anything

1. **Two steps in flight.** One phase with two steps open at once. Count textual conflicts, stops by kind and human actions per step, from git and the platform. Record operator time as it happens.
2. **Intent against prescribed code.** 04:95 asks for a trial of the intent style on one low-risk step, and none was reported. Run it, and for the high tier run one step each way; count escapes and review rounds.
3. **Cold start.** A fresh session gets the slim state file, the records and the tracker and answers fixed questions: what is next, what blocks, what must not be touched. Compare with the repository and the tracker.

Until a trial has run, v3 labels the corresponding element "proposed", as the README's legend already separates observed from recommended.

## 12. What v3 should refuse

- The playbook as a boot document, and its extra review waves, blind rounds and holdout checks.
- A glossary, rule register or artifact table as new files (my own earlier recommendations 5, 8 and 9). With two files per step, most of the terms they untangle are gone.
- Templates for a producer contract and a session log: placeholders for files v3 removes.
- Per-workstream state files, a rebase rule, target locks, a separate hotfix lane. An urgent fix runs as a standard step.
- Reviewer numbers beyond chapter 0's floor of one, diff-size budgets and new KPI rows. None was observed.
- A protected-path gate in place of the path list. In the judges' probes it failed open on files nobody listed (a replaced build target, a test-configuration file). It can be trialled; it is not the default.

## 13. Relation to the reconciled 17 changes

- Apply as written, inside v3: 1 (tests that fail when a check breaks), 3 (linter fails closed), 10 (size checks, tracker in place of the ledger), 11 (corrected evidence), 15 (trust rules where the agent reads them).
- Apply in adapted form: 2 (executable expectations, as the precondition block, without the version check), 12 (reviewers set per tier, with chapter 0's floor of one), 13 (checks that correct code passes and no weakened tests; its sentence that keeps the stop is replaced by decision 4), 8 (only for reads of tasks), 14 (its line on resuming after a stop, K35, and its rule that a task is written after what it needs has merged; its "one step at a time" wording applies only if decision 1 is no).
- Superseded by structure: 4 (the list comes from `main`), 5, 6, 7 (the lifecycle is rewritten), 9 (the contract shrinks to the kernel and the task template), 16 (numbers per phase, by the operator), 17 in part.

## 14. Open points this proposal does not settle

- When an action that cannot be undone runs, relative to steps 5 and 6, and who performs it. v2.3.1 does not settle it either (K05).
- How a branch is bound to its task, beyond "the operator says".
- Who collects evidence from a running system. Today the agent does (4.7), and only review checks it.
- Preconditions are run by the agent at the start; a wrongly reported pass is caught only if a later check fails.
- A wrong acceptance check that passes is left to the reviewer.
- The two gate changes of step 5 are not written.

## 15. Limits

- The designs and their probes are agent work in scratch repositories. I resolved the conflicts the judges and checkers listed; I did not re-run their probes.
- One round of checking was run on this document and no second one. Further rounds on prose return less than a trial would (05:64).
- A v3 text written from this must account for every rule of v2.3.1 as kept, moved or retired, with the reason. The guide's own warning applies (01:21): shortening drops the safety constraints first.
- How the source project and `Planning-Workflow` arrived where they are is the next question and is not answered here.
