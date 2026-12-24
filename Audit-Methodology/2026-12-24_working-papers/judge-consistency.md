# Judge report: consistency and traceability of the four v3 proposals

Label: judge:consistency. Date: 2026-12-24. Guide at `450c446` (v2.3.1). Adopter at `4f7384f`. Read-only on the guide, the audits, the inputs and the adopter (`git status --short` is empty in both after my probes). Scratch: `/tmp/claude-0/s/983388445139/scratchpad/wf/judge-consistency/`.

Judged: `design-subtract.md`, `design-parallel.md`, `design-agnostic.md`, `design-autonomy.md` under `/home/user/audit-work/out/`. All four read in full. The guide (README, chapters 00 to 07, every template, `examples/esp32-gateway/README.md`, CHANGELOG) read in full with line numbers. The reconciliation report and the reconciled recommendations read in full. The verify reports read for their verdict tables.

References: `04:64` is chapter file `04-...md`, line 64. `template` is `templates/agent-prompt.template.md`, `setup` is `templates/setup-and-review.template.md`, `assume` is `templates/planning-assumption-audit.md`, `state` is `templates/CURRENT-STATE.template.md`.

## 1. Result in brief

1. No proposal relies on a refuted claim (K12, K20, K60, RS-3.2b, PF-4.0, GT-4.1b, S5). I checked each proposal's use of K13, K20 and D6: all use the narrowed forms.
2. Cited guide lines are accurate. I checked 14 to 17 references per proposal and found no wrong line number. I found one inexact quote (subtract, 03:5) and ten statements that do not match the source they cite (section 4: two in subtract, two in parallel, four in agnostic, two in autonomy).
3. Every proposal has internal contradictions that its own self-check missed. None is beyond repair. Autonomy has the most serious ones, parallel the fewest.
4. The proposals agree on most of the structure (section 7). They disagree on eight points the author has to decide (section 8). The largest is how scope is enforced: a list of permitted paths or a list of protected paths. My probes show the two are not equal in control.
5. Three probes of mine found gaps that the proposals do not state:
   - A protected-path gate passes wrong code when the acceptance runner is not on the protected list (J2). The permitted-path gate fails the same change (J4).
   - A gate script replaced on the branch passes in every design unless the gate is run from the base copy (J2, J4). Only autonomy says so.
   - Two branches that update adjacent rows of a state-file table conflict (J1). This affects the "slim state file" of subtract and agnostic for steps that deploy to different targets.
6. Opinion: the best v3 is parallel's file shapes and gate, agnostic's neutral kernel and one-repair rule, autonomy's "run the gate from the base copy", and subtract's deletion test. Section 10.

## 2. What I checked myself

| Probe | What I ran | Result |
| --- | --- | --- |
| T | `bash tests/run-tests.sh` on three scratch copies: shipped gate, subtract's `--task` prototype, autonomy's `--protected` prototype | 31 passed, 0 failed, three times. Confirms both proposals' "31 of 31" claims. |
| W | `wc -w README.md 0*.md`; `wc -c README.md 0*.md` | 12,469 words; 76,118 bytes. Matches subtract, agnostic and the reconciled recommendations. |
| G | `grep -n -i 'parallel\|concurren'` over README, chapters, templates, examples | One hit, README:83. Confirms that the guide never claims parallel work. |
| A1 | Adopter, first-parent commits `8062726..4f7384f`; per file, the count of those commits that change it | 25 commits, 0 merge commits (squash merges). `CURRENT-STATE.md` changed in 25, `Docs/decisions/decision-log.md` in 25, `VERSION` in 9, `Docs/changelog.md` in 9. Reproduces parallel's P2 exactly. |
| A2 | Adopter `Docs/decisions/decision-log.md:87`, `Docs/development-process-guide.md:240` | PLAN-045 exists. The process guide says the agent "repairs its edit once and runs the checkpoint again. A second failure, or any mismatch of `main` ... stops". So the observed form is one repair, then stop. |
| A3 | Adopter `CURRENT-STATE.md:272` | "Verification : production sessions \| not recorded \| not recorded \| not recorded". Confirms subtract's statement about the session ratio. |
| A4 | Adopter sizes | `CURRENT-STATE.md` 69,750 B; decision log 128,003 B; `prompts/producer-contract.md` 28,970 B, 94 lines. Matches subtract's A2. |
| A5 | Adopter session logs v7.7.1.2 (:161), v7.7.2.3 (:265), v7.7.3.2 (:9-11) | The three quotes autonomy uses exist. The v7.7.2.3 stop (#262) was at "§6.4 ... Checkpoint D". The v7.7.3.2 stop (#319) was "The §7 count discrepancy stopped work after the browser gate". Both are checks after the agent's work, not precondition checks. |
| J1 | Scratch repo. State file with a three-row target table. Branch A edits row 1, branch B row 2, branch C row 3. Merge A, then B, then C | Merge A exit 0. Merge B (adjacent row) exit 1, conflict. Merge C (two lines away) exit 0. |
| J2 | Scratch repo with subtract's `--task` prototype. Task protects `tests/test_add.py`; acceptance is `make test`. Branch breaks the code and changes `Makefile` so the test is not run | `make test` exit 0. Gate exit 0. Then the branch replaces `scripts/scope-gate.py` and weakens the protected test: branch copy of the gate exit 0; the copy from `main` exit 1. A task file with no protected block: gate prints PASS, exit 0. |
| J3 | Scratch repo with autonomy's `--protected` prototype, run from the base copy. Protected list holds `tests/`. Branch adds a new test file | FAIL, exit 1, `tests/test_new.py` reported. |
| J4 | Scratch repo, shipped gate, permitted list read from the brief at the merge-base (parallel's P4 form). Same weakened `Makefile` as J2 | Gate exit 1. With the runner restored, exit 0. Branch copy of the gate replaced: exit 0. Base copy: exit 1. |

Not checked by me: the proposals' own merge probes (subtract P2, P3; parallel P3, P6 to P9; agnostic P-lean, P-anc, P-empty), a hosted CI run, any effect on a real project. K46 to K49 are the reconciliation's findings; I did not re-derive them.

## 3. Scores

Scale 0 to 10. The scores are my judgment; the reasons are checked facts unless marked opinion.

| Proposal | Consistency | Speed | Applicability | Control retained | Simplicity | Evidence |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| subtract | 6 | 8 | 8 | 5 | 9 | 6 |
| parallel | 7 | 7 | 7 | 8 | 7 | 8 |
| agnostic | 6 | 7 | 9 | 6 | 7 | 8 |
| autonomy | 5 | 6 | 6 | 6 | 7 | 7 |

Reasons, one line per cell that needs one:

- subtract, control 5: its mechanical carrier for the one rule is a protected-path list that fails open on anything not listed (J2), the gate script is not protected, and the Medium-tier prompt audit is dropped without a trial entry.
- subtract, evidence 6: two changes are stated as rules but are not observed anywhere: no finished code at High tier (its own U2), and repair without a cap (the adopter caps at one, A2).
- parallel, control 8: the permitted list is read from `main`, existing tests are outside scope by default, checks run again on the head that merges. Gap: the gate is not run from the base copy (J4).
- parallel, speed 7: keeps producer audits at Medium and High, the producer contract, exact scope with a round trip through `main` to widen it, and "branch contains current main" before every merge.
- agnostic, applicability 9: the only proposal that maps every class of source-project practice to a neutral mechanism or a drop (its section 5) and defines tiers by reversibility.
- agnostic, control 6: the kernel says the worker cannot edit the checks, but the proposal leaves the agent-written list in place "for now".
- autonomy, consistency 5: section 5 below, items AU1 to AU4.
- autonomy, speed 6 and applicability 6: by its own section 9 it leaves the per-step version bump, the changelog entry and the shared state lines in place, so two steps in flight still conflict.

No proposal measured speed. Every speed score is a judgment from the count of removed documents, waits and round trips.

## 4. Traceability: sampled references

All line numbers below were compared with the guide text at `450c446`.

### 4.1 subtract (17 checked, 16 exact)

| Reference and claim | Result |
| --- | --- |
| 00:8 quote "The state file (`CURRENT-STATE.md`) and the files the task touches - nothing else." | exact |
| 04:107 "the repository and nothing else" | exact |
| 00:10 "does not adjust the check to fit" | exact |
| 01:12 "at least one day" | exact |
| 01:70 "The agents had done exactly what the prompts said. But the prompts were wrong." | exact |
| 01:31 "your own fix-cycle count" as the stated signal | exact |
| 02:64 ten times verification effort | exact |
| 04:74 the only cited scope incident is a stop on an incomplete list | matches |
| 04:91 "an agent's freedom is itself the risk" | exact |
| 04:95 "Trial ... and let the data decide" | matches |
| 06:46 evidence rule is conditional ("For systems that run on hardware or against live services") | exact |
| template:88-90 never-fix wording | exact |
| setup:3 "Never paste block B to the agent" | exact |
| state:43 column "Measured on" | exact |
| `templates/README.md:19` requires `AGENTS.md` | exact |
| `lint-rules-starter.md:34` rule only after recurrence | exact |
| 03:5 quoted as "a new session starts from one short file and one handoff" | inexact. The line reads "A new session must be able to start from one short file and one handoff document". Meaning unchanged. |

Statements that do not match their source:

- S-a. "The result came under stop-then-fix (K48)" (chapter 4 table) and "Observed form: April templates (K48)" (section 7). K48 as corrected says the April template had "mixed failure actions", that "mostly stop-and-fix" overstates ("about a third"), and "Nothing isolates checkpoints". K48 supports "never-fix has no evidence". It does not support "repair and rerun was the observed form".
- S-b. "7 of the 17 apply as written (1, 2, 5, 10, 11, 12, 15)". Reconciled change 2 contains `chk VERSION ... "$(cat VERSION)"`, which subtract's block 3 removes ("No `cat VERSION`"). Change 1 adds a test "§2 filled with a wrong VERSION exits 1". Change 10 contains a size rule for `prompts/producer-contract.md` and edits to the layer table 03:15-16, both of which subtract drops. So 1, 2 and 10 apply in part.

### 4.2 parallel (16 checked, 16 exact)

README:83; README:9; template:46-47; template:94-95; 02:10; 03:64; 03:66; `session-handoff.template.md:3`; state:3-4, :10-11, :15-25; `scope-gate.py:11-12` (merge-base recomputed); `scope-gate.py:67` (exact match only); `decision-log.template.md:3`, :7-9; 01:54 (30 to 60 minutes); 04:117; 06:13-17; `restart-checklist.md:35`. All say what the proposal says. Its adopter probe P2 reproduces (A1).

Statements that do not match their source:

- P-a. Section 11 lists reconciled change 16 as "unchanged". Change 16 adds three rows to the KPI table of the state template. D13 of the same proposal removes that table from the state file.
- P-b. Section 11 lists change 1 as "unchanged". Change 1 adds the wrong-VERSION test; D3 removes the VERSION line.

### 4.3 agnostic (14 references checked, 14 exact; 2 probes reproduced)

README:22-26 and 00:26; 03:31 "every PR that changes shipped state"; 05:42 "only values from that table"; setup:42; assume:11 and :15; `session-handoff.template.md:9` and :12; state:63-64; template:117 and :136; setup:14; 01:79; `lint-rules-starter.md:34`; assume:38-41; template:76; 06:40 "The score is the method's feedback loop". Probes W and G reproduce. PLAN-045 at decision-log line 87 confirmed.

Statements that do not match their source:

- G-a. Section 4: "Each is already in the guide ... Nothing in this table is new, except the wording ... in N2". N7 says review "Depth follows the risk tier". The guide says the opposite at 02:62 ("the reviewer count for a tier does not change") and 06:19 ("it does not change with the risk tier"). N7 is reconciled change 12, not existing text.
- G-b. Section 9: "Unchanged on purpose: stop on a failed precondition, no merge, no push to the target branch, named deployment targets only, instruction sources, credentials, rollback on risky steps. The inventory found these eight". The list has seven items. The inventory's eight are C11, C12, C13, C14, C15, C27, C29, C33; the precondition stop (C06) is not one of them.
- G-c. Section 11: change 17 "Apply as written". Change 17 edits state:10 ("Current version: X.Y.Z"). D7 of the same proposal deletes state:10-11.
- G-d. Section 2 compares "3 texts at Low and Medium" with 11 and 12 in v2.3.1. The v2.3.1 count includes the producer audit at Medium and High (`inventory-ceremony.md` 4.2). The proposal keeps "One independent read of the prompt" at Medium but does not count its output. The comparison uses two counting rules.

### 4.4 autonomy (16 checked, 16 exact)

04:5; 01:47 quote; template:14; 01:70; 04:80 "the agent will execute without doubt and checking"; `examples:34` "hit the scope gate"; 03:27 quote; template:88 and :90; template:67; `consolidated-audit.template.md:13`; 06:40 quote; `templates/README.md:19` "from the source project's pattern"; template sizes 5,493 and 2,634 bytes; playbook lines 15, 18, 74, 76, 98; adopter decision-log:87 and process guide:240; adopter session-log quotes (A5).

Statements that do not match their source:

- U-a. Section 4: a false precondition is "the one behind four or five of the eight adopter events". Two of those events, #262 and #319, were stops at §6.4 Checkpoint D and at a §7 acceptance count (A5). By the proposal's own rule ("Which check is which is decided by where the producer puts it") these are result checks.
- U-b. Section 2 item 3 lists the 14 constraints with no incident. Simplify 1 then also removes preamble rule 4 ("If an instruction seems wrong, STOP and flag it", template:17), which is C04. The inventory classes C04 as having an incident (04:80). The proposal gives no reason for dropping it.

## 5. Contradictions inside each proposal

Only items I checked against the proposal text and, where marked, by probe.

### subtract

- SU1. Section 4 drops compile-before-dispatch as settled ("Gate 5 ... D together with code in prompts") and drops assume section 6 ("sections 1 and 6 go"). Section 12 lists "Intent tasks at HIGH tier, no finished code in the task" as unproven (U2). Section 13 question 4 asks whether code in the prompt is "kept as an option until U2 has run". If the answer is "kept", both drops must be undone.
- SU2. Result 5: "no PR edits a shared line". Section 5.4: the state file changes in a PR "that changes a target, a deployed build, a measurement". On a project where runtime steps deploy, each such step edits the target table. Two branches editing adjacent rows conflict (J1). Section 8 names only "the same deployment target" as the serial case.
- SU3. Section 6 step 3 makes repair without a cap a rule. Section 12 does not list it. Section 13 question 6 asks "How many repairs". The adopter's observed form is one (A2). This breaks the proposal's own rule that unobserved items are trials.
- SU4. Chapter 2 table: three roles; "A separate producer session returns on chapter 0's own trigger (00:20)". 00:20 reads "The task needs more than one step, or the prompt is longer than the change". Any phase has more than one step, so the trigger fires in the normal case and the role comes back.
- SU5. Section 11 item 10: "No judgment is needed to tell them apart". Section 6 step 3 keeps two stops that need judgment: "when an instruction seems wrong, when it cannot finish". Item 10 is true for check kinds only.
- SU6. Section 5.5 counts "stops per step by kind" from "git or the PR platform". Step 2 stops on a precondition before the PR is opened in step 4, and the step note exists only for a finished step. The proposal names no place where a precondition stop is recorded.
- SU7, control. Rule 4 of the kernel is to be "mechanical" through protected paths. J2 shows three ways it is not: an unlisted runner, an unprotected gate script, and (prototype only) a task without a protected block passing.

### parallel

- PA1. Section 15 row b: briefs are "one more commit per plan, not per step". Section 4: "A brief that needs step X is written, or confirmed, after X's record is on main", and step 4: "To widen the scope the operator edits the brief on main". Dependent briefs and scope changes are commits to `main` per step.
- PA2. Step 4: "The agent stops in three cases only". Step 3: a failing done-when command "is normal work: it fixes the code within scope". A done-when command that is itself wrong has no stop. Two adopter stops were of that kind (A5). Section 13 item 4 lists the missing repair limit as unproven but not the missing stop.
- PA3. Principle 3: "Derive, do not restate". M7: a decision met inside a step is written in the record, and the planner adds the log row "one commit later". That is a restated fact and a follow-up commit after the merge, which 02:13 (kept in section 7) warns against.
- PA4. Section 11 against D13 and D3 (items P-a and P-b above).
- PA5, control. Step 6: "A person or CI, not only the agent, runs the gate once on the PR head". J4: the branch copy of the gate can be replaced and then exits 0. The proposal does not say to run the base copy.

### agnostic

- AG1. Principle 4 and kernel rule N2: a check "cannot be edited by the party it checks". Section 11, change 4: "Patch for now". Under change 4 the agent writes the list the gate reads; the proposal's own probe P-self shows PASS after appending a path. The enforcement of N2 is open decision 1.
- AG2. Section 6 keeps "rule budget ... (05:52-64)". D12 drops 05:58, which is inside that range. Section 6 keeps "the in-PR rule (02:11-13)". D2, D4, D5 and D14 each remove a deliverable named at 02:11; only the state-file update remains, and D7 makes it conditional.
- AG3. The High tier keeps "Prescribed code allowed, run through the project toolchain first (05:46)". D6 deletes assume:38-41, the only template slot that records that the code was checked. A required check then has no record.
- AG4. Section 9, row "Fix a failing test": the mechanism is "Existing: the scope gate fails any path not in the list". The rule in the same row is about protected paths (S3). Section 12 item 2 says the protected mode is "Not built". The existing gate does not enforce the rule as stated.
- AG5. S9: "the three numbers of 07:34-38, each computed from the repository or the change platform". The first number is a ratio of sessions (07:36). Sessions are not in git; the adopter's row says "not recorded" (A3).
- AG6. S7 keeps the `Last verified` header line and per-row dates. The proposal admits the one-line conflict (section 15 item 18). J1 adds: adjacent rows conflict too.
- AG7. Items G-a to G-d in section 4.3.

### autonomy

- AU1. "Two stops, and only two", and step 11: the operator "sees that the checks are green for the head, and merges". Section 10 item 7: for a step that must change a protected path "The gate fails and lists the paths. The operator ... reads the list and merges". So one normal path ends in a merge on a failed gate. A gate that is overridden as routine is the guide's F-7 (05:29).
- AU2. Section 10 item 4: "Stop comments are on the PR platform, as they are today". Drop 8 removes the draft PR at start, and step 8 says "The agent opens the PR when its checks pass". A precondition stop (step 5) happens before any PR exists. Drop 6 removes the session log. The proposal keeps the KPI "Checkpoint saves" to count exactly these stops, with no recorded source.
- AU3. Drop 2 and drop 4 rest on "The task and its checks become protected paths". Open decision 2 asks whether the task file and supplied tests reach `main` before the branch is cut, and says "Only then can supplied checks be protected per step". Two settled drops depend on an open decision.
- AU4. Section 3: the agent is free to "write the code and the tests". Open decision 6 offers protecting existing tests. In the prototype a directory entry blocks every path under it; a new test file under a protected `tests/` fails (J3, and the proposal's own probe 4). The option that makes K17 mechanical removes the stated freedom.
- AU5. Items U-a and U-b in section 4.4: no stop for a defective result check, and rule 4 (template:17) removed.
- AU6, scope. The proposal says it does not solve parallel work (its section 9). Step 8 keeps "The changelog entry is in the PR". Judged against the author's request it is incomplete on its own. This is stated by the proposal, so it is a limit, not a contradiction.

## 6. Reliance on refuted or unverified findings

- Refuted claims: none used by any proposal. Parallel and agnostic say so explicitly and I found no counter-example. Subtract uses Claude-2 D6 only in the adjudicated narrow form (scope into 02:68).
- Overstated use of a confirmed finding: subtract on K48 (S-a). Autonomy and agnostic word the same point correctly ("no outcome data", "Its effect ... was not measured").
- K19 is cited by all four as resolved by "repair and rerun". The reconciliation notes that a repair does not cure a brittle exact count (reconciliation section 4, K19). All four also keep the counting advice of change 13, so the pair is sound. Repair alone would not be.
- All four rest on K46 to K49 for "v2's additions had not run". That is absence of evidence that an element works. It is not evidence that the element fails. Subtract's test treats the two alike where a mechanical check exists. Opinion: acceptable for paperwork, weaker for the Medium-tier prompt audit and for prescribed code at High tier, where no data exists either way (verify-carbon R7a).
- All adopter numbers come from one adoption in the author's own project. Every proposal says so.
- The "documents per step" comparisons (4, 3 to 4, 4 to 5 against 11 to 12) use slightly different counting rules and are design counts. Subtract and agnostic do not count the output of the pre-dispatch read they keep.
- Shared, not stated by any proposal (inference from A1, not run on a platform): the adopter squash-merges. Evidence that "names the commit" then names the branch head, which is not on `main` after the merge. K32 is the same class. A v3 text should say which commit the evidence names.

## 7. Where all four agree

Checked in the four texts:

1. Keep the one rule and chapter 0 as the base.
2. One task file per step in place of the three-file bundle. Per-project constants once in `AGENTS.md`.
3. Drop the agent-written PR audit with verdict and self-grades, the session log as a separate file, the handoff file and step N's edit of step N+1's handoff, the per-step setup-and-review file.
4. Two kinds of check, fixed by position in the task: a precondition stops; a failed result check after the agent's own edit is repaired and the same check is run again.
5. The agent may read any file. "nothing else" at 00:8 goes.
6. The list the gate reads must not be written by the agent. It is read from a committed file at the base.
7. Reviewer count per tier, decided in advance, floor one.
8. The version-equality precondition goes. Preconditions test what the step needs.
9. The 4.9 rules get a carrier in `AGENTS.md`; the rollback rule gets a line in the task.
10. The playbook is not adopted as a boot document; its extra review waves are refused. Four items are used: reversibility (0.7), checks out of the implementer's reach (III.3), no gating on self-certified prose (IV.3), state what was not checked (0.4).
11. Reconciled change 14's edit of README:9 ("working one step at a time") is not taken.

## 8. Where the proposals differ and the author must choose

| # | Question | Options |
| --- | --- | --- |
| 1 | How is scope enforced? | Permitted paths read from the brief at the merge-base, directory entries allowed (parallel). Protected paths per task (subtract). Protected paths per project (autonomy). Protected plus an advisory "expected area", exact list for prescribed steps (agnostic). J2 and J4: only the permitted list fails closed on an unlisted file. |
| 2 | How many repairs of a failed result check? | One, then stop (agnostic; the adopter's form). No cap (parallel, autonomy; subtract asks). |
| 3 | Which stops exist besides a false precondition? | Irreversible action only (autonomy). Path outside scope and operator action (parallel). "Instruction seems wrong" and "cannot finish" kept (subtract). Second failure of the same check, rule 4 kept (agnostic). |
| 4 | Prescribed code in the task? | Dropped with its compile gate (subtract). Allowed at High, compiled first (agnostic). Exception the producer justifies (autonomy). Open (parallel). |
| 5 | Where is the step's record? | A file in the branch (subtract, parallel). PR body or file, the project picks one (agnostic). PR report plus changelog entry plus the three-line note (autonomy). |
| 6 | Version and changelog per step? | At release (subtract, parallel, agnostic). Kept per step (autonomy). |
| 7 | Where is the deployed build per target recorded? | State-file row (subtract, agnostic; conflicts on adjacent rows, J1). Read from the target (parallel). |
| 8 | Who adds decision-log rows? | The step PR (subtract, agnostic; appends conflict). The planner with plan commits; the step writes the decision in its record (parallel). |
| 9 | Producer-side checks before dispatch? | High only, one read, one round (subtract). Medium one read, High audit of at most two rounds (agnostic). Tier table unchanged with the cap of change 8 (parallel, autonomy). |
| 10 | Producer contract and shipped lint rules? | Both dropped (subtract, agnostic). Both kept (parallel). Not addressed (autonomy). |
| 11 | When is the PR opened? | Draft PR before the precondition run (parallel). When the checks pass (autonomy). Unclear (subtract). Project routine (agnostic). |
| 12 | Who runs the gate, from which copy? | CI on every push, from the base copy (autonomy). A person or CI once on the head (parallel, subtract). Not settled (agnostic). |

## 9. Best ideas to graft

| From | Idea | Why |
| --- | --- | --- |
| parallel | Gate reads the permitted list from the brief at the merge-base (P4, P6). | Closes K02 with the shipped gate; fails closed on unlisted files (J4). |
| autonomy | Run the gate from the base copy, on the PR head, outside the agent's session (probe 5). | A replaced branch copy exits 0 in every design (J2, J4). |
| parallel, subtract | One record file per step replaces state-top edits, changelog entry, session log, handoff and agent audit. | The adopter edited two shared files in 25 of 25 merges (A1). |
| parallel | `Needs:` line plus precondition `test -f records/<dep>.md` in place of `cat VERSION`. | Works with squash merges; serial only where a dependency is declared. |
| agnostic | Tiers defined by reversibility; Low is the kernel. | Neutral across domains; settles which path a small change takes (K38). |
| agnostic | One repair of a failed result check, then stop. | The only observed form (PLAN-045); also stops on a defective check. |
| agnostic | Templates hold placeholders only; source practice moves to `examples/`, class by class. | 36 of 122 inventoried obstacles are template text. |
| subtract | The three-question test for every element: failure prevented, evidence, existing mechanical check. | A repeatable rule for deletion instead of case-by-case argument. |
| subtract | Per-phase numbers from git or the PR platform, own baseline, no targets. | The adopter's session ratio is "not recorded" (A3). |
| parallel | Deployed build is read from the target, not kept in a shared table row. | Removes the adjacent-row conflict (J1) and the K32 class. |

## 10. Recommended core (opinion)

Assemble v3 from these parts:

1. Text: chapter 0 as the spine, in agnostic's neutral wording (N1 to N13 corrected so that N7 is marked as new), with tiers by reversibility. Source-project practice moves to `examples/`.
2. Per step: one task file committed to `main` before the branch, one record file written in the PR. Constants once in `AGENTS.md`. No handoff, session log, agent audit, per-step setup file, per-step version bump or changelog edit. Version and changelog at release.
3. Scope: permitted paths read from the task at the merge-base, directory entries allowed. Protected-path mode only as a labelled trial.
4. Checks: a precondition stops. A failed result check is repaired once, then stops. "An instruction seems wrong: stop" stays. The gate, build and acceptance commands run on the PR head, by CI or the operator, with the gate taken from the base.
5. State file: slow facts only; no per-step lines; the deployed build is read from the target.
6. Reviewer count per tier in advance. Prescribed code stays an option at High tier with the compile check until the trial of 04:95 has run.
7. Reconciled changes 1, 3, 5, 11, 12, 13 and 15 apply; 2 and 10 apply without the VERSION line and the contract rule.
8. Before the text says "steps can run in parallel", run one phase with two independent steps in flight and count conflicted files per merge and stops by kind.

Each part above exists in at least one proposal. Nothing is added by me.

## 11. Limits

- One reader, one pass. No second checker saw this report.
- I sampled references; I did not check every one. 63 references checked across the four proposals.
- My probes use toy repositories. They show how the gate forms behave. They do not show how often an agent would do what the probes do.
- I did not rerun the proposals' own merge probes.
- Scores are judgment. The speed scores have no measurement behind them, because nobody measured speed.
- I did not read other branches or `/home/user/Planning-Workflow`.
