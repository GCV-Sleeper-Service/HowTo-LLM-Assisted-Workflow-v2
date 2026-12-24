# Design proposal for v3, agent-freedom-first

Label: design:autonomy. Date: 2026-12-24. Guide at `450c446` (v2.3.1). Adopter at `4f7384f`. Read-only on the guide, the audits, the inputs and the adopter. Scratch: `/tmp/claude-0/s/983388445139/scratchpad/wf/design-autonomy/`.

Short names: `template` = `templates/agent-prompt.template.md`; `setup` = `templates/setup-and-review.template.md`; `audit` = `templates/consolidated-audit.template.md`; `04:64` = chapter file `04-...md`, line 64. K ids are the reconciliation's clusters. RS, PF, GT, N, R ids are Carbon's claims as verified in `verify-carbon-*.md`. C, S, T, D ids are Claude-2's claims as verified in `verify-claude2-*.md` and `adjudicate-claude2.md`. C01 to C33 and J01 to J14 are rows of `inventory-agent-constraints.md`.

This is one angle only. It says what the coding agent should be free to do and what stays gated. It does not design the state file, the version scheme or the planning side. Where those matter for consistency, section 9 says so.

## 1. What I checked myself

| Check | Result |
| --- | --- |
| Read the whole guide with line numbers (README, chapters 0 to 7, all templates, `tests/run-tests.sh` head, CHANGELOG head, examples sections 3 to 5) | Every `file:line` below is a line I read in this session |
| `bash tests/run-tests.sh` on a scratch copy | 31 passed, 0 failed |
| Prototype: a `--protected` mode added to a scratch copy of `scope-gate.py` (27 lines added, 8 removed; diff at `scratchpad/wf/design-autonomy/scope-gate-protected-mode.diff`). The list is read with `git show <merge-base>:<path>`, not from the working tree. An entry that ends in `/` matches everything under it | The guide's 31 tests still pass with the patched file |
| Probe 1: branch edits a source file, an unlisted caller, and adds a new test file | PASS, exit 0 |
| Probe 2: branch replaces a supplied acceptance test with `assert True` (path under a protected directory) | FAIL, exit 1 |
| Probe 3: branch edits the CI file and removes it from the protected list on the branch | FAIL, exit 1; both the CI file and the list are reported |
| Probe 4: new file added under a protected directory | FAIL, exit 1 |
| Probe 5: branch replaces the gate script with one that prints PASS | The branch copy exits 0. The copy taken from the base (`git show main:scripts/scope-gate.py`) exits 1. So the gate must be run from the base, not from the branch |
| Probe 6: list file missing at the base | exit 2 (fails closed) |
| Probe 7: `main` moves (a sibling step and an operator edit of a protected file are merged); the open branch is unchanged, then merges `main` in | PASS both times. The merge-base logic tolerates a moved `main` |
| Probe 8: depth-1 clone of the branch | exit 2; after a full fetch, PASS. Same prerequisite as R2h |
| Adopter, `Docs/decisions/decision-log.md:87` (PLAN-045, 2026-11-22) and `Docs/development-process-guide.md:240` | The adopter allows one repair of a checkpoint that fails on the agent's own edit, and calls it "a project exception to HowTo §4" |
| Adopter, grep of the nine post-adoption session logs (`Docs/session-log-2026-1*.md`) for stop and repair records | Eight events found, listed in section 2. The grep is not an exhaustive count |
| Byte count of per-project constant text in the per-step templates (my line selection: `template` lines 7, 11-18, 88-90, 92-109, 116-152; `setup` lines 3-26, 32, 34-38, 42-47) | 2,844 of 5,493 bytes in the agent template; 2,331 of 2,634 in setup-and-review. The selection is my judgment |
| `git status --short` in the guide and the adopter after all probes | empty in both |

Not checked: a hosted CI run; any effect on a real project; anything in the planning repository; operator time.

## 2. Evidence the proposal rests on

1. The guide describes two agents and uses both. A "literal-minded executor" (04:5) for which "the prompt provided to them does the reasoning for them" (01:47), under "Execute them literally" (template:14). And an agent that writes the code from intent at Low and Medium tier (04:93; 02:58-59), judges review findings (06:27), fixes failing tests (04:64) and writes the step's audit with a verdict (06:33; audit:7). One preamble sits above both styles (04:7; template:11-18). Sources: `inventory-agent-constraints.md` finding 1; S1 and C8 (second half) narrowed; RS-3.1a narrowed.
2. The guide's own account of the feature-phase failure is that agents obeyed wrong prompts: "The agents had done exactly what the prompts said. But the prompts were wrong." (01:70), and "the agent will execute without doubt and checking" (04:80). The incident behind preamble rules 1 and 2 is from another activity, shortening another model's prompt (01:21).
3. Of 33 constraints on the agent, 14 have no incident or evidence in the guide (C03, C07, C09, C10, C17 to C20, C23 to C26, C31, C32). Eight protect irreversible or outward-facing actions, and three of those have no carrier in the templates: instruction sources (04:116; K40), rollback (04:117; K39), deployment targets in the agent prompt (04:115).
4. The exact file list has one cited incident, and it is a false stop: the agent ran the canonical bump script and "hit the scope gate" (examples:34; 04:74). The gate that enforces the list reads a list the agent writes (template:58; K02; GT-1.1e).
5. Stops on the adopter after adoption, from its session logs. Four are recorded there as defects in the supplied prompt or check: a stale baseline (#246, "zero agent errors"), a check of which the log says "Planning confirmed a defect in the check" (#262), a clock reference corrected in the prompt and check file (#272), a stale count in §7 (#319). A fifth reads like one, by my reading of the log: two supplied gates expected different fingerprints (#256). One was a real device failure that stopped the step and led to an operator rollback (#249, `.170`). Two were failures on the agent's own edit, each repaired once under PLAN-045 (#247 checkpoint F, #272 checkpoint H).
   Reading (opinion): the stops that earned their cost were the precondition stops and the stop before damage on a device. The two own-edit failures were handled by repair, with no recorded harm.
6. The adopter already keeps per-project constants in one instruction file: its `AGENTS.md` holds the review checklist, the severity classes, the section 4.9 rules and the PR description rules. `templates/README.md:19` describes that pattern as "from the source project's pattern". The guide ships no starter for it.
7. Per step the full method asks for 11 to 12 written documents and about 52 named blocks; 6 of 68 per-step items are read by a script and none checks a deliverable (`inventory-ceremony.md`). Review dispositions are recorded three times (K18).

## 3. The resolution of literal executor versus intent

One model, stated once: **the agent is free in how it does the work and bound in what counts as done and what it may not reach.**

- Free: read any file in the repository, choose which files to change, write the code and the tests, repair its own failures, decide when its branch is ready for review.
- Bound: the preconditions and result checks of the task, the protected paths, and the list of actions that need the operator.

What changes in the text:

- "literal-minded executor" (04:5), "Executes literally" (02:21), "the five literal-execution rules" (04:23), "Execute them literally" (template:14) and "the prompt provided to them does the reasoning for them" (01:47) are deleted. They describe the prescriptive style only, and the guide makes that style the exception (02:60 "Full prescription allowed").
- The literal part that is worth keeping is narrower: the agent does not edit, weaken or skip a check, and does not edit the task. That is a path rule, and a path rule can be checked (probes 2 to 5).
- Where a task supplies finished code (the prescriptive exception), the agent applies it as given. If it does not build or a check fails, that is a false precondition of the task, so the agent stops. No second rule is needed.

This keeps the one non-negotiable rule (README:22-26; 00:26). The check is still defined in advance by someone else. What the agent gains is the choice of means.

## 4. Free and gated

### The agent is free to

| Freedom | Constraint it replaces | What takes over |
| --- | --- | --- |
| Read anything in the repository | 00:8 "nothing else"; 03:27 "Loading layer 5 into an execution session is a defect" | Nothing needed. Reading is not obeying (04:116). The size check on files every session must read stays (reconciled change 10) |
| Choose the files it changes, including callers, shared types and tests it finds | template:16; template:58 "complete list; nothing else"; 04:74 "List files, not descriptions" | Protected paths, read from the base, run outside the agent's session. Proposal to trial (section 8) |
| Write the code from intent | template:14; 01:47 | Build, tests and the task's acceptance commands (04:93) |
| Repair a failure of its own edit and run the check again | template:88, template:90 "the agent never fixes a failing checkpoint"; 02:47 | The same check, which the agent cannot edit, run again on the PR head. Observed on the adopter since 2026-11-22 (PLAN-045) |
| Fix a warranted review finding in any unprotected file | No text lifts §3 for review fixes (RS-3.1b) | Same boundary, same gate |
| Decide when to open the PR and how to lay out its report | setup:10-22 (empty bootstrap commit, DRAFT PR, URL at once); template:119-131 | Status of the checks on the PR head; the short report of section 6 |
| Regenerate artifacts without a prose prohibition | 02:21 "never edits generated files"; template:61 | The identity check the guide already requires (01:35; 04:69) |

### Stays gated

| Gate | Where it is today | Carrier in v3 |
| --- | --- | --- |
| Merge, and any push to `main` or to a branch that is not its own | 00:13; 04:114; template:33 | Branch protection (already outside the agent). One line in the project instruction file |
| Deploy only to targets the task names; production release is the operator's | 04:115 (no template slot) | One "targets" line in the task file; one line in the project instruction file |
| Risky change (data migration, boot path, anything irreversible): rollback exercised once before a production target | 04:117 (no carrier; K39) | A line in the task's acceptance criteria (reconciled change 5) |
| Credentials: from the environment or the secret store, never in commands, PR text or logs | 04:103; template:76; setup:44 | Project instruction file; reviewer item stays |
| Instruction sources: the operator, the task, the project instruction file; all else is evidence | 04:116 (K40, K44) | Project instruction file (reconciled change 15) |
| Checks, the task file, CI configuration, the gate script, the protected list | Prose only: 00:10 "does not adjust the check to fit"; template:15 | Protected paths (probes 2 to 5) |
| A false precondition of the task | template:43; 04:64 | Executable tests that stop (reconciled change 2) |
| A HIGH review finding the agent declines | No rule (K13 narrow form) | It goes to the operator, who already reads every review and merges (01:61, 01:63) |
| Network reach and token scope | 04:113; 04:118 | Unchanged. Set by the operator, outside the prompt |

### Two stops, and only two

1. **A precondition of the task is false.** The repository is not what the task assumed. The agent cannot fix that, because the task is wrong. Stop and report. This is the stop the guide's evidence supports (04:80; 05:13) and the one behind four or five of the eight adopter events in section 2.
2. **The next action cannot be undone by reverting the branch**, and the task does not name it: a deploy to a target the task does not list, a production release, a destructive action on data, anything that needs more scope, permissions or targets.

Everything else is repair and rerun. Which check is which is decided by where the producer puts it in the task (preconditions, or result checks), not by the agent's judgment. That removes J03, where the agent must first decide whether a failure is a "test" or a "checkpoint".

A real failure at a named target (the `.170` case) is a result check failing after a deploy. A deployed target cannot be put right by another edit and rerun alone, so it falls under stop 2: the agent reports and the operator decides on rollback. No extra rule is needed.

## 5. What a step looks like end to end

Inputs that exist once per project (not per step): the project instruction file with the three-line working rule, the gated actions of section 4, the stop report format, the review checklist and severity classes; the protected-paths list; CI that runs build, tests, lint and the scope gate on every push to a PR.

1. **Plan.** The step has a goal, a risk tier, and "done" written as commands with expected results (00:7-9). If it depends on another step, it names what that step leaves behind (a symbol, an interface, a file), not a version number.
2. **Task file, one per step.** Goal and why. Starting points: files and symbols, each with a reason. Contracts that must hold. Preconditions as executable tests. Result checks as executable tests. Targets the agent may deploy to. Actions that need the operator. For a risky change, the rollback and the line that it was exercised. Supplied code only where the producer writes down why, and only after it was compiled (05:46).
3. **Producer-side checks.** Lint, and the audit by tier (02:58-60), capped as in reconciled change 8.
4. **Dispatch.** The operator gives the agent the task file. The agent branches from `main`, reads the project instruction file and the task, and reads whatever else it needs.
5. **Preconditions.** The agent runs them. Any failure: stop report, wait for the operator.
6. **Work.** The agent explores, chooses files, writes code and tests, runs the build, the tests and the result checks, and repairs its own failures. It commits after each passing result check, so a later session can resume from the branch.
7. **Gated actions.** It deploys to the targets the task names and posts the raw evidence with the commit it came from. For anything under stop 2 it asks first.
8. **PR.** The agent opens the PR when its checks pass. Its report says: what it ran and at which commit; what it did not check; which files it changed outside the starting points and why, one line each; what the next step must know. The changelog entry is in the PR, with the three-line note of 00:13 ("what changed and what was learned") committed next to it. The state file changes only where the step changed a fact in it.
9. **Checks outside the agent's session.** CI runs build, tests, lint and the scope gate on the PR head, from the base copy of the gate, and again on every push. Where there is no CI, the operator runs the same commands on the head before the merge.
10. **Reviews.** The number per tier is decided in advance (reconciled change 12). The agent assesses each finding, fixes the warranted ones inside the same boundary, and posts one comment with its dispositions and reasons. A HIGH finding it declines is the operator's call.
11. **Merge.** The operator reads the reviews and the dispositions, sees that the checks are green for the head, and merges. Tag and close.

Operator touch points: approve the task; answer a stop, if one occurs; give the go for a gated action the task did not name; trigger external reviews; merge.

Documents written for the step: the task file, the PR report, the changelog entry, one assessment comment per review round, and a state-file edit when a fact changed. Today the count is 11 to 12 (`inventory-ceremony.md` 4.2). The agent's check results are no longer something a reader must take from the agent's copy, except for evidence only the agent can collect (a device, a live service), which stays agent-posted and says so.

## 6. Changes, with locations and the findings they resolve

### Drop

| # | Item | Guide locations | Resolves | What is lost, and what still catches it |
| --- | --- | --- | --- | --- |
| 1 | The literal-executor model and wording | template:14; 02:21; 04:5; 04:23; 01:47 | C01, C26, J01; S1; C8 (second half); RS-3.1a | Nothing measured (no result is reported for the rule). A wrong outcome is caught by build, tests, acceptance commands and review of the diff |
| 2 | Preamble rule 2, "Do NOT remove safety constraints" | template:15 | C02 | The task and its checks become protected paths, so an edit to them fails the gate |
| 3 | The closed file list as the default, and the list the agent writes into `.git` | template:16; template:58-61; template:103; 04:27; 04:74-76 | RS-2a, RS-2b, RS-3.1b; GT-1.1e, GT-1.2a, GT-1.2b; K02, K22; T5; C03 | Edits outside the step's area are no longer blocked in advance. They are seen in the diff, named in the report and bounded by the protected list. No harmful out-of-list edit is cited in the guide |
| 4 | Never-fix for checks of the agent's own edits | template:88; template:90 (first sentence); 02:47; 04:64 (last sentence, for post-edit checks); README:14 "checkpoints stop the agent" becomes "a false precondition stops the agent" | K19; C2, S2, D3, R3; C07 | An operator look at each own-edit slip. The check itself is out of the agent's reach and runs again on the head |
| 5 | The consolidated audit of the PR written by the coding agent: verdict, self-grades, prompt-quality score, batch numbers | 06:33-40; audit:3 (PR use), audit:5-7, audit:15-41; template:97; template:116 (second clause); setup:43 (audit); 02:11 "consolidated audit"; 04:30 | K04, K13, K18, K55; C1, S9, C6; J04, J05; GT-4.3b | The per-step score, which the guide labels "an indicator, not a proof" (06:40). Dispositions stay in the assessment comment; process numbers move to phase closure (reconciled change 16). The template stays for independent audits of a task file |
| 6 | The session log as a separate committed file | 02:11; template:96; setup:43; 04:30 | GT-4.3a; `inventory-ceremony.md` finding 5 | A narrative per step in the repository. The facts are in the PR report, the stop comments and the three-line note |
| 7 | Step N's agent editing step N+1's handoff; the handoff as a separate file | template:98; template:64; 03:64; 02:11 "any edits the next step's prompt needs"; 04:13 | K22; C5; C20, J08; PF-3b; D2 | Nothing: the next task is written from `main` and the note of 00:13 (reconciled change 14 already moves this way) |
| 8 | The setup ritual and the fixed review line | setup:3; setup:10-22; setup:24-26; 06:23 | C18, C31; K35 | Early visibility of an empty PR. No incident is cited for any item of the ritual |
| 9 | The fixed PR skeleton with ticked criteria and round summary | template:119-131; setup:20-21; 04:32 | K18; K03 (keep one closing line); C24 | A uniform PR layout. The report of section 5 step 8 names the same facts once |
| 10 | The precedence line in the agent prompt | template:7 | K07; C32 | Nothing: the agent does not read that document (03:24) |
| 11 | Reading limits on the agent | 00:8 "nothing else"; 03:27 | RS-2c; C17 | Some context spent on history. The files every session must read stay size-checked |
| 12 | The version-equality line in the precondition gate, for steps that do not depend on that version | template:5; template:46-47 | K21, K34; `inventory-serialization.md` scenario P | A coarse "main is where I expect" check. The task's specific preconditions and CI on the head cover what the step relies on |
| 13 | The prose ban on hand-editing generated files, in agent-facing text | 02:21; template:61; template:67 (example) | C10 | Nothing where the identity check runs (01:35). Without that check the prose had no enforcement either |
| 14 | The example ban on opening issues from the agent session | template:67 | C19; J10 | Nothing: the same guide asks for "issue #N" dispositions (audit:13) |

### Simplify

| # | Item | Guide locations | Change | Resolves | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Execution preamble | template:11-18 | Three lines, kept once in the project instruction file: checks and protected paths are fixed; stop on a false precondition or before an action you cannot undo; otherwise decide, repair, and say what you did not check | C01, C02, C04, C05; S2 | Shorter text may be read more loosely. The gates do not depend on it |
| 2 | Precondition gate | template:41-54 | Executable tests that print expected and actual and stop (reconciled change 2). Test only what the task relies on | K01; GT-2; C06 | None beyond change 2 |
| 3 | Two kinds of check, named | 04:64; template:84-90; 02:47 | Preconditions stop. Result checks are repaired and rerun. The producer puts each check under one heading | C2; D3; J03; K19 | A producer may file a check under the wrong heading; review of the task catches it |
| 4 | Scope gate | `templates/scope-gate.py`; template:100-109; setup:37 | Reads the project's protected list from the merge-base, prints the head, and is run from the base copy by CI on every push | K02, K05; R2a, R2b, R2c; D4 | Needs full history in CI (probe 8; R2h). Trial |
| 5 | Bundle | 04:9-13; `templates/README.md:9-13`, :19 | One task file per step. Per-project constants move once into the project instruction file the guide already requires (01:78) | C5; U6 (in part); `inventory-ceremony.md` finding 6 | The starter for that file must be made from existing template text, with a net byte decrease |
| 6 | Evidence | template:113-115; 06:48; 02:38-41 | The result on the PR head, run outside the agent's session, is the authoritative one. Agent-posted evidence names its commit | K05, K06; C1, C6; D4 | Device evidence stays agent-posted. The guide should say so |
| 7 | Review fixes | 06:25-27; audit:7 | Same boundary as the step. A HIGH finding the agent declines is decided by the operator | K13; RS-3.1a, RS-3.1b; J02 | None found |
| 8 | Stop report and resume | template:140-152; 04:50-60; setup:13 | One copy, in the project instruction file. Resume means: check out the branch, run the checks, continue from the operator's reply | K29, K35; C08 | None found |
| 9 | State-file edits by the agent | template:94; 03:31 | Only facts the step changed (shipped version, a measurement it took). "What's next" and open issues stay with the operator (02:23) | J09; GT-4.2b; PF-2.1 (in part) | The state file may lag if the operator does not keep the plan lines. That is the operator's listed job (01:64) |
| 10 | Prescriptive style | 04:91; 02:60; template:82; 05:46 | An exception the producer justifies in the task. Supplied code is compiled first, as now | RS-1.1a, RS-1.3; N-12; C25 | Unknown whether escapes rise without prescription at High tier. Trial (04:95) |
| 11 | Context rule | template:18 | "Commit after each passing result check" replaces "if you run out of context, STOP" | C05; J07 | None found: partial work is caught by the checks |
| 12 | Tests | 04:64; template:90 | The agent may add and update tests. Tests the task supplies, and any directory the project lists, are protected paths | K17; J03 | A weakened test outside the protected paths passes the gate. Reviewers see the diff (reconciled change 13 keeps the prose rule) |
| 13 | Checks after the agent's edits | 04:70; template:84-88 | Behaviour checks (build, tests, acceptance commands) or "old pattern gone, expected 0". No exact usage count of code the agent writes | K19 | None beyond reconciled change 13 |
| 14 | Section 4.9 rules | 04:111-118; `templates/README.md:19` | They are carried by the project instruction file, and the task file has a "targets" line | K39, K40, K44; C12, C13, C29 | None found |

### Constraint 2 check: what each new thing replaces

| New | Replaces |
| --- | --- |
| Project protected-paths list (one file) | The per-step MAY list (template:58-61), the per-step MUST NOT list (template:63-64), the agent-written `.git/scope-allowed.txt` |
| `--protected` mode of the scope gate | The `--allowed` call in the PRE-PR block (template:103). The old mode can stay in the script for a step that wants a closed list |
| Project instruction file starter | `setup-and-review.template.md` (Block A, the fixed line, the constant rows of Block B), the preamble, the failure comment, §8 and §9 of the agent template |
| Task file | Agent prompt, session handoff, and the step-specific rows of Block B |
| PR report (four items) | PR skeleton, session log, the agent's consolidated audit |

No new role, KPI or review round. "Checkpoint saves" (06:73) keeps its name and counts precondition stops only, which matches its own definition ("the prompt was wrong and the checkpoint caught it", 06:40).

## 7. Where a patch is enough and where structure must change

Against the 17 reconciled changes:

- **A patch is enough**: 1 (tests), 2 (the precondition gate stops), 3 (linter fails closed), 10 (size checks; recommendations to the tracker), 11 (evidence statements), 12 (reviewer count per tier), 13 (no exact usage counts; tests not weakened), 15 (trust rules where the agent reads them), 17 (small alignments).
- **Kept in part**: 5 (the rollback line and "names the commit" stay; "run again after any later commit" becomes a property of CI, not a rule); 8 (the cap on bundle audits stays; the PR verdict line goes with drop 5); 9 (deleting the precedence line stays); 16 (numbers at phase closure stay; deleting section 6 of the audit template is absorbed by drop 5).
- **Structure must change**:
  - 4 keeps the list writable by the agent (`verify-claude2-text.md`, row D4/R2: "Change 4 leaves the list writable by the agent"). A list read from the base closes it (probe 3).
  - 6 and 7 patch an audit and a round summary that this proposal deletes.
  - 14 adds "working one step at a time" to README:9. That fixes the contradiction by making the serial reading official. The author asks for the opposite. This proposal removes the agent-side causes it can reach: the version-equality precondition, the edit of the next step's handoff, the closed list, the agent's edits of plan lines in the state file.

## 8. Unproven: trials, not rules

Nothing below was observed on the source project or in the guide's own evidence, unless stated. Each should run as the guide's own 04:95 and 05:75 describe: a measure fixed before the first step, then keep or revert.

1. **Protected paths in place of the closed list.** The prototype passes eight probes. No project has run it. Measure: out-of-boundary edits found in review, and scope stops per step, before and after.
2. **Repair and rerun.** In force on the adopter since 2026-11-22, with two uses found in its logs. Its effect on stops, escapes or operator time was not measured. The adopter caps it at one repair; whether a cap is needed is not known.
3. **Intent style above Low and Medium.** The guide asks for a trial (04:95) and records none. On the adopter the two verifiers of N-12 count differently for the MEDIUM prompt v7.7.3.1: 46 % fenced C++ by one, 2 % finished production code by the other, with supplied host tests making up much of the rest. Either way no comparison of the two styles is recorded.
4. **One task file in place of the three-file bundle.** Not tried.
5. **No agent-written audit and no session log.** What their readers used them for was not measured. I found the adopter's stop records through its session logs, so some history value exists.
6. **Checks on the PR head as the authoritative result.** The guide assumes CI (01:35; 01:78; 04:93) but ships no job for an adopter's build. No hosted run was tested here.
7. **A mid-tier model writing from intent.** No data in the guide or the adopter.
8. **That fewer stops and fewer documents save operator time.** The adopter did not record operator time.

## 9. What this angle does not solve

- Two open steps that both bump `VERSION`, both add a changelog entry and both edit the top of the state file still conflict (`inventory-serialization.md` section 4). Dropping the version-equality precondition removes one of the three causes. The record format is another designer's question.
- Shared deployment targets with two steps in flight (PF-2.3). This proposal keeps the guide's rule (targets named in the task). Whether a shared test target needs a go per deploy is an open decision.
- The producer side: bundle audits, the producer contract, the planning documents.
- Size and growth of the state file and the decision log.

## 10. Contradictions I checked for in this proposal

| # | Possible contradiction | Result |
| --- | --- | --- |
| 1 | "May change any unprotected file" against "tests are not weakened" | Mechanical only for protected test paths (probe 2). For other tests it stays a prose rule and a review item. Stated as a limit, not hidden |
| 2 | "Stop on a false precondition" against "repair your own failures" | No overlap: the kind of check is fixed by its heading in the task, written by the producer |
| 3 | "Read anything" against "instructions from three places only" | Reading is not obeying; 04:116 already says other content is "evidence to assess" |
| 4 | Dropping the session log against "state lives in the repository" (03:7) | The three-line note of 00:13 is committed with the changelog entry. Stop comments are on the PR platform, as they are today (template:140) |
| 5 | Dropping version equality against "evidence tied to version and commit" (02:73) | Evidence names the commit. The version bump itself is untouched |
| 6 | "Checks run outside the agent's session" against projects without CI and against device evidence | One rule with two runners: CI, or the operator on the head. Device evidence is the stated exception and is labelled |
| 7 | A protected list against a step whose purpose is to change a protected path | The gate fails and lists the paths. The operator, who alone overrides (02:23), reads the list and merges. No new rule |
| 8 | "No self-certification" against "the agent assesses review findings" | An assessment is a reasoned reply to someone else's finding and can be read against it. A verdict on its own work is not. A declined HIGH goes to the operator |
| 9 | "Prefer intent" against "compile before dispatch" | The compile rule applies only when a task supplies code |
| 10 | "Unobserved items are trials" against making protected paths the template default | Resolved by labelling: it ships as a recommended default marked proposed (README:14's second kind), with its measure, and is listed in section 8. The deletion of the closed list does not depend on it: that list has no supporting incident and its gate reads the agent's own list |
| 11 | "Agent decides when the PR is ready" against inline reviewers that start on "ready" (06:15) | The trigger is unchanged |
| 12 | Stop 2 against deploys the task names | A named target is pre-authorised by the task. Only unnamed targets and production release need a go |
| 13 | The gate script as a protected path against the gate being run from the branch | Probe 5: the branch copy can be replaced. The gate must be run from the base copy. Stated in simplify 4 |
| 14 | Reliance on a refuted claim | None used. The self-audit drop rests on K13 (narrow form), K04, K18 and K55, not on RS-3.2b. No "deadlock" claim (PF-4.0) and no ratio-breach claim (GT-4.1b) is used |

## 11. Playbook items this proposal uses, and those it refuses

Used, each as a replacement: commitment 7, reversibility (PB:18), as the two-stop rule; III.3 first bullet, checks out of the implementer's reach (PB:74), as protected paths; IV.3, no gating on self-certified prose (PB:98), as drop 5, 6 and 9; commitment 4, bounded claims (PB:15), as "what it did not check" in the report.

Refused: loading the playbook as a session constitution (PB:6), the three locked stages as a sequence (PB:74), the two-wave and blind second-round reviews (PB:82-95), the five-gate check (PB:76), and every number in it. Reasons are in `playbook-fit.md` section 5 and `playbook-skeptic.md` section 8; I did not re-derive them.

## 12. Open decisions for the author

1. May the agent repair a failure of its own edit and rerun the check, and with what cap? This rewords a rule the guide lists as mandatory (README:14).
2. Does a step's task file, with any supplied tests, reach `main` before the branch is cut? Only then can supplied checks be protected per step.
3. Is the prescriptive style kept as the High-tier default, or trialled against intent at High tier?
4. With two steps in flight, does a deploy to a shared test target need a go each time?
5. Is the one-page workflow of chapter 0 the Low tier of a full-method project (C12, D5)?
6. Which paths go into the starter protected list: only checks, CI and the gate, or also existing tests?
