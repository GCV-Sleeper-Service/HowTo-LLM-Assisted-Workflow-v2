# Amendment critic, reality lens: A1 to A9 against what the source project did

Date: 2026-12-24. Read-only. Nothing was changed in the guide, the audit folder or the adopter repository.

## 0. Sources and limits

- GUIDE = `/home/user/HowTo-LLM-Assisted-Workflow-v2` at `450c446`.
- ADOPTER = `/home/user/ESP32-GW-multi-sensor` at `4f7384f`. Adoption commit `8062726` (2026-11-14).
- Proposal under test: `AUDITS/2026-12-24_v3-direction.md` plus the nine draft amendments A1 to A9 as given in the task.
- Evidence reports of this round, read in the parts cited: `/home/user/audit-work/out2/checks-anatomy.md`, `/home/user/audit-work/out2/adopter-deviations.md`, `/home/user/audit-work/out2/statements.md`, and `AUDITS/2026-12-24_working-papers/metrics-adopter.md`. A figure taken from one of them is cited to it and was not recomputed unless section 1 says so.
- Not read: the private planning repository, other branches, GitHub issues and review comments.
- Every remedy in A1 to A9 is untested. Where I write "would have", it is a reading of the project's record, not a result. Opinion is labelled.

## 1. Checks I ran myself (all read-only, in ADOPTER unless stated)

| # | Question | Command | Result |
|---|---|---|---|
| C1 | Which risk tier did each of the nine code steps have? | line 6 of each `prompts/phase7/v7.7.*-agent-prompt-gpt-codex.md`; `Docs/development-process-guide.md:209-211` | LOW: v7.7.1.2, v7.7.1.5. MEDIUM: v7.7.1.3, v7.7.2.1, v7.7.2.3, v7.7.3.1, v7.7.3.2. HIGH: v7.7.1.4, v7.7.2.2. (v7.7.3.2's header line did not match my pattern; its tier is from the process guide table and PLAN-119.) |
| C2 | What does the tier bind? | `Docs/development-process-guide.md`, section 3 | "The tier sets the producer-side audit and the prompt style." Nothing there binds the size of the check file. |
| C3 | What does the project count as a "checkpoint save"? | `grep -n 'Checkpoint saves'` in the nine `v7.7.*-PR*-consolidated-audit-and-lessons.md` | Values 1, 2, 0, 1, 1, 0, 1, 1, 2 (9 in all). Matched by description with the 15 events of checks-anatomy 5.1: four are events classed there as a wrong check, gate value, prompt or supplied test (v7.7.1.2 "Gate stopped on the stale May C3 baseline", record line 65; v7.7.2.1 line 100; both of v7.7.3.2, line 82), three are product or agent-edit errors, two are other. |
| C4 | Does the project record defects found after a merge? | `grep -n -i 'escaped'` in the nine records, the process guide, the contract, the planner page, `CURRENT-STATE.md` | Two per-step rows exist: "Defects that escaped the prompt gates into agent execution" and "Defects that escaped to devices". Both count defects found while the PR was open. I found no count of defects found after merge. The KPI table of `CURRENT-STATE.md:264-272` holds pre-adoption phases only and reads "not recorded" for the session ratio. |
| C5 | Are operator hours recorded? | `Docs/decisions/decision-log.md:166` (PLAN-123) | From 2026-12-21 each producer session records "the wall and active hours" and token counts. That is the planning session's time. The plan of record counts "planning N, operator M" in sessions. No operator hours for the nine steps. |
| C6 | Which files does every code step rewrite? | `git show --name-only --format=` on the nine merge commits, `sort | uniq -c` | 23 files are in 9 of 9: `VERSION`, `CURRENT-STATE.md`, `Docs/changelog.md`, `Docs/decisions/decision-log.md`, `Docs/plan-of-record.md`, the generated `dashboard/dashboard.h`, `dashboard.html`, `dashboard.js`, `sensor_history_multi.h`, `src/gateway_manifest.h`, `dashboard/core/app-shell.js`, `firmware/core/config.h`, `firmware/core/data-model.h`, one board YAML, `scripts/render_sensor_config.py` and 8 files under `tests/fixtures/`. `Docs/plan-of-record.md:177`: "`dashboard/dashboard.h` is in the regenerated outputs of every code prompt that bumps the version, because the version is in the dashboard". |
| C7 | Did the model change during the period? | `Docs/decisions/decision-log.md:154` (PLAN-111) | Yes, inside one step: "GPT-6.2 Sol, effort Medium, from the dispatch to the assessment of the inline round, and GPT-6.3 Astra, effort Light, from the assessment of reviews A and C to the merge, because GPT-6.2 Sol was at capacity". |
| C8 | What did the project's own "remove text" PR do? | `git show --numstat 7d3ee4b` (R8r, PR #252); `wc -l -w`, `git cat-file -s` on the five method files at `a17ea31` and `7d3ee4b` | The record (`prompts/handoff/phase7/method-return-2026-12-08.md:8-9`): "It only removes text or turns text into checks" and the five method files "must lose more lines than they gain, and more words". Measured: lines 1,079 to 1,071, words 16,802 to 16,799 (`wc -w`), bytes 107,270 to 106,905. The same PR added an 847-line check file, a 237-line prompt, a 188-line review file, 292 lines of records and 11 decision-log lines. The same record says the decision log, plan of record and state file "are records, not rules, and are not counted". |
| C9 | Size of the four binding files around that PR | `git cat-file -s` at `a17ea31`, `7d3ee4b`, `4f7384f` | 85,782, then 87,049, then 94,199 bytes. Contract rules 59, 59, 62. Decision log 67,272, then 70,426, then 128,003 bytes. |
| C10 | Did the project consider a shared check script? | `method-return-2026-12-08.md:38` | "Not changed, on purpose (master plan §7): ... new test frameworks; a shared check script in this repository; the HowTo, whose candidates are decided at R17." |
| C11 | Why did the audit loop not end? | `method-return-2026-12-08.md:7` | "its audit loop had no exit: each GPT Astra round found new HIGH findings, and dispatch needed none open (PLAN-037; ...)". Process guide lines 210-211 still read "a further one when a round or an external audit finds a new HIGH or MEDIUM". |
| C12 | Provenance marks in the project's records | `grep -o -i unverified`, `grep -o 'PLAN-[0-9]\+'` | "unverified": 0 in the decision log, 0 in the state file, 0 in the nine session logs, 2 in the process guide. PLAN ids cited: 366 times in the decision log, 148 in the state file, 87 in the process guide, 66 in the contract. |
| C13 | Does the guide name a place for feedback from adopters? | `grep -rn -i 'feedback\|open an issue\|contribut\|adopter\|deviat' --include=*.md` in GUIDE | One hit, `06-review-verify-close.md:40`, about the per-step score. No channel for adopters. |
| C14 | Does the guide already have a recurrence rule? | `GUIDE/templates/lint-rules-starter.md:34` | "A rule is added when its defect class has recurred, not when it can be imagined". It is written for lint rules. |
| C15 | Existing standing checks in the project | `ls .github/workflows`; `wc -l scripts/preflight.sh`; `grep -c` in `v7.7.3.2-checks.sh` | Five workflows; `scripts/preflight.sh` 837 lines; the v7.7.3.2 check file calls preflight on 6 lines, `esphome compile` on 2, Playwright on 8. |
| C16 | Interface between dashboard and firmware | `ls tests/mock-server tests/host` | `tests/mock-server/server.js` and `t16_mock_grammar.js`; `tests/host/t16_import_grammar.cpp`. Files seen by name only, not read. |

Derived by me from two tables: check lines per changed code line by tier (ratios from checks-anatomy section 2, tiers from C1): LOW 2.62 and 34.60; MEDIUM 4.47, 3.61, 4.05, 1.09, 6.17; HIGH 2.15 and 1.29. The two HIGH steps have two of the three lowest ratios, and the highest ratio is a LOW step.

## 2. What the record says about rules of this kind

Three patterns recur, and they matter for every amendment that is a cap, a budget or a closure review. All three are facts of the record; the reading that they would repeat is my opinion.

1. A cap is answered with a recorded exception. The freeze (guide 05:62, PLAN-012) was adopted on day one; 72 process rows followed and 18 rows call themselves "an exception to PLAN-012" (adopter-deviations sections 3.1 and 4). The session budget of 2026-12-08 (PLAN-057) was set aside for R10, R11, R12 and R14 by 2026-12-16 (adopter-deviations section 2).
2. A size check is met at the margin and the growth moves to a file that is not counted. R8r met "lose more lines than they gain, and more words" by 8 lines and 3 words, and added 1,564 lines of new process files in the same PR; rules then went on growing in the decision log, which the check did not count (C8, C9).
3. Reviews tied to phase closure have not run. Phase 7 has not closed in the 37.75 days since adoption (R17 is not merged; adopter-deviations 3.2). The project's own reality check (PLAN-062) and the guide candidates ("decided at R17", C10) are waiting. In the same time the log gained 74 process rows.

## 3. The amendments

Each entry: what the record shows, whether the amendment would have changed it, how it could be met on paper, whether the project already had the practice, and data the project lacks.

### A1 Trust rule, reworded

- Observation behind it: yes for the problem. Check files exceeded the code in 9 of 9 steps (checks-anatomy section 2).
- Already practised: in part. The project had "how much checking follows the cost of a mistake" as tiers from day one (PLAN-017). It did not limit the checks: the tier binds audits and prompt style only (C2), and check lines per code line were highest on a LOW step and lowest on the two HIGH steps (section 1, derived).
- Would it have helped: seven of nine steps were LOW or MEDIUM (C1). If "the project's existing checks are enough" had been read literally, those seven would have had no check file. That is the largest effect any of the nine amendments could have had on this record.
- How it could be met on paper: "what cannot be undone" is open on a device that holds data. The project's own HIGH reasons are a board that will not start "until it is flashed over USB" (v7.7.1.4 header) and a migration that erases keys (v7.7.2.2 header). Any step that flashes a production board could be argued into the second sentence. "The project's existing checks" is also open: the project's existing rules require a check file for every prompt (PLAN-031), so a project that keeps that rule complies.
- Data it asks for: none.
- Conflict: kernel statement 1 of the v3 direction and block 4 of the task ("acceptance checks as commands") ask for advance checks on every step.
- Smallest change: say that the action that cannot be undone is named in the task, that the advance check covers that action only, and that no per-step check script is written for work a revert undoes.

### A2 Grounding rule

- Observation behind it: yes for sentences 2 and 3. Three of the fifteen execution stops were stale values carried in a prompt, a check or the state file (events 1, 6 and 14 of checks-anatomy 5.1). Event 1 is instructive: the check did look its value up at run time, but in `CURRENT-STATE.md`, which held a May value. So "looked up at the time of use" helps only if the lookup goes to the code or the running system, not to another document.
- Sentence 1 has an observation against it as written. The project cites almost everything (C12: 366 PLAN ids in the log) and never marks anything unverified (0 in the log, state file and session logs). A cited source did not prevent a wrong explanation: PLAN-049 (3) gave PR #247, commit `2d247a8`, as the cause of its rule, and PLAN-078 corrected the cause two weeks later (`decision-log.md:91`, `:121`); the rule stayed.
- How it could be met on paper: by adding a reference to every sentence. That makes documents longer, which works against sentence 3.
- Already practised: the guide has it (02:92, 04:80-87) and the adopter's instruction file has "confirm what is happening with one diagnostic command before explaining why". The check files went the other way from 04:87, "Fewer facts are better than more checks" (adopter-deviations 3.2).
- Smallest change: keep sentences 2 and 3, and say "from the code or the running system". Narrow sentence 1 to statements that something is built on (a precondition, a gate value, the cause given for a new rule) and ask for the command and its output there, not for a reference.

### A3 Check economy

- Observation behind it: the strongest of the nine. 20,295 check lines to 8,681 code lines; 7 of 15 stops were wrong checks with correct code; all 8 HIGH and MEDIUM findings of one pre-dispatch audit were about check blocks (checks-anatomy sections 2, 5.1, 5.3).
- (a) "reviewed like code". The project already reviews its checks far more than its code: 518 block tests and 46 broken variants for one file, in the planning repository (checks-anatomy 1.4). That review is part of the loop, not the cure. In PR review no finding named a check block (checks-anatomy 5.2), and under the v3 direction the task and its checks are on `main` before the branch, so they are not in the step's diff at all. Opinion: (a) reads as a licence to audit checks. I would delete it.
- (b) Observation supports it. The project has standing checks (C15). Durable tests came late: 8,462 lines of host tests for six steps exist only as fenced text in prompts; `tests/host/` appeared in the ninth step with no CI job (checks-anatomy section 6).
- (c) The budget would have fired on every one of the nine steps. Given pattern 1 of section 2, the likely answer is an exception row. It can also be met by moving text: host tests rode inside prompts, the tests of the checks sat in another repository, and generated files (up to +4,174 lines in one step, metrics-adopter C2) could be counted as "the change". A larger step buys a larger budget, and steps already grew about sixfold (metrics-adopter B3). "The project sets the number" contradicts "smaller than the change" and is the exit.
- (d) changes nothing where every step gets a new one-use file. In this project there is no gate script that "runs again in every step": each file is a fresh copy with 34 % to 55 % carried lines and no shared library (checks-anatomy section 3). The project declined a shared check script on 2026-12-08 (C10).
- Data it asks for: none beyond git.
- Smallest change: delete (a). In (c) measure all text written for the step outside the product and its test suite (task, checks, audits) against non-generated lines changed, with a default in the method that a project changes only by a recorded deviation. Reword (d) as "a step gets no gate script of its own; gates are shared files in the project and are tested there".

### A4 Stopping rules

- Observation behind it: yes for the first sentence. R8 took six producer sessions and four external rounds (C11); producer audits reached 907 KB (metrics-adopter C1).
- Already practised, and it did not hold: the freeze rule, the three-round cap (PLAN-048) and the session budget (PLAN-057) are all stopping rules, and each was set aside by a decision row (section 2, pattern 1).
- Why they did not hold: the project says it itself. Each round found new HIGH findings "and dispatch needed none open" (C11). A cap on reads with no rule for what happens to their findings is not an exit. The process guide still asks for "a further one when a round or an external audit finds a new HIGH or MEDIUM".
- How it could be met on paper: by giving the next pass another name. The project has at least five: internal round, external audit, rehearsal, pre-dispatch gate, day-of-dispatch gate (adopter-deviations 3.3).
- "Review findings are assessed once": I found no observation of findings being assessed twice. Not checked beyond the reports.
- "An audit is not audited": weak observation only (an internal round before each external audit, PLAN-040). It is the guide's own freeze wording.
- Conflict: the v3 direction's high tier allows "one re-read at most".
- Smallest change: add the exit ("findings of the read are fixed or declined by the operator; the fix is not read again; execution finds the rest"), count every pass before the run whatever its name, and drop the second sentence.

### A5 Good enough

- Observation behind it: mixed. "Defects found later are fixed by a new step" is practised: R16b (PR #321) fixed four issues after R16. It carried a 1,610-line check file for 225 changed code lines (checks-anatomy section 2), so the practice alone did not make it lean.
- "No high finding is open" is the clause the project names as the cause of its loop (C11). Severity is set by the finder. In the v7.7.3.2 producer audit the four HIGH findings were all about blocks of the check file (checks-anatomy 5.3), and that was after PLAN-058 had limited HIGH to what "can affect the step's behaviour, data, acceptance evidence, deployment or rollback". The words "acceptance evidence" let findings about checks stay HIGH.
- Data it asks for and the project lacks: escaped defects by severity. The project's two "escaped" rows count defects found while the PR was open (C4). A count of defects found after merge does not exist in the files I read.
- "Adds a check only when a class recurs": the guide has this for lint rules (C14). The project added process rules after single incidents: the check file after one hand-typed gate (PLAN-031, `tooling-2026-11-16.md:143`), the at-mention rule after one push whose cause was later corrected, eleven contract clauses after one step (PLAN-101). So the rule existed and was not applied to process rules.
- Smallest change: define high by consequence in the product (lost data, a security hole, an action that cannot be undone, a broken build) and state that a finding about a check, a record or a document is never high. Move the recurrence sentence to A6, where it is stated again.

### A6 Gates earn their keep

- Observation behind it: yes for the problem (7 of 15 stops were wrong checks; process rules only grew).
- It would not have fired. It runs at phase closure, and there has been none in 37.75 days and nine steps (section 2, pattern 3). The project already has the same review on paper (process guide item 8, PLAN-062: "what each check caught and what escaped"); it has not run.
- "Failed for a real reason" is judged by the project. Its own count of "checkpoint saves" includes four stops where the check or the prompt was wrong and the code was right (C3). On that count every one of those checks has earned its keep.
- Data: a per-check failure history does not exist. The stops are prose in session logs; 420 stop conditions sit in a one-use file (checks-anatomy 1.4). The question can be answered only for standing checks (CI jobs, preflight, lint, scope gate), whose run history is on the platform. I did not query it.
- "Removing one needs only silence" would remove exactly the checks A1 keeps: a guard before an action that cannot be undone is silent when it works.
- Smallest change: trigger on the event. A check that stops correct work is fixed once and removed on the second false stop. Ask the silence question every N merged steps, N set by the project. Exempt guards of actions that cannot be undone.

### A7 Parallel by component

- No observation of the remedy. No two code-step PRs were open at the same time (created and merged times in metrics-adopter B1), bundles are produced one after another by rule (PLAN-044, PLAN-066), and the v3 direction says its own probes ran in scratch repositories.
- The record shows what would block it here, and it is not the code paths. Six of nine steps were firmware only (dashboard source +1/-1, metrics-adopter C2), so their path lists would not overlap with a dashboard step. But every step rewrote the same 23 files (C6): `VERSION`, five generated outputs, four documents, eight fixture files and five source files. In the one step I opened (`a17ea31`, `git show -U0`), the change in `dashboard/core/app-shell.js`, `firmware/core/config.h`, the board YAML, `scripts/render_sensor_config.py` and `tests/fixtures/manifest.json` includes the version string in each. And every step used the same boards.
- An "interface file" exists in a small form (the mock server and a grammar test, C16). Review findings on the last two steps name the mock: its parser (v7.7.3.1), its decoder and the fixture folder it serves (v7.7.3.2) (checks-anatomy 5.2 and 5.1 event 15). Opinion: a file alone is not enough; both sides need a test against it.
- How it could be met on paper: name one component that covers the repository, or list every shared file as the interface.
- Smallest change: add the precondition that no step commits a file every step would rewrite (version, generated outputs, state documents): they are produced at closure or by CI. Say "an interface file that both sides test against". Label it proposed until trial 1 has run.

### A8 Feedback from adopting projects

Is the decision log already a usable record of deviations? Not as it stands; as a source, yes.

- Not usable as a record: 8 of 117 rows name the guide and one calls itself an exception to it (adopter-deviations section 4). Rows have a median of 704 bytes and a maximum of 9,732; 63 amend or supersede others. The project's guide still says "On a question of method the HowTo wins" (`Docs/development-process-guide.md:5`), so a row that departs from the guide has no status. What the log does mark is exceptions to the project's own freeze.
- Usable as a source: one reader extracted six relaxed guide rules, about twenty additions and the list of rules with no sign of use in one pass (adopter-deviations section 3). The content was there. What was missing is a mark, a time and a place.
- A8 as drafted would have missed most of it. It asks for "each deviation from the method ... the rule, what it does instead". By the one-rater classification, 27 process rows add a control the guide does not have and 6 relax a guide rule. An addition replaces no rule, so it is not a deviation in A8's words. The additions are what grew.
- Timing: "at closure" and "at each release of the guide". No closure has happened, the guide's last release is 2026-09 (metrics-adopter A1), and the project holds its candidates for the guide until R17 in a private repository (C10). The guide names no place to send anything (C13).
- The five numbers. Steps merged and days per step: from git and the platform, yes. Bytes of task and checks per changed line: yes, for files that are in the repository; the tests of the check files are in the planning repository. Stops by kind: not from git or the platform; the stops are prose in session logs and the kind needs a reader. Escaped defects: not recorded (C4). Operator hours: not recorded for the nine steps (C5). So two of five are mechanical, one is partial and two do not exist. With hours the list has six entries, not five.
- "One line" is not a size. The decision log's header also says "One-line index" (adopter-deviations 3.1).
- Smallest form that would have reached the guide [opinion]: the row the project already writes, with a fixed mark that `grep` finds (the guide's section, then "instead:" or "added:"), a byte limit on the row, and the same line posted to the guide's issue tracker on the day of the decision. For that, the guide must name the tracker and say that a project row overrides the guide.
- Smallest change to A8: record at the time of the decision; cover additions as well as replacements; send then, not at closure; keep the three numbers git gives and take stops and escapes only where a project already counts them.

### A9 Capability-dependent statements

- Observation behind the problem: the statement audit marks 13 of 45 statements as capability dependent and 9 of those as "drop" or "make conditional" (statements.md section 5).
- Labels already exist and did not prevent wrong attribution. The README separates "observed on the source project" from "recommended default" (README.md:14), and the figures labelled observed predate v2 (K46 to K48 of the reconciliation, as cited in statements.md S26).
- No observation supports "re-tested when a project changes model". The project changed model inside one step because one was at capacity (C7); a duty to re-test would have been skipped or would have stopped the step. The one trial the guide asked for (04:95) was not reported (v3 direction section 11).
- How it could be met on paper: every rule gets "observed, 2026" and nothing else changes.
- Conflict: A9 gives a kernel of three rules; the v3 direction has eight, and two of the eight (2 and 5) describe what an agent may do, which depends on capability.
- Smallest change: delete capability claims where the statement audit already says drop (S05, S09, S10, S12); keep date and model on the few that remain; replace "re-tested" with "a project may set it aside by a recorded deviation"; settle one kernel.

## 4. Which amendments have no observation behind them

- A7: none for the remedy. The serial state is observed; parallel work was never tried on the project.
- A9: none for the re-test duty; the labelling duty has an observation against it.
- A4, second sentence ("review findings are assessed once"): none found.
- A5, last sentence, and A8's "escaped defects" and "operator hours": they ask for data the project did not record.
- A1 to A6 and A8 each rest on an observed problem. None of their remedies has run.

## 5. Contradictions

1. A1 ("Checks written in advance are for what cannot be undone") against kernel statement 1 and task block 4 of the v3 direction (advance checks on every step) and against A5 ("done when its acceptance checks pass").
2. A3(c) "the checks written for a step are smaller than the change" against the same clause's "The project sets the number".
3. A3(a) "reviewed like code" against A4 ("one independent read at most", "An audit is not audited") and against the v3 step, where the checks are on `main` before the branch and so are not in the reviewed diff.
4. A4 "one independent read at most" against the v3 direction, high tier: "one independent read of the task before dispatch, with one re-read at most".
5. A6 "removing one needs only silence" against A1, which keeps advance checks for what cannot be undone; such checks are silent when they work.
6. A5 and A6 "adds a check only when a class recurs" against A3(b) "A check worth keeping is added to the test suite in the same change" and against per-task acceptance checks.
7. A9's kernel of three capability-free rules against the eight kernel statements of the v3 direction, two of which state what an agent may do.
8. A8 "at most five numbers from git and the platform" against its own list (six with hours; stops by kind and escaped defects are not in git or the platform) and against section 12 of the v3 direction, which refuses "new KPI rows".

Also noted: section 12 of the v3 direction refuses "diff-size budgets", and A3(c) is a budget measured against the size of the diff. A2 asks for a source on each statement and for documents with as few facts as possible; the first adds text to every document the second wants short.

## 6. What the four requirements ask for and A1 to A9 plus the v3 direction still do not cover

1. A bound on the task text. A3 budgets checks only. Agent prompts ran 86 to 1,169 bytes per changed code line (checks-anatomy section 2), and the 907 KB audit belongs to a 244 KB prompt (metrics-adopter C1). A8 measures the size; nothing acts on it.
2. A brake on rules the adopting project adds. Kernel statement 8 binds the method's text. The growth was the project's: 74 process rows, binding files from 31,236 to 94,199 bytes (adopter-deviations 5.1), and its one net-removal check passed by 8 lines (C8).
3. A feedback trigger inside a phase, and a named place. Everything in A6 and A8 waits for a closure or a guide release; neither happened in 37.75 days. The guide names no channel (C13) and the precedence line makes a deviation a breach.
4. A measure of operator time, or a stated stand-in. Requirements 2 and 3 are about speed. No operator hours exist for the nine steps (C5), A8 makes them optional, and the v3 direction records them only inside trial 1.
5. A light path for changes that are not code. 17 non-code PRs to 9 code steps (metrics-adopter B1); 14 of the 23 check files (13,153 lines) belong to documentation, tooling and script PRs (checks-anatomy section 2). The v3 direction says an urgent fix "runs as a standard step" and is silent on documentation and process changes.
6. What an unverified statement may be used for. A2 allows the mark and gives it no consequence, and nothing asks that the cause of an incident is confirmed before a rule is made from it (PLAN-049 corrected by PLAN-078). That is requirement 1's "good enough" for facts.

## 7. Not established

- Whether any of the nine amendments would change the outcome. No trial has run.
- Operator time, on any step.
- Defects found after merge. The issue tracker may hold them; it was not read.
- The classification of the 15 stops and of the 117 rows is one rater's (the two evidence reports say so). My matching of "checkpoint saves" to those stops (C3) is by description.
- Whether `tests/mock-server/t16_mock_grammar.js` and `tests/host/t16_import_grammar.cpp` test the same interface. Seen by name only.
- CI run history on the platform, which would answer A6 for standing checks. Not queried.
