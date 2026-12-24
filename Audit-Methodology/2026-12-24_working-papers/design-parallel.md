# v3 shape, parallel-first: independent steps, one brief and one record per step

Label: design:parallel. Date: 2026-12-24. Guide at `450c446` (v2.3.1). Read-only on the guide, the audits, the inputs and the adopter. Probes ran in `/tmp/claude-0/s/983388445139/scratchpad/wf/design-parallel/` (repos `baseline`, `v3`, `dl`, `dirpatch`, `dp`).

Short names: `template` = `templates/agent-prompt.template.md`; `setup` = `templates/setup-and-review.template.md`; `state-t` = `templates/CURRENT-STATE.template.md`; `handoff-t` = `templates/session-handoff.template.md`; `audit-t` = `templates/consolidated-audit.template.md`; `assume-t` = `templates/planning-assumption-audit.md`; `02:11` = chapter file `02-...md` line 11. K ids are clusters of the reconciliation. Carbon and Claude-2 claim ids are those of the verified lists. S ids are rows of `inventory-serialization.md`; C and J ids are rows of `inventory-agent-constraints.md`.

## 1. Thesis

The guide never claims parallel work (no such word in README or chapters; README:83 defers "concurrent changes" to "several teams"). It names "a small team" as audience (README:9) and gives that team a method in which only one step can be in flight. The cause is not the non-negotiable rule. It is the form of the record: every step PR hand-edits the same lines of shared files, gates on a value another merge changes, and writes the next step's input.

v3 in this proposal: each step has one brief written before the work and one record written in its PR. Status, version and "what is next" are derived from git and those files. Preconditions test what the step needs. What stays serial is named, and it is short: a real code dependency, the merge itself, an exclusive target, an irreversible action, and planning.

This is a structural change. The reconciled change 14 goes the other way ("a small team working one step at a time"). The two exclude each other. The author must pick one (open decision 1).

## 2. What I checked myself

| # | Probe | Result |
| --- | --- | --- |
| P1 | v2.3.1 form, two branches from one main, disjoint code, each edits the state-file top lines and the changelog (template:94-95) and bumps VERSION (implied by template:46-47, :60, :95, :135; 02:10). Step A merged, then `git merge main` on step B. | Exit 1. Conflicts in 3 files: `CURRENT-STATE.md` 2 hunks, `CHANGELOG.md` 1, `VERSION` 1. B's VERSION gate then sees 1.0.1 where its prompt expects 1.0.0. Agrees with the serialization inventory (which edited more state lines and got 5 hunks). |
| P2 | Adopter, first-parent commits `8062726..4f7384f`. | 25 merges. `CURRENT-STATE.md` changed in 25, `Docs/decisions/decision-log.md` in 25, `VERSION` in 9, `Docs/changelog.md` in 9. So on the one adopter every merge edited two shared files. |
| P3 | v3 form: four briefs on main, four branches from the same main, disjoint code, each adds its own record file. Merged in order S3, S1, S4, S2 (squash); each branch took main first. | 0 conflicted files in all four. No path was changed by more than one merge. Presence-form preconditions and done-when commands passed after every sibling merge. Status derived from "brief has a record": 4 of 4 done. |
| P4 | Scope gate (unmodified `scope-gate.py`) fed the list from the brief at the merge-base: `--allowed <(git show "$(git merge-base HEAD main):steps/S1.md" \| awk ...)`. On the branch the agent adds a path to its brief and edits that path. | FAIL, exit 1, both `src/b.py` and `steps/S1.md` reported. In v2.3.1 the same move passes (K02). |
| P5 | Same repo: an existing test, not in the brief's scope, replaced by `assert True`. | Gate FAIL, exit 1. |
| P6 | Operator widens the scope: edits the brief on main; the branch takes main. | Gate FAIL before (exit 1), PASS after (exit 0): the merge-base moves, so the gate reads the new list. This is also a resume path after a stop. |
| P7 | A brief with `Needs: S6` and precondition `test -f records/S6.md`. | Exit 1 until S6's record is on main. The serial case appears only where a dependency was declared. |
| P8 | Decision log, two branches each append one row with non-counter ids. | Plain merge: exit 1, 1 hunk (both rows shown). With `merge=union` in `.gitattributes`: local merge exit 0, 3 rows. Whether a hosting platform applies that attribute on its merge button was not tested. |
| P9 | Three-line patch to a copy of `scope-gate.py`: an allowed entry ending in `/` matches every path under it. | The guide's 31 tests pass on the patched copy. New file under the listed directory: exit 0. File outside it: exit 1. Existing test outside it: exit 1. Sibling directory with the same name prefix: exit 1. Unpatched gate with a directory entry: exit 1. |

Not checked: any of this on a real project, with real agents, a real PR platform or hardware. The probes show that the file shapes merge and that the gate behaves as stated. They do not show that a team gets faster.

## 3. Principles

1. Untrusted until checked. Every step has checks written before the work and kept outside the agent's write scope (README:22-26, 00:26).
2. A step PR adds its own files. It does not edit a line that another step PR edits.
3. Derive, do not restate. Version, "what shipped", "what is next" and freshness come from git, tags and the step files.
4. A step depends only on what its brief names. Preconditions test presence, absence or behaviour, never a version or a count another merge moves.
5. Serial only by necessity: a real dependency, the merge, an exclusive target, an irreversible action, planning. Each is written down where it applies.
6. Evidence names the commit it came from, and machine-runnable checks run again on the head that merges.
7. Prefer deletion. The brief and the record are the only per-step files, and each replaces several v2.3.1 files.

## 4. One step, end to end (one page)

Before any step (planning, serial, done by the planner with the operator):

- The assumption audit is answered with the plan (02:105-111). Unchanged.
- The plan lists steps. Each step has a stable id that is not a version, the steps it needs (or none), and the paths it may change. Decision-log rows are committed with the plan.
- Briefs for steps that need nothing can be written together. A brief that needs step X is written, or confirmed, after X's record is on main.

The brief, `steps/<id>.md`, committed to main before the branch is cut. It replaces the agent prompt, the setup-and-review file, the session handoff, the agent-written `scope-allowed.txt` and the per-bundle live-extract table. It holds only what is specific to the step:

1. Intent and what the step does not do.
2. Needs: step ids whose records must be on main, and any exclusive target.
3. Precondition: commands that exit non-zero when main is not what the brief assumes. Presence, absence or a test result. No `cat VERSION`, no usage counts in files other steps edit.
4. Scope: the paths the step may change, in one fenced block. Existing tests, briefs and check scripts are in it only when the step is about them.
5. Done when: commands with expected results, including `test -f records/<id>.md`.
6. Risk tier, and any action that waits for the operator (deploy to a production target, migration, anything that cannot be undone, with the rollback to exercise first, 04:117).
7. Step-specific review checks.

Per-project constants live once in `AGENTS.md`, which the guide already requires (templates/README.md:19): the stop comment, the PR description skeleton, how to handle reviews, the trust rules of 4.9, the fixed reviewer checks.

Execution, by any team member with any agent, in its own clone or worktree:

1. A step is ready when every step it needs has a record on main and no open PR holds its exclusive target. No "next action" line decides this.
2. The agent branches from main, opens a draft PR, runs the precondition. Failure means the brief is wrong about main: stop and post the stop comment. The operator decides.
3. The agent implements. It may read any file. It may change only paths in the scope. A failing done-when command or test after its own edit is normal work: it fixes the code within scope. It cannot change the brief, an existing test or a check script, because those are outside its scope and the gate reads the list from main (P4, P5).
4. The agent stops in three cases only: a false precondition, a needed path that is not in scope, an action marked as waiting for the operator. To widen the scope the operator edits the brief on main and the branch takes main (P6).
5. The agent writes `records/<id>.md` in the same PR: one changelog line, what changed, what was learned, what later steps must know, what was not checked. It replaces the state-file update, the changelog entry, the session log, the PR-side consolidated audit and the edit of the next handoff.
6. Before "ready": the scope gate and the done-when commands run; their output, naming the head commit, goes into the PR body. A person or CI, not only the agent, runs the gate once on the PR head.
7. Review: the number of reviewers is the tier's, decided in advance (K14). All start when the PR is ready. They read the brief's scope and done-when, the diff and the PR body. The agent assesses each finding and fixes the warranted ones (06:27); dispositions stay in its assessment comment.
8. Before merge: the branch contains current main; the gate and the done-when commands have passed on that head. The operator merges.

After merge: issues close. Nothing else. Version, tag and the changelog (assembled from the records since the last tag) are release actions by one person.

Files per step: brief, record, PR body, one assessment comment per review round, plus the producer-side bundle audit at Medium and High tier (02:59-60, unchanged). v2.3.1 asks for 11 to 12 documents (ceremony inventory, section 4.2).

## 5. The six named serializations, and where each goes

| Serialization in v2.3.1 | Where | v3 | Checked |
| --- | --- | --- | --- |
| Per-PR edits to shared files | state-t:3-4, :10-11, :15-25; template:94-95; 02:11; 00:13; decision-log.template.md:3 | Per-step record file. State file keeps only facts that change rarely. Changelog assembled at release. Decision rows come with plan commits. | P1, P2, P3, P8 |
| Version-equality gate | template:5, :46-47; assume-t:15 | Removed. Preconditions test what the step needs. Version assigned at release. | P1, P3, P7 |
| Handoff chain | 03:64, 03:66; handoff-t:3; template:98; 02:11; 02:42, 02:48 | Removed. The brief names what it needs. A step writes "for later steps" in its own record. | P3, P7 |
| Single next action | state-t:4, :11, :21-25 | Removed. Ready = needs have records on main and the target is free. Open steps = briefs without a record. | P3 |
| Batch production | 01:48; 05:42; assume-t:3, :25 | Briefs carry no snapshot values, so independent briefs written ahead do not go stale through a sibling merge. Dependent briefs wait for their dependency. | P3, P7 (reasoned for staleness; not observed on a project) |
| Shared targets | 04:115; 02:40; 06:48; state-t:43 | The brief names an exclusive target. One open step per target. The deployed build is read from the target, not from a shared table cell. | Not tested (no hardware) |

## 6. What stays serial, and why

1. Step B needs step A's code. B's precondition fails until A's record is on main (P7). This is a real dependency, declared in the plan.
2. Merges to main happen one at a time, and the merged head must pass the machine-runnable checks. Otherwise the merged result is unchecked output (README:26).
3. One exclusive target carries one step at a time. Two branch builds on one board overwrite each other (PF-2.3, S38).
4. Inside a step: checks before code, review before merge, the operator before any action that cannot be undone, the rollback exercised before a production target (04:117).
5. Planning: the assumption audit before a plan (02:105), a research step before a step that rests on an uncited capability (02:111), the superseding decision line with the plan (02:113, 03:74), the housekeeping PR after a long pause (03:86). None of these chains one step to the next.
6. Release: version, tag, changelog assembly. One person, one action.
7. Files that hold rarely-changing shared facts (`CURRENT-STATE.md`, `AGENTS.md`, the decision log). Two PRs that change the same one at the same time conflict and are resolved by hand (P8: one hunk, keep both rows). Step PRs do not touch them in the normal case.
8. Operator attention. The guide puts review orchestration at 30 to 60 minutes per step (01:54). With one operator this, not the files, may be the limit. The proposal does not remove it. Opinion: scripting the review requests (06:21) and one owner per step are the only levers, and neither is measured.

Two steps with overlapping scope are not forbidden. The second to merge takes main and runs its checks again. The planner sequences them when that rework would cost more than waiting.

## 7. Keep

| Item | Why |
| --- | --- |
| The one rule: a check defined in advance confirms AI output (README:22-26, 00:26) | The premise of the guide. Every v3 rule here is tested against it. |
| One change, one branch, one PR; a human merges (00:7, 00:13, 04:114) | Already parallel-friendly. |
| Executable criteria and a precondition gate that stops (00:9-10, 04:26, template:43) | A false precondition means the brief is wrong. The stop is the right action there (C06). |
| State lives in the repository; the record is in the same PR (README:53, 02:13) | Kept as a rule. Only its form changes, from shared lines to a per-step file. |
| Assumption audit before a plan; research before an uncited capability (02:105-111) | Checks defined in advance at plan level. They do not chain steps (S25, S26). |
| Self-containedness test for the brief (04:107) | It is the rule that lets a step start from main alone. |
| `scope-gate.py`, base at the merge-base (scope-gate.py:11-12) | The one mechanism already written for a moving main (P3, P4). |
| Section 4.9: least privilege, named targets, instruction sources, rollback (04:113-118) | These guard the actions that cannot be undone. They need a carrier in `AGENTS.md` (K39, K40). |
| Decision log, one line per decision, superseding line first (03:72-74) | Serial by necessity and cheap. |
| Independent review, assess-then-fix; tiers for producer-side cost; restart protocol; chapter 0 (00:11, 06:27, 02:50-64, 03:76-88) | None of them serializes steps. Chapter 0 is the base v3 grows from. |

## 8. Drop

| # | Item | Guide refs | Resolves | Risk: what is lost, what still catches it |
| --- | --- | --- | --- | --- |
| D1 | Hand-edited per-step lines of the state file: Last verified, Next action, version and SHA, steps counter, What just shipped, What's next, Recently resolved | state-t:3-4, :10-11, :15-25, :33-37, :78; template:94; 03:36-37 | K34, K32, PF-2.1, GT-4.2b, S04-S08 | No hand-written "last and next" page. `git log`, tags and the list of briefs without a record give the same facts. |
| D2 | "More than one step old" freshness rule and the Last-verified dashboard number | 03:48; state-t:41; 07:38 | GT-4.2a, GT-4.2b, S40 | A date compared with a step count is gone. Preconditions check each fact a step relies on; the restart protocol covers pauses. |
| D3 | `cat VERSION` gate and the Prerequisite-version header | template:5, :46-47; assume-t:15 | K21, K34, PF-4.3b, S14 | A step could start on a main that lacks something. The precondition tests for that thing directly. |
| D4 | Version bump in every step PR; version as step id | 02:10; 03:64; template:60, :95, :117, :135; 04:74 | K34, R6b, S16, S17 | Builds between releases share a version string. Evidence names the commit (02:73). |
| D5 | Session handoff file and the edit of the next step's handoff or prompt | 03:53-68; 02:11; 04:13; template:98; handoff-t:1-35; 02:42, 02:48 | K22, PF-3b, R1b, S18, S20-S22, C20 | "Context that carries forward" as a separate file. The record's "for later steps" lines and the brief's Needs carry it. |
| D6 | Changelog entry written into the shared file by each PR | template:95; 00:13; 02:11 | K34, R6b, S13 | No current changelog between releases. The records hold every line; assembly is one command. |
| D7 | Agent-written allowed list in `.git` | template:58; CHANGELOG.md:7 | K02, GT-1.1e, R2a | The brief must be on main before the branch is cut. |
| D8 | Consolidated audit of the PR by the coding agent, its verdict, self-grades and batch numbers | 06:31-40; audit-t:5-7, :15-41; template:97, :116; setup:43 | K04, K13, K18, K55, GT-4.3b, S32 | The agent's prompt-quality score. Fix cycles are countable from the PR; dispositions stay in the assessment comment; the operator judges findings (02:23). |
| D9 | Session log as a separate required file | 02:11; template:96; setup:43 | GT-4.3a | A per-session command trail in the repository. The PR body holds the outputs, the record holds what was learned. |
| D10 | Setup-and-review file per step; PR round-summary table | 04:12; setup:1-47; template:129-130 | K03, K06, K18, K35 (in part) | Per-step copy of Block A and Block B. Constants move to `AGENTS.md`; step-specific review checks move into the brief. |
| D11 | Live-extract table committed per bundle | 05:42; assume-t:5-17 | K21, K30, S19 | A producer may embed a fact from memory. Each fact the step relies on has a precondition command, so a wrong one stops the run. |
| D12 | Batch production rule and batch-to-batch audit section | 01:48; assume-t:3, :25; 02:105 ("batch of prompts") | K21, K30, S23, S24 | None found. Leftovers go to the tracker (03:49). |
| D13 | Unimplemented-recommendations table and KPI table in the state file | 03:49; state-t:47-53, :67-74; 06:60, 06:62; 07:10 | K53, K52, K55 | A recommendation list inside the always-read file. Tracker issue or declined with a reason (reconciled change 10); KPI row in the closure record (change 16). |
| D14 | Fixed review order and the pasted one-line instruction per round | 06:13-17; 06:23; setup:24-26 | S30, S31, K14 (in part) | The second external reviewer no longer reads after the first. Nothing depends on that once D8 is dropped. |

## 9. Simplify

| # | Item | Guide refs | Change | Resolves | Risk |
| --- | --- | --- | --- | --- | --- |
| M1 | `CURRENT-STATE.md` | 03:29-44; state-t:8-13, :39-65 | Keep only facts that change rarely: toolchain pins, targets and addresses, constraints, stale documents, plan-level measurements with date and commit. A PR edits it only when such a fact changes. | K34, K52, K26, PF-1c | Rare conflicts remain when two PRs change the same fact. |
| M2 | Three-file bundle | 04:9-13; 04:21-33 | One brief with seven parts (section 4). Chapter 4 links to the template and does not restate it. | K29, C5, ceremony 11-12 documents | The producer must keep step-specific content only. |
| M3 | Preconditions | template:41-54; 04:43-48, 04:66, 04:70 | Executable form only (reconciled change 2). Test presence, absence or a test result. | K01, K19, S15 | A presence test is weaker than an exact count. Build and tests catch what it misses. |
| M4 | Scope | template:56-65; 04:27, 04:74; scope-gate.py:47 | Gate reads the list from the brief at the merge-base. Existing tests and briefs are out unless the step is about them. | K02, K17, RS-2b, RS-3.1b | The agent's session still runs the gate, so one run by a person or CI is needed. |
| M5 | Checks after the agent's own edits | template:84-90; 04:64 | Two named kinds: precondition (stop) and done-when (the agent fixes code within scope). | K19, C2 (Claude-2), C07 | More agent retries. The checks are outside its scope, so it cannot pass by editing them. |
| M6 | Loop and flowchart | 02:31-48 | "A step is ready when its needs have records on main and its target is free" replaces "next step reads CURRENT-STATE + handoff". | K34, K05, S20 | None found. |
| M7 | Decision log | decision-log.template.md:3, :7-9; 03:72; 00:14 | Ids are date plus a short name, not counters. Rows are added with plan commits; a step that meets a decision writes it in its record for the planner. | K33, S12 | A decision made inside a step lands one commit later. |
| M8 | Evidence | template:113-115; 06:48; 02:73 | Evidence names its commit; machine-runnable checks run again on the head that merges (reconciled change 5). | K05, C6 (Claude-2) | Target evidence taken before main moved (open decision 3). |
| M9 | Deployment targets | 04:115; 02:40; state-t:43 | The brief names an exclusive target; one open step per target; deployed build read from the target. | PF-2.3, S38, S39 | Steps that share one board stay serial. |
| M10 | Operator | 01:58-64; 02:23 | Each step has an owner who reads its reviews and merges it. "The human (You)" becomes "the step's owner". | S36, K34 | Two people can merge at once; item 2 of section 6 covers it. |
| M11 | Workspace | setup:7-13 | One clone or worktree per step. | S47 | None found. |
| M12 | Reviewer count | 02:62; 06:19 | Decided per tier in advance; all reviewers start when the PR is ready (reconciled change 12). | K14, K15, C12 (Claude-2) | Fewer reviews on low tiers is not observed (the adopter kept five). |
| M13 | Audit template | audit-t:1-3, :48-51; templates/README.md:11 | Serves bundle audits only, named without a PR number, with the "at most once" re-audit limit (reconciled change 8). | K24, GT-4.3b, GT-1.2b, R2e | None found. |
| M14 | Phase closure, calendar, restart wording | 06:54-62; 06:85-86; 03:86; restart-checklist.md:35 | Closure writes one closure record and edits no shared table. Calendar counts merged steps per week. Restart records its results in the housekeeping PR. | S41, S46, K55 | The closure KPI row is no longer in the always-read file. |

## 10. Agent freedom

| Constraint in v2.3.1 | Change | The check that takes over |
| --- | --- | --- |
| "Execute them literally" (template:14; 02:21) | Stop on a false precondition, a path outside scope or an operator-only action. Otherwise implement and fix within scope. | Precondition block, scope gate, done-when commands, build and tests. Trial: the adopter allowed one repair only (PLAN-045). |
| Never fix a failing checkpoint after own edits (template:88-90; 04:64) | A failing done-when command is normal work. | The same command, which the agent cannot edit (P4, P5). |
| Agent writes the list the gate reads (template:58) | Removed. | Gate reads the brief at the merge-base (P4). |
| Exact file list on intent steps (template:58-61; scope-gate.py:67) | The scope may name a directory for the step's own area. | Patched gate (P9). Proposal to trial. |
| "nothing else" on what the agent is given (00:8) | The agent may read any file; only writes are limited. | Scope gate. |
| Edit the next step's handoff, while other steps' files are forbidden (template:98 against template:64) | Removed. "For later steps" goes in the agent's own record. | Scope gate fails an edit to another step's file (P4). |
| Agent writes What's next, open issues and routes recommendations in the state file (template:94) | Removed from the agent. It writes its record only. | Planner and tracker own that content (02:19, 02:23). |
| Waits for a pasted line each review round (06:23; setup:24-26) | The review-handling instruction is in `AGENTS.md` once; the owner says when reviews are in. | Assessment comment read by the owner (06:27). Proposal to trial. |

## 11. Patch or structure

Where the reconciled patch is enough, unchanged: change 1 (tests), 3 (linter fails closed), 9 (producer contract), 11 (evidence claims), 15 (trust rules in `AGENTS.md`), 16 (process numbers at closure), 17 except its state-template rows.

Where the patch is kept but lands in the new form: change 2 (executable preconditions, now M3), 5 (evidence names the head, M8), 6 and 7 (reviewers read the brief; PR skeleton, now in `AGENTS.md`), 8 (audit verdict wording, M13), 12 (reviewer count, M12), 10 (recommendations to the tracker, D13; the decision-log row limit stays useful; the state-file size limit becomes a backstop because the growing sections are gone).

Where structure must change, because the patch leaves the cause in place:

- Change 14 makes "one step at a time" the stated design. This proposal removes the causes instead (D1 to D6, M6). They cannot both be applied.
- Change 4 keeps the list in `.git`, written by the agent from a heredoc. P4 shows the agent can still add a line. Reading the brief at the merge-base closes it.
- Change 13 adds prose ("never by weakening a supplied or existing test"). M4 turns it into a path check the gate already does (P5).

## 12. Not to add

1. A lock file, board file or status table for targets or step state. It would be a shared file that every step edits, which is the defect being removed.
2. A "re-run section 2 after a rebase" rule on top of the VERSION gate (Neon). It stops every time (K34, reproduced there; P1 here).
3. Per-workstream state files (PDF). Per-step records plus derived status do the job with fewer files.
4. The playbook as a session-start document, or its second review wave, blind second round and five-gate check. They add sessions and a second rulebook (playbook-fit, section 5).
5. A traceability ledger or rule register that steps must update (playbook III.2, Claude-2 item 9). One more shared file per step.
6. `merge=union`, custom merge drivers or a merge queue as a requirement. P8 shows union works locally; platform behaviour is unverified, and the design does not need it.

## 13. Unproven: proposals to trial, not rules

1. Per-step record files in place of the state update, changelog entry, session log and PR audit. They merge cleanly in a scratch repo (P3). No project has used them.
2. Version assigned at release. The source project's firmware reports a version per step; its build would have to derive one from git.
3. Directory entries in the scope list (P9). A wider write area is not observed anywhere.
4. Fix-within-scope without a repair limit. The adopter observed one repair, then stop.
5. Target hold derived from open PRs. No hardware test.
6. Briefs for independent steps written ahead stay valid. Reasoned from P3 and P7, not observed.
7. Throughput. Nothing measures whether two to four steps in flight shorten the calendar. Operator review time may be the limit (section 6, item 8).
8. Not retaking target evidence when only unrelated paths merged since.

A trial that fits the guide's own 04:95 and 05:75: run one phase with two independent steps in flight; record, from git and the PR platform only, conflicted files per merge, stops by kind, and merged steps per week against the previous phase.

## 14. Open decisions for the author

1. Should v3 support two to four steps in flight, as proposed here, or state "one step at a time" as reconciled change 14 does?
2. May the version be assigned at release instead of in each step PR? If a deployed build must report a per-step version, can the build derive it from git?
3. Must target evidence be retaken when main moved between the evidence and the merge, or only when the incoming commits touch the step's scope?
4. May the agent fix a failed check of its own edits within scope? That changes "checkpoints stop the agent", which README:14 lists as mandatory.
5. Who merges in a small team: one named operator, or the owner of each step?
6. Keep the prescriptive style (finished code in the brief) for irreversible steps, or make intent the only style? A prescriptive brief must be produced right before dispatch (S28).

## 15. Contradictions I checked for in this proposal

| # | Possible contradiction | Result |
| --- | --- | --- |
| a | "Record in the same PR" against "the state file is not edited per PR" | Consistent. The record is the in-PR state update. The drift of 02:13 (state file a step behind) cannot occur for per-step facts, because the state file no longer holds them. |
| b | "Brief on main before the branch" against "main is protected, only the operator merges" (04:114) | Consistent. Briefs land with the plan or as one small commit by the planner or operator. They are per-step files, so two brief commits do not conflict. It is one more commit per plan, not per step. |
| c | "The agent fixes within scope" against "untrusted until a check defined in advance confirms it" | Consistent only together with M4: the checks are outside the scope, the list is read from main (P4, P5), and someone other than the agent runs the gate once. Without M4 this would weaken the rule. |
| d | "Stop on a failed precondition" against "fix a failed done-when" | Two kinds with different names and positions (before any edit, after edits). No check is both. The third stop reason (operator-only action) is listed in the brief. |
| e | "Derived status" against "a session starts from one short file" (03:5) | Consistent. A coding session reads the state file and its brief. A planning session reads the plan and the list of records. No re-explanation by a person. |
| f | "Decision rows come with plan commits" against 00:14 in the one-page workflow | Consistent. There the operator is the planner. |
| g | "Changelog assembled at release" against "post-merge work is tagging and closing" (02:11) and lint L1 | Consistent. The content is written in the PR. Assembly is a mechanical release action, like the tag. L1 stays as it is. |
| h | "Target hold" against "no shared file" | Consistent. The hold is the open PR whose brief names the target. No file. Unproven (section 13). |
| i | "Reviewers start together" against 06:17 (second external review feeds the audit) | Consistent once D8 is applied. D14 must not be applied without D8. |
| j | D8 (drop the PR audit) against the tier table's producer audits (02:59-60) | Consistent. M13 keeps the template for bundle audits only. |
| k | "Existing tests are outside scope" against a step whose job is to change a test | Consistent. The brief lists that test file, a decision made in advance by the producer. |
| l | D2 (no Last verified) against restart-checklist.md:35 and 03:86 | Needs the M14 rewording. Listed there. |
| m | D4 (no per-step version) against template:135 "Tag `<version>`" | Section 9 of the old template is reduced to "issues close". The tag moves to release. |
| n | This proposal against reconciled change 14 | They exclude each other. Stated in sections 1 and 11 and as open decision 1. |
| o | Any file that every step PR still edits | None in the design: a step PR changes its code, its tests and its own record. Checked in P3 ("paths changed by more than one of the four merges: none"). |
| p | Reliance on a refuted claim | None. Not used: RS-3.2b, PF-4.0, GT-4.1b, K12, K20, K60. D8 rests on K13 in its narrow form, K04, K18 and K55. |

## 16. Limits

- One reader, one pass. No second checker saw this file.
- The proposal is a shape, not a text. It names no wording for the v3 chapters.
- Scratch probes use a toy repository with squash merges. Real conflicts in code are outside what they show.
- The adopter numbers come from one adoption in the author's own project.
- I did not read other branches or `/home/user/Planning-Workflow`.
