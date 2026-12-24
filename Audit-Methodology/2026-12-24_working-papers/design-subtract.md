# v3 by subtraction: the minimum workflow as the whole method

Label: design:subtract. Date: 2026-12-24. Guide at `450c446` (v2.3.1). Adopter at `4f7384f`. Read-only on the guide, the audits, the inputs and the adopter. Scratch: `/tmp/claude-0/s/983388445139/scratchpad/wf/design-subtract/`.

References: `04:66` is chapter file `04-...md`, line 66. `template` is `templates/agent-prompt.template.md`, `setup` is `templates/setup-and-review.template.md`, `audit` is `templates/consolidated-audit.template.md`, `state` is `templates/CURRENT-STATE.template.md`, `handoff` is `templates/session-handoff.template.md`, `assume` is `templates/planning-assumption-audit.md`. `examples:42` is `examples/esp32-gateway/README.md`, line 42. K-numbers are clusters of `2026-12-23_reconciliation-report.md`. Carbon ids (RS-, PF-, GT-, N-, "Carbon R..") and Claude-2 ids (C.., T.., D.., S.., "Claude-2 R..") are the claims as verified in `OUT/verify-*.md` and `OUT/adjudicate-claude2.md`. I use a claim only in its verified (often narrowed) form.

## 1. Result in brief

This is a proposal from one angle (subtract first). It is not a tested method. Section 12 lists what no source has observed.

1. Chapter 0 already holds the method. Its eight rules need 5 to 6 documents and 1 review per step. The full method of chapters 2 to 6 asks for 11 to 12 documents, about 52 named blocks and 5 reviews per step at every tier, and 6 of its 68 per-step items are read by a script (counts from `OUT/inventory-ceremony.md`, not re-counted by me).
2. Applying the test in section 2 to every element of chapters 1 to 7 and the templates, most of what chapters 2 to 6 add on top of chapter 0 does not pass. v3 can be chapter 0 made complete, plus a short list of additions that are switched on by risk tier or by a recurrence.
3. Three things need a change of structure, not a text patch: the per-step paperwork (three-file bundle, handoff, session log, consolidated audit), the shared lines that every PR edits (version, changelog, top of the state file), and the model of the coding agent (literal executor with a closed file list). The 17 reconciled changes patch around all three. Section 9 says which of the 17 still apply.
4. Per step under this proposal: 1 task file, 1 PR body with evidence, 1 step note, the agent's assessment comment, and at least 1 independent review. Two more only when they apply: state-file rows, one decision-log line.
5. Two steps with no code dependency can run and merge in any order, because no PR edits a shared line (probe P2 below: clean merge and clean rebase). With the v2 templates as written the same case gives 5 conflict hunks in 3 files and a failing VERSION gate (`OUT/inventory-serialization.md`, scenario P).
6. Nothing is added that does not replace something. Tool changes: a mode of the existing `scope-gate.py` (prototype in scratch, 31 of 31 guide tests still pass), the linter fixes and the size check the reconciliation already proposed (changes 3 and 10), and a starter linter shipped with no active project rule.

## 2. The test, the evidence base, and what I checked myself

The test for every element outside chapter 0:

- (a) Which verified failure does it prevent? Verified means the guide names an incident, or a reviewer reproduced it.
- (b) Is there evidence that it works? The limit here is K46 to K49. K46: the reported results (README:63-64) come from the April to May 2026 process ("a writing guide, checkpoints and a simple PRE-PR scope check", reconciled change 11), before tiered producer audits, compile-before-dispatch, intent prompts, the producer contract, the freeze rule and `scope-gate.py` had run on a code step. K47: the record is too thin to show what the linter added. K48: the 2 to 6 down to 0 to 1 result came from checkpoints whose template said "STOP. Fix the issue before continuing". K49: the 800-line figure and the 60/85/92 % rates have no source record.
- (c) Does a mechanical check already catch the same failure?

An element that prevents no verified failure, or has no evidence and is covered by a mechanical check, is dropped or moved to `examples/`. An element that prevents a verified failure but in a costly form is simplified.

What I checked myself:

| Probe | What I ran (scratch copy) | Result |
| --- | --- | --- |
| P0 | `bash tests/run-tests.sh` on a copy of `templates/` and `tests/` | 31 passed, 0 failed |
| P1 | `scope-gate.py` with an added `--task <file>` mode (33 lines in the diff against the original): the protected list is read from the task file as committed at the base, plus the task file itself; any changed path in that list fails | Free edit plus a new test file: PASS, exit 0, changed paths printed. Protected test changed: FAIL. Acceptance script changed: FAIL. Agent deletes the entry from the task file and then changes the test: FAIL on both paths. Guide tests on the patched gate: 31 of 31. |
| P2 | Two task files committed to `main`; two branches, disjoint code, each adds only its own step note | Both gates PASS. Merge A: exit 0. `git merge-tree main step-B`: exit 0. Rebase B: exit 0. Gate B after rebase: PASS. Merge B: exit 0. No conflict in any file. |
| P3 | Planner corrects the task file on `main` while the step is open; the branch merges `main` | Gate PASS after the sync (the planner's change is not counted against the branch). A path the corrected task protects, then changed by the branch: FAIL, exit 1. |
| A1 | Adopter `Docs/development-process-guide.md:240` and `Docs/decisions/decision-log.md:87` | The adopter repairs its own failed edit once and reruns the checkpoint since 2026-11-22 (PLAN-045). |
| A2 | Adopter `wc -lc` | `prompts/producer-contract.md` 94 lines, 28,970 B; `CURRENT-STATE.md` 69,750 B; decision log 128,003 B. |

Everything else rests on the guide text at the lines cited (all read in full by me) and on the reports under `OUT/`, named where used. I did not re-derive K46 to K49 or the adopter metrics.

Fact about speed, to keep the claim honest: after adoption the adopter merged a code step every 3.0 to 4.1 days against 1.39 before, but code lines changed per calendar day rose from 116 to 252, and steps became larger (161 to 965 code lines per step). Documentation bytes per step rose about 12 times (81,113 to 1,006,831). Source: `OUT/metrics-adopter.md`. So "v2 slowed development" is not shown by lines per day. What is shown is the weight per step and the serial structure. This proposal rests on those two.

## 3. The kernel: chapter 0, rule by rule

| Rule (00:7-14) | Verdict | Change, and why |
| --- | --- | --- |
| 1. One change, one branch, one PR; "done" written first | Keep | The task file (section 5) is where "done" is written. |
| 2. "The state file (`CURRENT-STATE.md`) and the files the task touches - nothing else." (00:8) | Simplify | The operator gives the task file and the state file as starting points; the agent may read the repository. 04:107 already hands over "the repository and nothing else", and intent prompts need the agent to read callers and tests (RS-2c, constraint C17 has no incident). |
| 3. Executable acceptance criteria | Keep | This is the carrier of the one rule (README:26, 00:26). |
| 4. Agent implements, runs build and tests, stops on a wrong assumption, "does not adjust the check to fit" (00:10) | Keep, make the last clause mechanical | The checks live in the task file and the files it names; the gate fails a branch that changes them (P1). Today the clause is prose only, and a weakened in-scope test passes the scope gate (K17). |
| 5. One independent review; agent assesses before fixing | Keep | More reviewers come from the risk tier, decided in advance (K14, reconciled change 12). |
| 6. Evidence verbatim in the PR body; running-system evidence from the running system | Keep | Add the credential check (K42, change 15) and the commit the evidence came from (K05, change 5). |
| 7. State file, changelog entry and a three-line note in the same PR; the human merges | Simplify | One step note in its own file replaces the changelog entry and the note. The state file changes only when one of its facts changes. This removes the shared-line conflicts (K34, PF-2.1). The human merge stays. |
| 8. One line per decision in the decision log | Keep | With the row-size check (K33, K52, change 10). |

## 4. Every other element against the test

Verdicts: K keep, S simplify, D drop from the method, X move to `examples/esp32-gateway/`.

### Chapter 1

| Element | Ref | (a) failure | (b) evidence | (c) mechanical check | Verdict |
| --- | --- | --- | --- | --- | --- |
| Capability table "Agents reliably do / do not" | 01:12-25 | Each row cost "at least one day" (01:12) | One project, 2026; no re-test rule (S4) | none | X. Keep the consequence line 01:23. |
| Split threshold by own signal | 01:31, 01:34 | Partial edits on two monoliths (01:29) | 800 has no record (K49); "your own fix-cycle count" is the stated signal | build, tests | K, one sentence. Numbers per change 11. |
| Fragments, assembly step, committed generated files as the preferred structure | 01:35, 01:74, 07:11, state:63-64, template:61, setup:37 | Answered one framework's single-header need (RS-4.1) | Created L6 and extra scope entries (RS-4.2, two of three parts) | identity check where a project has generated files | X. Method text: "keep files small enough for the agent, with the language's own modules". |
| Mid-tier coder, "the prompt ... does the reasoning for them" | 01:47 | none named (constraint C26) | 01:70: "The agents had done exactly what the prompts said. But the prompts were wrong." | n/a | D (RS-3.1a, Claude-2 C8 second half). |
| "Size a phase so its prompt production fits one planning session" | 01:48 | none | Batch prompts go stale (K21, reproduced) | preconditions stop | D. Replace per change 14: write a task from `main` after the steps it depends on have merged. |
| Reviewer from another model family | 01:52 | shared blind spots | percentages underived (K49) | n/a | K as kernel rule 5; percentages out (change 11). |
| Operator's job | 01:56-66 | unverified output | premise of the guide | n/a | K. For a team: each person is the operator of the steps they dispatch. |

### Chapter 2

| Element | Ref | (a) | (b) | (c) | Verdict |
| --- | --- | --- | --- | --- | --- |
| Phase, step, PR | 02:3-11 | scope creep (asserted, no incident) | pre-v2 process | n/a | K. Drop "6-12 steps" (02:9, K58) and the per-step version tag (02:10) from the method. |
| "All in-PR" | 02:13 | state a step behind, stale addresses (observed) | pre-v2 process | none shipped (T6: gate passes with no deliverable changed) | K. The gate on the PR head can also require that the step note exists (one file test; not prototyped). |
| Five roles, each in its own session | 02:15-25 | "drifts toward what is easy to write" (no incident) | conflicts with 01:48 in wording (K21) | n/a | S. Planner with operator, coding agent, reviewer. A separate producer session returns on chapter 0's own trigger (00:20). |
| Risk tiers | 02:50-64 | 10x verification when every step was high (02:64, observed) | tiered producer audits had not run (K46) | n/a | S. The tier sets three things, decided in advance: number of reviewers, an independent read of the task before dispatch, a rehearsed rollback. Example rows to X. |
| Reviewer count fixed across tiers | 02:62 | one-of-five catches (anecdote, 01:52) | estimate only (K49); adopter tiered two days after adoption (K14) | n/a | D (change 12). |
| Source-of-truth list | 02:66-84 | three sources disagreed (02:84, observed) | used in the restart | n/a | K. Patch only: put the scope into the lead sentence 02:68 (K28; adjudication of Claude-2 D6). |
| Truth-seeking rules | 02:86-101 | pitfall 1 (02:98-99, observed) | none | none | K. Short, not per-step work. |
| Assumption audit, five questions | 02:103-115 | pitfalls 10, 11, 12 (observed, 02:115) | "would each have caught one" | none | K, once per plan. Question 4 becomes conditional on a continuously running product. |

### Chapter 3

| Element | Ref | (a) | (b) | (c) | Verdict |
| --- | --- | --- | --- | --- | --- |
| Five-layer table and token reading budgets | 03:9-27, 01:36 | over-documentation (pitfall 5, observed) | budgets were prose and the adopter overran them 9x and 11x in 37 days (K52, N-04, N-06) | size check (change 10) | D. The size check replaces it. One sentence stays: history is never required reading. |
| State file with ten sections, edited in every PR | 03:29-51, state:1-78 | re-explaining the project; stale addresses | worked at 7,943 B before adoption; 69,750 B after (N-02, K52, K53) | size check | S. Only facts that git and the tracker cannot give: deployment targets and the build on each, measurements with date and commit, toolchain pins, stale documents. Edited only when one of these changes. |
| "Last verified ... more than one step old" | 03:48, 07:38, template:94 | stale state | a date against a step count; bumped without a check attached (GT-4.2a, GT-4.2b) | none | D. Each fact row carries its own date and commit (state:43 already has "Measured on"). |
| "No third option" ledger | 03:49, 06:62, 07:10, state:47-53 | a lost recommendation (observed, 03:49) | became 55 % of the adopter's state file (K53) | tracker | D per change 10: a tracked issue, or declined with a reason in the PR. |
| Handoff per step, edited by the previous step's agent | 03:53-68, 04:13, handoff:1-35, template:98 | next session starts cold | two authors, fails the scope gate unless pre-listed (K22, C5), records a stale SHA (PF-3b) | none | D. "What the next step must know" goes into the step note; the next task is written from `main` (change 14). |
| Decision log | 03:70-74 | pitfall 11 (observed) | adopter rows average 864 characters (K33) | row-size check | K with change 10. |
| Restart protocol | 03:76-90 | observed, with the list at 03:88 | one restart | none | K with change 17 (K27). |
| Chat memory is not state | 03:92-100 | observed | n/a | none | K. |

### Chapter 4

| Element | Ref | (a) | (b) | (c) | Verdict |
| --- | --- | --- | --- | --- | --- |
| Three-file bundle | 04:9-17 | vague prompts cost 2 to 6 rounds (K57 wording) | the two pre-adoption steps measured had 33 and 49 KB of prompt plus audit; the nine steps after adoption had 130 KB to 1.3 MB in five bundle files (`OUT/metrics-adopter.md` C1) | none | S. One task file. |
| Skeleton of 11 blocks | 04:19-35, template:1-152 | as above | eight per-step texts are per-project constants: preamble, precedence line, failure comment, PR skeleton, section 9, most of Block A, the review line, 7 of 10 Block B rows (`OUT/inventory-ceremony.md`, finding 6) | lint reads one title | S. Five blocks per task; constants once in `AGENTS.md`. |
| Checkpoints stop, never fix | 04:37-70, template:84-90, 02:47, README:14 | plausible-narrative trap; stale facts (04:80) | result came under stop-then-fix (K48); exact counts fail on correct code (K19); never-fix has no evidence (constraint C07); adopter relaxed it (A1) | the check itself, rerun | S. Two kinds by position: preconditions stop; result checks are repaired and rerun, unchanged (Claude-2 C2, D3, R3). |
| Closed file list in section 3 | 04:27, 04:72-76, template:16, template:58-67 | scope creep (asserted, 02:9) | the only cited incident is a false stop (04:74); the gate reads a list the agent writes (K02, GT-1.1e); exact paths only (T5); binds intent steps too (RS-2a, RS-2b) | scope gate, reviewers see the diff | S. Protected paths instead of permitted paths (P1). |
| Every embedded fact is a liability | 04:78-87 | observed (04:80, 05:13) | n/a | precondition checks | K. This is the core of chapter 4. |
| Prescriptive style with finished code | 04:91, 02:60, template:82 | "an agent's freedom is itself the risk" (no incident, constraint C25) | its recorded failure is F-6, code in prose; adds producer coding, scratch compile and prose audits (RS-1.3); fenced code is 70 to 71 % of the two HIGH prompts; finished production C++ is 35 % and 18 % of them (N-12, text lens and reproduction lens) | compiler, tests, rollback | D as a prompt style. Unproven at High tier, see section 12. |
| Intent and acceptance | 04:93-95 | removes fact classes at the source | "Trial ... and let the data decide" (04:95); not run when the guide was written (K46) | CI build | K as the one style. |
| Agent does the system testing | 04:97-103 | evidence trail lost (05:13) | pre-v2 process | none | K. Firmware wording (clean build around deploy, binary size, 04:101) to X. |
| Self-containedness test | 04:105-107 | F-1 | n/a | L3 pattern | K. |
| Permissions and release | 04:109-118 | merge, deploy, credentials, instruction sources, rollback | adopter: a bot pushed to a step branch (K41); a HIGH step reached production with an unexercised recovery (K39) | protected `main`; no template carries the rest (K40) | K. Carried once in `AGENTS.md`; rollback as a line of the High tier. |

### Chapter 5

| Element | Ref | (a) | (b) | (c) | Verdict |
| --- | --- | --- | --- | --- | --- |
| Incident narrative and F-1 to F-8 | 05:11-30 | n/a | n/a | n/a | X. |
| Why prose rules fail | 05:32-36 | observed | no number (K57); lint claim too thin (K47) | n/a | K, one paragraph, corrected per change 11. |
| Gate 1, live-extract table per bundle | 05:42, assume:5-17 | facts from memory | nothing reads the table (`OUT/inventory-ceremony.md`, finding 7); batch form goes stale (K21) | precondition checks | D. Each embedded fact becomes a precondition command in the task. |
| Gates 2 to 4, pin numbers, anchor by symbol, self-contained | 05:43-45 | observed (05:13) | n/a | precondition checks; lint on recurrence | K as one sentence under "embedded facts". |
| Gate 5, compile before dispatch | 05:46, assume:38-41 | F-6 | not run at the time (07:26) | compiler | D together with code in prompts. Nothing to compile before dispatch when the task carries no finished code. |
| Gate 6, audit by tier | 05:47, audit:1-51 | producer drift | no end rule (K24); adopter bundle audits of 452 to 907 KB (N-10) | none | S. High tier only: one independent read of the task file, one round (change 8 "at most once"). |
| Gate 7, precedence line | 05:48, template:7 | producer follows the last document read | binds the agent to a document it does not read (K07) | n/a | D (change 9). |
| Rule budget and the 150-line contract | 05:52-58, 07:15 | doctrine attenuation (observed) | contract required, never supplied (K23); adopter's reached 28,970 B (A2) | none | D for the contract: with a five-block task the template is the contract. K for one sentence: a rule enters only with its check or with the removal of another line (S7, Claude-2 C9, Claude-2 R13). |
| Freeze rule | 05:60-64 | pitfalls 6 and 7 (observed) | no mechanism; eight non-code PRs preceded the first code step on the adopter (K54) | none | S to one sentence, with a number the operator can compute (section 5.5). |
| Five numbers per batch in the audit | 05:66-75, audit:35-41 | n/a | the agent cannot observe them (K55) | none | S per change 16: per phase, by the operator. |

### Chapter 6 and 7

| Element | Ref | (a) | (b) | (c) | Verdict |
| --- | --- | --- | --- | --- | --- |
| Five reviews in a fixed sequence | 06:11-21, 02:38 | single-reviewer catches (anecdote) | K14, K49 | n/a | X as the source project's pipeline. Method: at least one, by tier. |
| Assess-then-fix | 06:23-29 | blind fixes damage code | pre-v2 process | none | K. The agent lists every HIGH finding it declines at the top of its comment for the operator (K13 residual). |
| Consolidated audit per PR | 06:31-40, audit:1-51, template:97, template:116, setup:43 | none named | written by the agent about itself, finished after the last review (K04, K13); third copy of the dispositions (K18); numbers it cannot observe (K55); one template for two uses (GT-4.3b) | none | D. Dispositions stay in the assessment comment, recommendations go to the tracker, numbers go to closure. |
| Evidence from the running system | 06:42-50 | failures only production shows (observed) | pre-v2 process | none | K, conditional as 06:46 already words it. "binary size against its partition" to X. |
| Phase closure, seven items | 06:52-64 | plan contradicted the log (06:64, observed) | adds rules at every closure with no removal step (S7) | none | S to four items: issue sweep, plan against delivery, numbers row, rule changes under the one-sentence budget above. |
| KPI table with targets | 06:66-77, state:67-74, 07:32-38 | process weight | ratio undefined in place (K56, GT-4.1a); targets are source-project numbers without a label | git | S. One list, computable from git or the PR platform, own baseline. |
| Calendars from cadence | 06:79-89 | pitfall 10 (observed) | none | none | K as one paragraph; x1.6 and +-40 % to X. |
| Pitfalls table | 07:7-20 | all twelve observed | n/a | n/a | K as the one place for signals. Drop 07:22-30 (repeats chapters 2 and 5) and merge 07:32-38 into the numbers list. |

### Templates and tools

| File | Verdict |
| --- | --- |
| `agent-prompt.template.md` (152 lines) | S: becomes `task.template.md`, five blocks. |
| `setup-and-review.template.md` | D as a per-step file. Its constant text (Block A, the review line, 7 of 10 Block B rows) and section 4.9 become one `AGENTS.md` block template. This is the only "new" template and it replaces this file. |
| `session-handoff.template.md` | D. |
| `consolidated-audit.template.md` | D. |
| `planning-assumption-audit.md` | S: sections 2, 3, 4, 5, 7 stay with the plan; sections 1 and 6 go. |
| `CURRENT-STATE.template.md` | S: targets and builds, measurements, toolchain pins, stale documents. |
| `decision-log.template.md` | K with change 10. |
| `restart-checklist.md` | K with change 17. |
| `scope-gate.py` | S: protected mode, prints changed paths and the head (K02, K05, Carbon R2c). |
| `lint-prompts-starter.sh` | S: fail closed on a bad pattern (K09, change 3), `--sizes` (change 10), and no active project rule; L1 to L5 become commented examples (Claude-2 R13; the lint cases in `tests/run-tests.sh` that use them change in the same commit). |
| `lint-rules-starter.md` | S: the L1 to L7 table moves to X; the implementation notes at :31-34 stay. |
| `tests/run-tests.sh` | K with change 1. |

## 5. The shape of v3

### 5.1 Text

README (goal, the one rule, the legend, corrected evidence), then four short chapters, then `examples/`:

1. **The step.** Chapter 0 made complete: task file, preconditions, free implementation, protected checks, stop rule, evidence, step note, review, human merge. Absorbs 04, 06:11-50 and the per-step half of 02.
2. **Planning and state.** Plan and its five questions, risk tier, state file, decision log, source-of-truth list, truth-seeking, restart, chat memory. Absorbs 02:50-115 and 03.
3. **Keeping it small.** Embedded facts, lint on recurrence, the size check, the numbers list, closure, the freeze sentence. Absorbs 05 and 06:52-89.
4. **Pitfalls.** The table.

`examples/esp32-gateway/` receives everything that is the source project's: the five-reviewer pipeline, L1 to L7, fragments and generated files, the per-step version bump, device evidence wording, tier examples, the capability table, the 5.1 narrative, the KPI targets. `OUT/inventory-applicability.md` counts 122 lines that stand in the way of broad use, 36 of them in templates; this move is how most of them leave the method text. Opinion: a word target is the author's call. The measurable rule is the reconciliation's: `wc -w README.md 0*.md` (12,469 today) must go down with every release.

### 5.2 The task file (replaces agent prompt, setup-and-review, handoff, live-extract table)

Five blocks, nothing else:

1. **Goal and done.** What changes and what does not.
2. **Tier and limits.** LOW, MEDIUM or HIGH with a one-line reason; the deployment targets this step may use; actions that need the operator; for a risky change, the rollback and when it is rehearsed.
3. **Preconditions.** Commands that exit non-zero on a mismatch, in the `chk` form of reconciled change 2. One per fact the task relies on, plus "main is green". No `cat VERSION` (see 5.4).
4. **Acceptance.** Commands with expected results, and the test files that count as acceptance.
5. **Protected paths.** The acceptance scripts and test files named in block 4. The task file itself is always protected.

Everything constant per project (stop rule, failure report format, permission rules of 4.9, reviewer checklist, PR body sections) is in `AGENTS.md`, which `templates/README.md:19` already requires.

### 5.3 The step note (replaces changelog entry, three-line note, session log, handoff carry-forward, audit)

One new file per step, written in the PR: one line of what changed (collected into the changelog at release, Carbon R6b), what the agent did beyond the task or did not check, what later steps must know. No verdict, no self-grades.

### 5.4 Shared files

- No PR edits a line that every other PR also edits. The version is set when the project releases. Evidence names the commit (02:73 already asks for "version and commit").
- The state file changes only in a PR that changes a target, a deployed build, a measurement, a pin or the stale-document list.
- "What shipped" is `git log` and the step notes. "What is next" is the plan and the task files with no merged note.

### 5.5 Numbers (replaces 06:66-77, 05:68-73, audit:25-41, 07:32-38)

Per phase, by the operator, from git or the PR platform: review rounds per step after the first ready PR, stops per step by kind, non-step PRs per step PR (17:9 on the adopter after adoption, `OUT/metrics-adopter.md`), bytes of the always-read files, escaped defects. Operator time only if timed when it happened (06:77). No targets; the project's own previous phase is the baseline. The PR ratio replaces the session ratio of 07:36, which the adopter's KPI row records as "not recorded" (PF-1c).

## 6. One step, end to end

Standing, once per project: `AGENTS.md`; the slim state file; the plan with its five answers; the gate and the project's build and tests running in CI on every PR head, or run by the operator before merge where there is no CI.

1. **Task.** The planner and the operator write `tasks/<id>.md` from `main`, after the steps it depends on have merged. The operator approves it and it is committed to `main`. HIGH tier only: one reviewer from another model family reads the task file once; a high finding is fixed, cut from scope, or turned into a precondition.
2. **Start.** The operator gives the agent the task path. The agent branches from `main` and runs block 3. A mismatch stops the step with the fixed failure report. Only the operator restarts it.
3. **Work.** The agent reads what it needs, writes the code and any new tests, and runs block 4. If its own change fails a check, it repairs the change and runs the same check again. It never changes a protected path. It stops when an instruction seems wrong, when it cannot finish, or before an action the task or `AGENTS.md` reserves for the operator.
4. **Record.** The agent opens the PR. The body holds the precondition output, the acceptance output verbatim (checked for credentials), and, where the step deploys, the evidence from the running system with the commit deployed. The branch holds the step note. State-file rows and a decision-log line only if this step changed such a fact or made such a decision.
5. **Gate.** On the PR head, not in the agent's session: protected paths unchanged, step note present, build, tests, block 4.
6. **Review.** The number of reviewers the tier fixed in advance, at least one from another model family or a human. They read the task file, the diff and the PR body. The agent assesses each finding, fixes the warranted ones, and lists every HIGH finding it declines first in its comment. A new head reruns the gate; a change to runtime code retakes the running-system evidence.
7. **Merge.** The operator, on a green gate for the head. After the merge: close the tracked item, tag if the project releases here.

Written per step: task file, PR body, step note, assessment comment. Reviews: one or more. v2.3.1 full method: 11 to 12 documents and 5 reviews (`OUT/inventory-ceremony.md`).

Two tasks with no code dependency and no shared deployment target go through 1 to 7 at the same time, with different operators or the same one. The merge order does not matter (P2).

## 7. The coding agent: what is released and what stays locked

Released, each with what takes over:

| v2.3.1 constraint | Ref | v3 | Takes over |
| --- | --- | --- | --- |
| "Execute them literally" | template:14, 02:21, 04:5 | The agent chooses how to implement | Acceptance checks, protected paths, review. The rule's incident is from another activity (01:21), and it contradicts the intent style above which it sits (`OUT/inventory-agent-constraints.md`, finding 1). |
| "Do NOT remove safety constraints" | template:15 | Dropped as prose | The task file is a protected path (P1). |
| Closed file list | template:16, template:58 | Any file except protected paths | Gate in protected mode; reviewers and the gate output show every changed path. |
| Never fix a failed checkpoint after own edits | template:88-90, 04:64 | Repair own change, rerun the same check | The unchanged check. Observed form: April templates (K48), adopter since 2026-11-22 (A1). |
| Read the state file and task files, "nothing else" | 00:8, 03:24, 03:27 | Reads what the work needs | Nothing needed; size check keeps always-read files small. |
| Edit the next step's handoff | template:98, 03:64 | Writes "what later steps must know" in the step note | The planner writes the next task from `main` (change 14). |
| Writes the audit with verdict and self-grades | 06:33-38, audit:5-33 | Lists what it did beyond the task and what it did not check | Reviewers, the gate on the head, the operator at merge. |
| Setup ritual and "Never paste block B to the agent" | setup:3, setup:10-22 | One block in `AGENTS.md`; the agent may see the reviewer checklist | Branch test (template:33), protected `main` (04:114). |

Locked, unchanged or stronger: never merges and never pushes to `main` (00:13, 04:114); deploys only to targets the task names (04:115); takes instructions only from the operator and the instruction files (04:116 with change 15); no credentials in output (04:103); rollback rehearsed before a risky change reaches production (04:117); never changes the task file or the checks it names (new, mechanical); stops on a failed precondition.

Opinion: this is the justified form of "more freedom". The eight constraints that protect irreversible actions stay, and three of them get a carrier they lack today (K39, K40, and targets in the task). Every released constraint is one for which the guide gives no incident, or whose incident belongs to another activity (C01, C02, C03, C07, C17, C18, C20, C31 in `OUT/inventory-agent-constraints.md`). Not every such constraint is released: evidence verbatim (C23) and the PR sections (C24) stay.

## 8. Parallel work

The guide does not claim parallel work (`OUT/inventory-serialization.md`, section 2). It names "a small team" (README:9) and defers concurrency to "several teams" (README:83). The reconciled patch (change 14) resolves this by declaring one step at a time. The author asks for the opposite, so structure has to change here.

What v2.3.1 chains together, and what removes it:

| Dependency | Ref | Removed by |
| --- | --- | --- |
| Every PR edits lines 3-4 and 10-11 of the state file, "What just shipped", "What's next" | state:3-4, state:10-11, state:15-25, template:94 | Slim state file, edited only when a fact changes |
| Every PR adds to one changelog | template:95 | Step note, collected at release |
| `cat VERSION` in the gate, a version per step | template:46-47, 02:10 | Preconditions on the facts the task needs |
| Step N edits step N+1's handoff | 03:64, template:98, handoff:3 | Step note; next task from `main` |
| One "Next action" | state:4 | Plan plus open task files |
| Prompts for a phase written in one session | 01:48 | Task written when its dependencies have merged |

What stays serial, by nature: a real code dependency (the task's preconditions fail until it is merged); two steps that need the same deployment target (PF-2.3; not tested by anyone, no hardware); two steps that both append a decision-log line (a two-line conflict resolved by keeping both; `OUT/inventory-serialization.md` also saw a duplicate id); the human merge.

## 9. Where a patch is enough and where structure must change

| Reconciled change | Under this proposal |
| --- | --- |
| 1 tests | Apply. |
| 2 executable preconditions and PRE-PR | Apply; the `chk` form becomes block 3. |
| 3 linter fails closed | Apply the pattern check. The L1 and L3 pattern fixes move with the rules to `examples/`. |
| 4 scope list verbatim from section 3 | In part: printing the head applies. The heredoc list is superseded: the list is read from the committed task at the base. |
| 5 evidence names the head; rollback carrier | Apply. |
| 6 audit leaves the checklist; reviewers read the prompt | First half superseded (no audit). Second half applies: reviewers read the task file. |
| 7 PR skeleton | In part: the skeleton, without the round summary, moves to `AGENTS.md`; the edits to setup:19-21 fall away with that file. |
| 8 audit verdict and end rule | PR audit superseded. "At most once" applies to the HIGH-tier read of the task. |
| 9 producer contract defined | In part: deleting template:7 applies. The contract definition is superseded (no contract). |
| 10 sizes, tracker routing, decision rows | Apply. |
| 11 evidence corrections | Apply all. |
| 12 reviewers per tier | Apply. |
| 13 counts and test weakening | Counting advice applies. "Never weaken" becomes the protected-path gate for acceptance tests. |
| 14 one step at a time | Replaced. Kept: "after the steps it depends on have merged", the resume line, the lint-before-dispatch line. Not added: "working one step at a time" at README:9. |
| 15 trust rules | Apply. |
| 16 numbers at closure | In part: the move to phase closure and the definitions apply, extended by 5.5. Deleting audit section 6 is absorbed by dropping the template. Not applied: new KPI rows in the state template, since the KPI table leaves the state file. |
| 17 alignments | K27, K31, K58 apply. K26, K29, K32 are superseded by the slim state file and the single failure report in `AGENTS.md`. |

So 7 of the 17 apply as written, wherever their target text ends up (1, 2, 5, 10, 11, 12, 15). The other 10 apply in part, because part of their target is removed (3, 4, 6, 7, 8, 9, 13, 14, 16, 17). None is wholly lost.

## 10. From the playbook

Taken, each because it replaces something (both playbook reports under `OUT/` agree on these):

- IV.3: a required text with no mechanical check and no named reader goes. Used as the reason to drop the agent's verdict, grades and third copy of the dispositions.
- III.3, first bullet: the implementer cannot edit the checks. Implemented by the gate, not by prose.
- 0.7: free on reversible work, the human on irreversible actions. Replaces "Execute them literally".
- IV.2 stopping rule, without its percentages: one round for a read of prose.
- III.2 source 4 and IV.2 boundary: one home per number and per template text.
- 0.4: say what was checked and what was not. This is the content of the step note.

Not taken: the playbook as a session boot text, the two-wave and blind second-round reviews, the five-gate holdout check, the fixed-point rerun, Part I. They add sessions and have no evidence behind them (`OUT/playbook-skeptic.md`, `OUT/playbook-fit.md`).

## 11. Contradictions I checked the proposal for

1. Repairing own slips against the one rule. Consistent: the check was defined in advance and is unchanged; a pass after a repair is a pass of that check.
2. No closed file list against protected checks. Consistent: one list, of what may not change. No second list of exceptions exists. If a project adds standing protected paths (CI configuration, deploy configuration), a task that must change one is an operator action, which is the intended stop.
3. A task that must change an existing test. Consistent: only tests the task names as acceptance are protected. Other test changes show in the diff and the gate output.
4. "State lives in the repository" against a state file that is not edited in every PR. Consistent: the step note is in the repository and in the same PR; the state file holds only what git and the tracker cannot give.
5. "Nothing after merge" (02:13) against collecting the changelog at release. Consistent: the changelog line is written in the PR, inside the step note. Collection is mechanical.
6. Task on `main` before work against tasks written just in time. Consistent: the commit of the task is the last act before dispatch. Two tasks are two new files (P2).
7. Planner corrects a task while the step is open. Consistent: the branch syncs, the gate reads the corrected list (P3).
8. Gate on the PR head against projects without CI. Consistent: the operator runs the same command before the merge. The agent's own run is never the record.
9. No per-step version against evidence tied to a build. Consistent: the commit identifies the build.
10. Stop kinds. No judgment is needed to tell them apart: block 3 runs before any edit and stops; everything in block 4 runs after and may be repaired. This removes the test-or-checkpoint decision of 04:64.
11. Operator-only override (02:23). Unchanged for preconditions and reserved actions.
12. Lint only on recurrence against a size check from day one. The size check is not a lint rule for an imagined class: the overrun was observed (K52).
13. One independent review as the minimum against tiers. The tier can only add.
14. Decision log scope against the "superseding line first" rule (03:74). Unchanged.
15. Dropping the handoff against "a new session starts from one short file and one handoff" (03:5). The sentence itself must change: the start is `AGENTS.md`, the state file and the task file. Listed as unproven.

Not resolved, stated openly: the route of a task file to `main` (open decision 2) and the shared-target case (section 8).

## 12. Unproven: proposals to trial, not rules

No source observed any of these on a project.

| # | Proposal | What would show it |
| --- | --- | --- |
| U1 | Protected paths instead of the closed file list | The April to May process had a scope check and the results came with it (K46); nothing isolates its share. Trial on three LOW steps; count unrelated edits found by reviewers. |
| U2 | Intent tasks at HIGH tier, no finished code in the task | 04:95's own trial, never reported. One HIGH step, with the rollback rehearsed. |
| U3 | Two steps in flight with step notes and the slim state file | Scratch repositories only (P2). One real pair of independent steps. |
| U4 | A fresh session finds where things stand without "Next action" and the handoff | One cold start, timed. |
| U5 | The task file stays small | The adopter's executable check files reached 48,523 to 270,945 B per step (`OUT/metrics-adopter.md` C1). Executable checks alone do not keep a step light. The size check on the task and its named checks is the only control proposed. |
| U6 | Dropping the consolidated audit loses no detection | It was part of the pre-v2 process (examples:42). Nobody measured what it caught. |
| U7 | No separate producer session and no contract | The adopter runs one role per session. Trial with 00:20 as the trigger to add it back. |
| U8 | Non-step PRs per step PR as the process-weight number | Computable (17:9). Its value as a signal is untested. |
| U9 | That v3 is faster | Not measured by anyone. Days per step and operator time per step on the trial steps, against the previous six. |

## 13. Decisions only the author can take

1. Must v3 support two steps in flight? If not, reconciled change 14 is the smaller edit and sections 5.3, 5.4 and 8 are optional.
2. How does a task file reach `main` before work starts: an operator commit, a planning PR, or the first commit of the step branch (then the gate needs `--base`)? v2.3.1 leaves the route unsaid (K25, C5).
3. Is the per-step version bump part of the method or a practice of the source project?
4. Is code in the prompt removed now for HIGH steps, or kept as an option until U2 has run?
5. Which reviewer counts per tier does the source project use now, and should the method text print any number?
6. How many repairs before a result check becomes a stop? The adopter uses one.

## 14. Reviewer suggestions v3 should refuse

1. The playbook as a boot constitution, with its two-wave, blind and holdout passes: more sessions, no evidence, a second rulebook.
2. A glossary, a rule register and an artifact table (Claude-2 R5, R8, R9): three new documents. With four artifacts per step the terms they untangle are gone.
3. Templates for a producer contract, a session log and a full `AGENTS.md` (Neon, Carbon GT-4.3a): about 200 lines of placeholders for files this proposal removes or keeps to one block.
4. Per-workstream state files, a rebase rule, target locks (PDF, Neon, Carbon rec 6): machinery for conflicts that go away when no PR edits a shared line.
5. A diff-size or directory budget (Carbon rec 8) and candidate lint rules L8 to L10: gates for classes that have not recurred (`lint-rules-starter.md:34`).
6. Ambiguity probes of 120 answers and a standing seeded-defect drill (Claude-2 L2, L3) as process steps. The drill's seven seeds are worth adding once as cases in `tests/run-tests.sh`; that is a test, not a step.

## 15. Limits

- One angle, one author, no trial. Every structural item is in section 12.
- I did not read the adopter beyond the lines in probes A1 and A2 and the `OUT/` reports, and I did not investigate why its prompts and check files grew.
- Counts of documents, blocks, constraints and obstructive lines are taken from the inventories under `OUT/`.
- The prototype of the gate mode is 33 lines in scratch, tested on three toy repositories. It is evidence that the mode is feasible, not that it is right for a project.
- Squash merges, CI and a tracker are assumed available, as the guide assumes them (01:35, 01:78, 04:93).
