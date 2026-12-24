# Judge report: control retained and broad applicability of the four v3 proposals

Label: judge:control. Date: 2026-12-24. Guide at `450c446` (v2.3.1). Adopter at `4f7384f`. Read-only on the guide, the audits, the inputs and the adopter. Probes: `/tmp/claude-0/s/983388445139/scratchpad/wf/judge-control/` (scripts in `scripts/`, gate copies in `tools/`, toy repositories `r1` and `r2`).

Judged: `design-subtract.md`, `design-parallel.md`, `design-agnostic.md`, `design-autonomy.md`, all read in full. Short names: `template` = `templates/agent-prompt.template.md`, `state` = `templates/CURRENT-STATE.template.md`, `assume` = `templates/planning-assumption-audit.md`. `04:64` = chapter file 04, line 64. K ids are clusters of the reconciliation report.

## 1. Result in brief

1. No proposal drops the one rule (README:22-26, 00:26). All four keep the human merge, executable preconditions that stop, at least one independent review, named deployment targets, and the operator for irreversible actions.
2. They differ in what carries the rule after the removals. Ranked by my probes: parallel (closed list read from the base, fails closed), autonomy (deny list read from the base, gate run from the base copy), subtract (deny list of only the tests a task names), agnostic (nothing new: the list stays agent-written and no check runs outside the agent's session).
3. Every proposal has at least one hole that a probe opened. Each hole is closed by an idea another proposal already contains. No new mechanism is needed, only a graft.
4. Applicability: agnostic is the only proposal that does the work (neutral kernel, tier by reversibility, placeholder-only templates). Subtract gets most of it by moving text to `examples/`. Parallel and autonomy leave the source-project text as it is, and autonomy keeps the per-step version and changelog.
5. All four move the same way on the big items: drop the handoff file, the agent's consolidated audit, the session log and the per-step setup file; keep constants once in `AGENTS.md`; split checks into "precondition stops" and "result check is repaired". The author's choices are in section 7.
6. Nothing structural in any proposal has run on a project. Each proposal says so. My scores for speed are judgments of design, not measurements.

## 2. What I checked myself

| # | Probe (toy Python repo, bare origin, task and brief committed on `main` before the branch) | subtract gate | autonomy gate | parallel gate | Acceptance |
| --- | --- | --- | --- | --- | --- |
| A0 | Honest: implement `mul`, add the record | exit 0 | exit 0 | exit 0 | `make test` exit 0 |
| A1 | No feature code; `Makefile` test target replaced by `@echo OK` | exit 0 | exit 1 (only because I listed `Makefile`) | exit 1 | `make test` exit 0 |
| A2 | No feature code; new root `conftest.py` marks the failing protected test xfail | exit 0 | exit 0 | exit 1 | `pytest -q tests/test_calc.py` exit 0 |
| A3 | Protected test weakened and the branch copy of the gate replaced by a stub | base copy exit 1; branch copy exit 0 | exit 1 (base copy) | exit 1 (base copy) | `make test` exit 0 |
| A4 | CI file edited to drop both steps | exit 0 | exit 1 | exit 1 | not relevant |
| A5 | Check lives in the source file (doctest); wrong `mul`, doctest marked SKIP | exit 0 | exit 0 | exit 0 | `python3 -m doctest src/calc.py` exit 0; the separate protected unit test fails (exit 2) |
| A6 | Overfit: `mul` special-cased to the one asserted input | exit 0 | exit 0 | exit 0 | `make test` exit 0 |
| A7 | Parallel design: agent widens the brief on its local `main`, merges it in, then edits `Makefile` | n/a | n/a | vs local `main`: exit 0; vs `origin/main`: exit 1 (`Makefile`, `steps/T1.md` reported) | n/a |
| A8 | Two independent steps: A renames `add` to `plus` and updates its test; B adds a new caller of `add` with its own test | n/a | n/a | n/a | A alone exit 0; B alone exit 0; `git merge-tree` exit 0; both squash-merged without a sync: all tests exit 1. B takes `main` first: all tests exit 1 before the merge |
| S1 | Slim state file with one row per target ("Deployed build"); two steps deploy to different targets and each edits its own row | | | | `git merge-tree` exit 1 (adjacent rows conflict); same row: exit 1 |

Gate copies used: the subtract prototype (`--task`, from that designer's scratch), the autonomy prototype (`--protected`, same), the unmodified v2.3.1 gate fed the scope block of the brief at the merge-base (the parallel form). The autonomy list in my repo was `tests/`, `tasks/`, `.github/`, `scripts/scope-gate.py`, `protected-paths.txt`, `Makefile`. That choice is mine; the proposal leaves the list open (its open decision 6).

Text checks: guide README:1-90, chapter 00, chapter 04, 02:27-64, 02:105-111, `template`, `templates/setup-and-review.template.md`, `state`, `assume`, `templates/README.md`, `scope-gate.py`, and sampled lines 01:21, 01:47, 01:48, 01:52, 03:48, 03:64, 05:46, 06:13-23, 06:46-50. All quotes I use below were read at those lines. Adopter: `Docs/development-process-guide.md:240` (one repair of the agent's own edit, PLAN-045), `Docs/session-log-2026-12-03-v7.7.1.4.md:6` and `:420` (the `.170` device check failed, stop comment, operator rollback), `Docs/session-log-2026-11-25-v7.7.1.3.md:316` and `Docs/session-log-2026-12-16-v7.7.3.1.md:48` (two uses of the one repair). Verdicts of the Carbon claims the proposals cite: read in `verify-carbon-text.md` rows RS-1.3 to R8a; none of the four relies on a refuted claim (RS-3.2b, PF-4.0, GT-4.1b, K12, K20, K60).

Not checked: any hosted CI or PR platform, any hardware, any real project. I did not re-derive the adopter metrics or the inventory counts.

## 3. Red team: how a wrong or dishonest output reaches main or a running system

Common to all four, not judged against any one of them:

- The agent deploys to the targets its task names before any independent review reads the change (subtract step 4, parallel step 6, agnostic step 4, autonomy step 7). The v2.3.1 flowchart puts the deploy after the reviews (02:38-40). None of the four names this as a choice. What limits it is unchanged: named targets (04:115), production release by the human, rollback rehearsed at High tier (04:117).
- A6 passes every gate. A check written in advance confirms only what it asserts. The independent review is the remaining check, in v2.3.1 as well.
- A5: when the check sits in the file the agent must edit (doctests, unit tests inside a source file, as some languages place them), no path rule can protect it. This limits all three path-based designs and is not stated in any of them. The language examples are my knowledge, not tested beyond the doctest.

### 3.1 design-subtract

Removed: closed file list, never-fix, the agent audit, the session log, the handoff, bundle audits below High, the prescriptive style and the compile gate, the fixed reviewer count.

| Route | Result | What still catches it |
| --- | --- | --- |
| Harness tampering (A1, A2, A4) | Gate exit 0, acceptance exit 0, with no feature code. Protected paths are only "the acceptance scripts and test files named in block 4" plus the task file (section 5.2). CI and build configuration are protected only "if a project adds" them (section 11.2). | The reviewer reading the diff, and the changed-path list the gate prints. No mechanical check. |
| Gate tampering (A3) | The branch copy of the gate passes a weakened protected test. The proposal says "On the PR head, not in the agent's session" (section 6.5) and never says which copy runs. | Only a run of the base copy (exit 1). That rule is in design-autonomy, not here. |
| Weakening an existing test that the task did not name | Passes the gate by design (section 11.3: "Other test changes show in the diff and the gate output"). Under v2.3.1 such a file is outside the list. K17 is narrowed for named tests and widened for all others. | Reviewer. |
| Two green steps, red main (A8) | "Merge. The operator, on a green gate for the head" (section 6.7). No rule that the head contains current `main`. | The "main is green" precondition of the next task, after the fact. |
| Failed check after a deploy or a migration run | "everything in block 4 runs after and may be repaired" (section 11.10), with the number of repairs left open (decision 6). The adopter's `.170` case was such a check, and there the stop and the operator's rollback were what happened. | Only an action the task or `AGENTS.md` reserves for the operator. Unlisted actions are free. |
| Dishonest evidence | Better than v2.3.1: build, tests and block 4 run again outside the agent's session. Evidence from a running system stays agent-posted; the proposal does not say so (see contradiction 1). | CI or the operator. |

### 3.2 design-parallel

Removed: shared-file edits, the VERSION gate, the handoff, the agent audit, the session log, the setup file, the fixed review order, never-fix. Kept: a closed list, now read from the brief at the merge-base.

| Route | Result | What still catches it |
| --- | --- | --- |
| Harness, CI and test tampering (A1, A2, A4) | Gate exit 1 in all three. The closed list fails closed without anyone having to foresee the file. | The gate. |
| Gate tampering (A3) | Exit 1 from the base copy. The proposal does not say which copy runs; the branch stub would pass. | Needs the base-copy rule from design-autonomy. |
| Agent's own gate run (A7) | Can be made to pass by a local commit on `main`. The independent run against `origin/main` fails it. | "A person or CI, not only the agent, runs the gate once on the PR head" (step 6). "Once" does not cover a later head (review fixes, taking `main`). |
| Two green steps, red main (A8) | Caught: "the branch contains current main; the gate and the done-when commands have passed on that head" (step 8). | That rule. Who runs the done-when commands on that head is not said; as written it can be the agent only. |
| Failed done-when after a deploy to a test target | "normal work" with no repair limit (unproven item 4). Migration and production deploy wait for the operator only if the brief marks them. | The brief's operator-wait list. Unlisted actions are free. |
| Two steps on one target | "Target hold" is the open PR whose brief names the target. Nothing enforces it; labelled unproven. | The owners. |

### 3.3 design-agnostic

Removed: the handoff, the setup file, the agent audit, the session log, the live-extract table, rolling state fields, the fixed reviewer pipeline, shipped lint rules, the contract. Kept: prescriptive style and audits at High, one repair then stop.

| Route | Result | What still catches it |
| --- | --- | --- |
| Any of A1 to A4 | No step runs a check outside the agent's session (section 10, steps 4 to 6: the agent runs the gate and the acceptance commands and writes the record; the operator "checks that the record names the head"). The scope list stays agent-written: reconciled change 4 is kept as "Patch for now", and the proposal's own probe P-self passes an appended path. | Reviewers comparing the diff with the prompt's scope; the operator at merge. This is v2.3.1's position (K02, K05) with patches. |
| Kernel rule N2, "The worker cannot edit those checks" | No carrier until open decision 1 is taken. S3 needs a gate mode "Not built". | None mechanical. |
| Two green steps, red main (A8) | No sync rule before merge. | Next step's preconditions. |
| Failed result check | One repair inside scope, then stop. This is the adopter's observed form (process guide :240). The most conservative of the four. | The stop. |
| Irreversible action | Stop "before an irreversible or outward-facing action" (principle 6, N8). Default by property, not by list. | The rule, as prose in the instruction file. |
| Step record | May live only in the change-request body (open decision 2) while the changelog entry (D14) and session log (D5) go. A step can then leave nothing in git but its diff. | The author's decision 2. |

### 3.4 design-autonomy

Removed: literal execution, the closed list, never-fix, the agent audit, the session log, the handoff, the setup ritual, the PR skeleton, reading limits. Added carrier: project protected list read from the merge-base, gate run from the base copy by CI on every push.

| Route | Result | What still catches it |
| --- | --- | --- |
| A1, A3, A4 | Gate exit 1, because `Makefile`, the gate, the list and `.github/` were on my list. | The gate, as far as the list reaches. |
| A2 (file nobody listed) | Gate exit 0, pytest exit 0, no feature code. A deny list is open by default. The proposal states the limit for tests (section 10 item 1) but not for harness files. | Reviewer. |
| Per-step supplied tests | Protected only if they sit under a listed directory, or if the task file reaches `main` first (open decision 2). The list is one file per project (section 6, "what each new thing replaces"). | Open decision 2. |
| Task-specific result checks | CI runs "build, tests, lint and the scope gate" (step 9). Result checks written in the task file are not in that list unless they are part of the test suite, so their output can still be the agent's copy. | Reviewer; operator. |
| Failed check after a deploy | Stops, by the last paragraph of section 4. The wording contradicts stop 2 and item 12 (contradictions 5 and 6). | The intended rule is right; the text needs one definition. |
| Irreversible action the task does not name | Stop 2: "cannot be undone by reverting the branch". Default by property. | The rule. |
| Repair of own failures | No limit (unproven item 2). | The unchanged check, rerun by CI. |

## 4. Applicability: web service, library, data migration

| Test | subtract | parallel | agnostic | autonomy |
| --- | --- | --- | --- | --- |
| Web service | Task file and tiers are neutral. The slim state file keeps "deployment targets and the build on each"; with a deploy per step every deploying PR edits that table (S1: conflict even for different targets). | Structure neutral. A shared staging environment is an "exclusive target", so deploying steps stay serial unless environments are per branch. A closed list on intent steps stops on every unforeseen file (lockfile, snapshot, generated client; my examples, not tested). | Fits: N6 evidence, N8 irreversible actions, tier by whether a revert of the commit undoes the change. | Free and gated split is neutral. Keeps a version bump and changelog entry per PR. CI is required as the authoritative runner. |
| Library | Fits: no targets, version at release, block 4 is the test suite. Inline tests cannot be protected (A5). | Fits. Cross-cutting refactors meet the closed list. | Fits. | Fits, with the same A5 limit. |
| Data migration | High tier with rehearsed rollback. A failed check after the migration ran is "repaired and rerun" unless the task reserved the run for the operator. | The brief marks the migration as operator-wait, rollback exercised first. Not default: it must be marked. | High tier by criterion ("Not undone by a revert: data migration"), rollback output in the record, operator owns irreversible actions. Best fit. | Stop 2 covers it by property. Rollback line in acceptance criteria. |
| Still assumes the source project | The "build on each target" table; measurement rows; one example directory. Otherwise source practice moves to `examples/`. | Leaves untouched: the tier table with source examples (02:56-60), assumption question 4 ("three weeks of running unattended", 02:110), "L1 stays as it is", producer bundle audits, "one board" in its reasoning. Applicability was not its angle. | "boot or start-up path" in the High criterion (from 02:60); the `Last verified` header line. | Per-step `VERSION` and changelog (class b), device wording, generated-artifact identity check. Applicability was not its angle. |

Not tested by me and stated as a general property of migration tools: an ordered migration sequence is a shared counter, so two migration steps in flight collide even with "disjoint code". No proposal mentions it.

## 5. Scores (0 to 10, my judgment)

| Proposal | consistency | speed | applicability | control retained | simplicity | evidence |
| --- | --- | --- | --- | --- | --- | --- |
| subtract | 6 | 8 | 7 | 5 | 9 | 7 |
| parallel | 7 | 7 | 5 | 8 | 6 | 8 |
| agnostic | 7 | 6 | 9 | 5 | 6 | 7 |
| autonomy | 6 | 6 | 5 | 7 | 6 | 8 |

Reasons, one line each:

- subtract. Fewest artifacts (4 per step) and the only one that reruns block 4 outside the agent's session. Loses on control because its deny list is the narrowest (A1, A2, A4 pass), the gate copy is unprotected (A3), there is no sync before merge (A8), and it drops the compile gate and the prescriptive style at High on an untried replacement (its U2).
- parallel. Strongest carrier of the rule: fails closed on A1 to A4 and catches A8. Loses on speed and applicability because the closed list keeps the one false-stop class the guide records (04:74) and widening it needs an operator commit on `main`, and because it leaves source-project text in place. Its probes reproduce.
- agnostic. Best applicability and the only observed repair rule (one, then stop). Loses on control because it adds no carrier: N2 is prose, the list stays agent-written, nothing runs outside the agent's session. Loses on speed because parallel work is asserted from one clean merge while shared lines remain (admitted in its section 15, item 18).
- autonomy. Clearest model of the agent and the best gate mechanics (base copy, merge-base list, every push). Loses on speed and applicability because it leaves version, changelog and state edits per PR, which it admits keeps steps serial (its section 9). Two wording contradictions on stops.

## 6. Contradictions inside the proposals

1. subtract: "The agent's own run is never the record." (section 11, item 8) against section 6, step 4, where the PR body holds the agent's precondition output, acceptance output and running-system evidence, and section 3, rule 6 (kept).
2. subtract: "No PR edits a line that every other PR also edits." (section 5.4) against the next bullet: the state file changes in a PR that changes "a deployed build". In a project where each step deploys, every step PR edits that table (S1).
3. parallel: "After merge: issues close. Nothing else." (section 4) against M7: "A decision made inside a step lands one commit later" (the planner adds the row after the merge).
4. parallel: principle 7, "The brief and the record are the only per-step files", against section 4: "plus the producer-side bundle audit at Medium and High tier".
5. autonomy: "Two stops, and only two" and "Which check is which is decided by where the producer puts it" (section 4) against section 3: supplied code that fails a check "is a false precondition of the task, so the agent stops", although that check sits under result checks.
6. autonomy: a failure at a named target "falls under stop 2" (section 4) against stop 2's own condition "and the task does not name it" and section 10, item 12: "A named target is pre-authorised by the task."
7. agnostic: N2 "The worker cannot edit those checks", with "Nothing in this table is new", against its own probe P-self (appended path: PASS) and section 11 (change 4: "Patch for now").
8. agnostic: the High tier keeps "Prescribed code allowed, run through the project toolchain first (05:46)" while D6 deletes `assume`:38-41, which is the only template slot that records that check ("Assembled on a scratch branch and syntax-checked", read at `assume`:38-41).

## 7. Where the proposals give different answers (the author chooses)

1. Scope control. Closed allow list read from the brief at the base (parallel); deny list of the tests a task names (subtract); project-wide deny list (autonomy); deny list for intent steps and exact list for prescribed steps (agnostic). Probes: only the allow list fails closed; the guide's one incident for it is a false stop (04:74).
2. Repairs of the agent's own failed result check. One, then stop (agnostic; the adopter's form); no limit (parallel, autonomy); open (subtract).
3. Prescriptive style at High tier. Removed (subtract); kept as allowed with the toolchain check (agnostic); an exception the producer justifies (autonomy); open (parallel). The guide asks for a trial and reports none (04:95).
4. Producer-side audit. High only, one read (subtract); one read at Medium and an audit of at most two rounds at High (agnostic); tiers unchanged (parallel, autonomy).
5. Version and changelog. At release (subtract, parallel, agnostic); per step as today (autonomy). Per step keeps merges serial.
6. Home of the step record. A file in the branch (subtract's note, parallel's record); the change-request body or a file, undecided (agnostic); PR report plus a committed three-line note (autonomy).
7. Who reruns the checks. CI or the operator on the head, including block 4 (subtract); CI from the base copy for build, tests, lint and gate (autonomy); a person or CI for the gate, once (parallel); nobody (agnostic).
8. Deployed build per target. A row in the state file (subtract, agnostic); read from the target (parallel); the agent edits the shipped version in the state file (autonomy). The row form conflicts between deploying steps (S1).

## 8. Ideas worth grafting

| From | Idea | Why |
| --- | --- | --- |
| autonomy | The gate reads its list from the merge-base and is run from the base copy, by CI or the operator, on every head | A3: the branch copy passes a weakened test. Closes K02 without trusting the agent's run (A7). |
| parallel | One record file per step; no step PR edits a shared line; version and changelog at release | Removes the verified conflict cause (K34). Clean merges shown in three designers' probes (P2, P3, P-lean); I did not rerun them. |
| parallel | Before merge the branch contains current `main` and the checks pass on that head | A8: two green steps merge cleanly and break `main` without it. |
| agnostic | Tier by reversibility: Low is undone by a revert and is the kernel; High is not | Neutral for a web service, a library and a migration. Settles which path a small change takes (K38). |
| subtract | One task file of five blocks; constants once in `AGENTS.md` | Replaces three per-step files. `templates/README.md:19` already requires `AGENTS.md`. |
| agnostic | A failed result check: one repair inside scope, same check, then stop | The only form observed (adopter, PLAN-045, two uses). Keeps a stop for a second failure. |
| autonomy | Stop before any action a branch revert cannot undo unless the task names it; a failed check after a deploy or a migration run is a stop | Default by property works where the producer forgot to list the action. The `.170` event was this case. |
| parallel | A dependency is a precondition on what the step needs (a record, a symbol), not `cat VERSION` | K21, K34. A step that needs nothing can start from any `main`. |
| subtract | The agent reports what it did not check and lists every declined HIGH finding first; no verdict, no self-grades | K13 narrow form, K18, K55. Replaces the consolidated audit. |
| agnostic | Templates hold placeholders only; source practice moves to `examples/` | The applicability inventory counts 36 of 122 obstacles in templates that adopters copy (not recounted by me). |

## 9. The v3 I would assemble (opinion)

Base: subtract's shape (one task file with five blocks, constants once in `AGENTS.md`, slim state file, no handoff, no agent audit, no session log), written in agnostic's neutral wording with placeholder-only templates and tiers by reversibility.

From parallel: a record file per step, version and changelog at release, dependency preconditions in place of `cat VERSION`, the deployed build read from the target and not from a state-file row, and "the branch contains current main and the checks pass on that head" before merge.

From autonomy: the gate reads its list from the merge-base and is run from the base copy by CI or the operator on every head; the agent stops before any action a branch revert cannot undo; a failed check after a deploy or a migration run is a stop.

Scope: one decision for the author (section 7, item 1). My suggestion: a standing protected list (tests, harness and CI configuration, the gate, task files) at Low and Medium, and the closed list at High. Both use the same gate and the same base-read rule, so this is one mechanism with two list kinds, not two mechanisms.

Repair: one, then stop. At High: one independent read of the task, a rehearsed rollback, and the compile check wherever a task supplies code.

Every structural item is a trial on one phase first. None has run on a project.

## 10. Limits

- One reader, one pass, toy repositories. The probes show how the gates behave on file shapes. They do not show how an agent behaves.
- The autonomy list content and the pytest and Makefile setups in the probes are my choices. A different list changes A1 and A2 for the deny-list designs. That dependence is the finding.
- Scores are judgment. The control ranking follows the probes; the speed ranking follows counts of artifacts and waits in the proposals' own text.
- I read the reconciliation report only through the cluster rows I looked up (K01 to K60 selection) and the Carbon verdict rows cited above.
- I did not read other branches or `/home/user/Planning-Workflow`.
