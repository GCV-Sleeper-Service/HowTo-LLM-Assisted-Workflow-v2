# Judge report, speed and parallel work: four proposals for v3

Label: judge:speed. Date: 2026-12-24. Guide at `450c446` (v2.3.1). Adopter at `4f7384f`. Read-only on the guide, the audits, the inputs and the adopter. Scratch: `/tmp/claude-0/s/983388445139/scratchpad/wf/judge-speed/`.

Judged: `OUT/design-subtract.md`, `OUT/design-parallel.md`, `OUT/design-agnostic.md`, `OUT/design-autonomy.md`, each read in full. Guide read by me for this report: README, chapters 00, 02, 04, 05, 06 in full, 01:41-79, 03:1-75, `templates/agent-prompt.template.md`, `templates/setup-and-review.template.md`, `templates/planning-assumption-audit.md`, `templates/CURRENT-STATE.template.md:1-50`, and reconciled changes 4 to 8 and 12 to 17.

Short names: `template` = `templates/agent-prompt.template.md`; `setup` = `templates/setup-and-review.template.md`; `assume` = `templates/planning-assumption-audit.md`; `state` = `templates/CURRENT-STATE.template.md`; `02:62` = chapter file `02-...md`, line 62.

## 1. Result in brief

1. All four proposals cut the paperwork of one step from 11 or 12 documents to 3 to 7. Three of them (subtract, parallel, agnostic) also remove the shared-file edits that make two steps collide. Autonomy does not, and says so in its section 9.
2. For a small change, the gain against chapter 0 of v2.3.1 is small. Chapter 0 already needs about 4 human actions, 2 sessions and 5 to 6 documents (00:7-14). The proposals need 3 to 5 human actions, 3 sessions and 3 to 6 documents. The real gain for a small change is against the full method at Low tier (8 human actions, 7 sessions, 11 documents) and in the removal of the question which of the two paths applies.
3. For a risky change, human actions fall from 11 to 7 or 8 in subtract and agnostic and to 9 or 10 in autonomy. In parallel they stay at 11 when a sibling step merges first. Documents fall from 12 to 5 to 7 in all four. Agent sessions barely move (9 against 8 or 9), because reviewers and auditors make up most of them and all four proposals leave the reviewer count to the project.
4. Three human steps remain in every proposal and none of them is solved: the task text must be approved and on `main` before the branch is cut; external reviewers are started by hand where the platform does not start them; the human merges. Subtract, parallel and agnostic need the first for every step; autonomy needs it for checks a task supplies. Its route is an open decision in all four.
5. No proposal measured speed. Every count below is a count of what the text asks for, under assumptions I state. Operator time was not recorded on the adopter (autonomy section 8, item 8; I did not check this myself).
6. Best single proposal for this lens: subtract. It is not complete: it needs parallel's handling of the deployed build, autonomy's rule about where the gate runs from, and agnostic's tier definition.

## 2. What I checked myself

| Probe | What I ran (throwaway repositories in scratch, git 2.43.0) | Result |
| --- | --- | --- |
| T | `bash tests/run-tests.sh` on a copy of the guide's `templates/` and `tests/`, and on copies with the patched gate of subtract (33 changed lines), autonomy (35) and parallel (4) | 31 passed, 0 failed, four times |
| J1 | Two task files on `main`; two branches with disjoint code, each adds only its own note file; A is squash-merged, B takes `main` | `git merge-tree` exit 0, merge exit 0, 0 unmerged files |
| J2 | Same, but each branch also bumps `VERSION` and puts a changelog entry at the head (the form autonomy keeps) | Both bump to 1.0.1: conflict in `CHANGELOG.md`. B bumps to 1.0.2: conflict in `CHANGELOG.md` and `VERSION` |
| J3 | State file with a table of deployment targets, each row holding its deployed build. Step A updates the row of one target, step B the row of another | Rows next to each other: conflict, exit 1. One or two unchanged rows between them: exit 0. Only one step edits the table: exit 0 |
| J4 | Each branch appends one row to a decision log, ids without counters | Conflict, exit 1 |
| J5 | A file in the branch that records "checks ran at `<HEAD>`", then committed | Recorded commit and new head differ. A committed file cannot name the commit that contains it |
| J6 | Subtract's gate prototype (`--task`), my own repository: free edit plus a new file; an existing test that the task does not name replaced by `assert True`; the named acceptance test replaced by `assert True` | exit 0; exit 0; exit 1. With the marker in the task file mistyped (`<!-- protected paths -->`): exit 0 in all three cases, so the prototype passes when it finds no list |
| A | Adopter `Docs/development-process-guide.md:240`; `Docs/decisions/decision-log.md:69` (PLAN-027), `:65` (PLAN-023), `:87` (PLAN-045) | One repair of a checkpoint that fails on the agent's own edit is in force. The coding agent starts the inline review round itself after `gh pr ready` (PLAN-027, 2026-11-16). External reviews A and C "run side b[y side]", C optional on LOW (PLAN-023). I read the decision rows, not the PRs that followed them |

Not checked by me: anything on a real project, a PR platform, CI or hardware. The counts of the ceremony inventory (11 to 12 documents, 52 blocks) and the adopter metrics are taken from `OUT/inventory-ceremony.md` and `OUT/metrics-adopter.md`. I read the guide lines they cite for the per-step counts I use.

## 3. The scenario and the counting rules

Two people, P1 and P2. Two steps in flight at the same time, cut from the same `main`, with disjoint code and no declared dependency.

- Step S, small: Low tier, undone by a revert, no deployment.
- Step R, risky: High tier, a data migration with a deployment to one test target and a production action at the end.
- S merges first. R is still open when S merges.

Counting rules (mine; the guide and the proposals do not count this way):

- **Human action**: one discrete act a person must do for this step on the path with no stop and one review round. Reading the reviews and deciding counts as one act together with the merge.
- **Agent session**: one LLM session started for this step. The planner's phase plan is not counted. The session that writes the task or prompt is counted as 1.
- **Artifact**: a document written or updated for the step. Code, tests and reviewer outputs are not counted.
- **Wait**: a point where the step cannot go on until a person acts, or until another step merges. Waiting for CI or for an automatic reviewer is not counted.

Assumptions, the same for every proposal, so that differences come from structure:

- Reviewers: all four proposals leave the count per tier to the project (reconciled change 12). I use 1 automatic inline reviewer at Low and the source project's five at High (3 inline that start by themselves on "ready", 06:15; 2 external, each started by hand, 06:16-17). v2.3.1 as written uses five at every tier (02:62).
- The project has CI that runs the gate on the PR head. Without CI, subtract, parallel and autonomy each add one human action per head (the operator runs the gate). Agnostic adds none, because it asks nobody but the agent to run the gate (section 6.3 below).
- Route of the task file to `main`: one act by the operator (approve and commit). If the project's `main` accepts only pull requests, this is one more PR and one more merge per step in subtract, parallel and (under its open decision 1) agnostic.

## 4. v2.3.1 as written

### 4.1 Small change by chapter 0 (00:7-14)

| | Count | Source |
| --- | --- | --- |
| Human actions | 4: write "done" and the criteria (00:7, 00:9); give the agent its context (00:8); get the review (00:11); read it and merge (00:13) | 3 if the reviewer starts by itself |
| Agent sessions | 2: coding, one reviewer | 00:10-11 |
| Artifacts | 5 to 6: done and criteria, PR body, state-file update, changelog entry, three-line note, decision line when one was made; plus the assessment | 00:12-14; `OUT/inventory-ceremony.md` 4.2 |
| Waits | 3: start, review, merge | |
| With S and R in flight | Both PRs edit the state file and the changelog (00:13). "If the state file is older than the last change, refresh it first" (00:8) | J2 for the changelog; `OUT/inventory-serialization.md` scenario P for the state file |

The guide does not say whether a project on the full method may use chapter 0 for a small change (00:3 says "a small change, a prototype, or a first try"; the tier table 02:58 gives Low a full bundle). This is K38.

### 4.2 Small change by the full method at Low tier

| | Count | Source |
| --- | --- | --- |
| Human actions | 8: approve the bundle (01:60); paste Block A; paste the prompt (setup:3, setup:5); paste the fixed line after the inline reviews (06:23); start external review 1 with Block B (06:16; setup:3); start external review 2 (06:17); read every review (01:61) and merge (01:63), counted as one; tag (template:135; 02:41) | Not counted because not stated: committing the bundle (K25) and handing the external findings to the agent |
| Agent sessions | 7: producer 1, coding 1, reviewers 5 | 02:20-22; 02:62. The guide's own estimate is 7 to 8 (01:43) |
| Artifacts | 11 (9 to 11) | `OUT/inventory-ceremony.md` 4.2 |
| Waits | 7: previous step merged (template:46-47; 03:64); approval; start; fixed line; external 1; external 2; merge | |
| Stops | Any failed checkpoint, including one that fails on the agent's own edit (template:88-90); a path outside the list (template:103-106) | |

### 4.3 Risky change by the full method at High tier

| | Count | Source |
| --- | --- | --- |
| Human actions | 11: the 8 above, plus starting two auditors (02:60; 05:47), plus the production release, "a separate, human decision" (04:115) | Plus hardware tests the agent cannot run (01:62), when they apply. Who reconciles the two audits is not stated |
| Agent sessions | 9: producer 1, auditors 2, coding 1, reviewers 5 | The scratch compile of 05:46 is done in the producer session |
| Artifacts | 12 (10 to 14) | `OUT/inventory-ceremony.md` 4.2 |
| Waits | 9: the 7 above plus the audits and the production release | The audit loop has no end rule (K24) |
| Stops | As at Low. The rollback rule has no carrier in a template (04:117; K39) | |

### 4.4 S and R in flight under v2.3.1

Not possible without hand work. With the templates as written, two concurrent step PRs conflict in 3 to 4 shared files and the `VERSION` gate of the second fails after the first merges, or fails until it merges (`OUT/inventory-serialization.md`, scenarios P and S; my J2 repeats the changelog and version part). The guide does not claim otherwise: README:83 leaves "concurrent changes" to large teams.

## 5. The same two steps under each proposal

Each row is my count from the proposal's own step description: subtract section 6, parallel section 4, agnostic section 10, autonomy section 5.

### 5.1 Step S, small change

| | subtract | parallel | agnostic | autonomy |
| --- | --- | --- | --- | --- |
| Human actions | 4: approve task; commit it to `main`; give the path; read and merge | 5: approve brief; commit it to `main`; start agent; say "reviews are in" (its section 10, last row); merge | 3 to 4: approve the prompt (01:60; the proposal does not mention it); commit it, if its home is the target branch (open decision 1); give the path; read, check the record, merge | 4: approve task; give it to the agent; read and merge; tag (version per step is kept) |
| Agent sessions | 3 | 3 | 3 | 3 |
| Artifacts | 4: task, PR body, step note, assessment | 4: brief, record, PR body, assessment | 3: prompt, record, assessment | 5 to 6: task, PR report, changelog entry with the three-line note, assessment, state-file line for the shipped version |
| Waits | 3 | 4 | 3 | 3 |
| Stops left | False precondition; reserved action; "an instruction seems wrong"; "cannot finish" | False precondition; a needed path not in scope; operator-only action | False precondition; second failure of the same result check; unfixed high finding; irreversible action | False precondition; action that a revert of the branch does not undo |

### 5.2 Step R, risky change

| | subtract | parallel | agnostic | autonomy |
| --- | --- | --- | --- | --- |
| Human actions | 8: approve task; start the one reader of the task; commit to `main`; give the path; go for the reserved action; start externals 1 and 2; read and merge | 11: start auditors 1 and 2 (02:60 unchanged); approve brief; commit it to `main`; start agent; go for the operator action; start externals 1 and 2; "reviews are in"; have the branch take `main` and the checks run again after S merged; merge. 10 when no sibling merges first | 7 to 8: start the audit; approve the prompt; commit it, if its home is the target branch; give the path; do the irreversible action; start externals 1 and 2; read and merge. One more with a second audit round | 9: approve; start auditors 1 and 2; give the task; go for the production release; start externals 1 and 2; read and merge; tag. 10 with the conflict after S merged |
| Agent sessions | 8: planner 1, reader 1, coding 1, reviewers 5 | 9: producer 1, auditors 2, coding 1, reviewers 5 | 8 to 9: producer 1, auditor 1 (up to 2 rounds), coding 1, reviewers 5 | 9: producer 1, auditors 2, coding 1, reviewers 5 |
| Artifacts | 5: task, PR body, step note, assessment, state-file row for the deployed build | 5: brief, reconciled audit, record, PR body, assessment | 5: prompt, audit, record, assessment, state-file line | 6 to 7: task, reconciled audit, PR report, changelog with note, assessment, state-file line |
| Waits | 6: task read; task on `main`; start; reserved action; externals; merge | 8: audits; brief on `main`; start; operator action; externals; "reviews are in"; sync after S; merge | 6 to 7: audit (1 or 2); prompt committed; start; irreversible action; externals; merge | 6: approval; audits; start; gated action; externals; merge. 7 with the conflict |

### 5.3 What happens to R when S merges first

| Proposal | Effect on R | Checked |
| --- | --- | --- |
| subtract | None for this pair. R's gate runs again only when R gets a new head | J1 |
| parallel | R must take `main` and pass the gate and the done-when commands on the new head before it may merge (its section 4, step 8; section 6, item 2). Whether R's target evidence must be retaken is its open decision 3 | Its P3 ran with this sync each time |
| agnostic | None for this pair. If both steps run verification, both edit the `Last verified` line (its S7 risk; its section 15, row 18) | Not run by me |
| autonomy | Conflict in the changelog, and in `VERSION` when the two steps planned different versions. Someone resolves it and renumbers | J2 |

If S also deployed, to a second target, then under subtract, agnostic and autonomy both steps would edit the targets table of the state file (state:43 has a "Deployed build" cell per target). Rows next to each other conflict; rows with an unchanged row between them merge (J3). Parallel avoids the edit: "The deployed build is read from the target, not from a shared table cell" (its section 5, last row).

### 5.4 Summary of the counts

| | Human actions S / R | Sessions S / R | Artifacts S / R | Waits S / R |
| --- | --- | --- | --- | --- |
| v2.3.1 chapter 0 | 4 / not offered for a risky change (00:3) | 2 | 5-6 | 3 |
| v2.3.1 full method | 8 / 11 | 7 / 9 | 11 / 12 | 7 / 9 |
| subtract | 4 / 8 | 3 / 8 | 4 / 5 | 3 / 6 |
| parallel | 5 / 10-11 | 3 / 9 | 4 / 5 | 4 / 8 |
| agnostic | 3-4 / 7-8 | 3 / 8-9 | 3 / 5 | 3 / 6-7 |
| autonomy | 4 / 9-10 | 3 / 9 | 5-6 / 6-7 | 3 / 6-7 |

Reading of the table (opinion):

- The drop in artifacts is the large and certain effect: 11 or 12 down to 3 to 6.
- The drop in human actions at High is moderate in subtract and agnostic and absent in parallel. About half of what remains is review and audit starts, which follow from counts the project sets.
- Agnostic's lower human count comes partly from what it leaves out: it names no approval of the prompt by the operator and no run of the gate outside the agent's session. With both added its count is the same as subtract's.
- Parallel has the highest count of the four because it keeps the two auditors, adds the sync before merge and keeps a human signal that reviews are in. It buys the strongest scope control with that.

## 6. Remaining stops that need the human

### 6.1 In all four proposals

1. **The task text approved and on `main` before the branch is cut.** All four need it so that the gate reads a list the agent did not write (subtract P1 and open decision 2; parallel section 4 and 15b; agnostic open decision 1; autonomy open decision 2). None settles who commits and how, with `main` protected (04:114). In v2.3.1 the bundle also needs a home, and that is unsaid too (K25). If the route is a pull request, each step costs a second PR.
2. **A false precondition.** Stop, report, the operator decides. Kept by all four. Supported by the guide (04:80) and by the adopter rule at `development-process-guide.md:240`.
3. **An action that cannot be undone, or a production target.** Kept by all four (04:115, 04:117).
4. **External reviewers started by hand**, where the platform does not start them. 2 per step under my assumption. No proposal removes it. The guide's only lever is a script (06:21).
5. **Reading the reviews and merging.** A premise of the guide (README:9, 01:61, 01:63).
6. **A HIGH finding the agent declines** goes to the operator in subtract (section 4, assess-then-fix row), agnostic (S4) and autonomy (section 4). Parallel has no such line for PR reviews.

### 6.2 Only in some

| Stop | Where | Note |
| --- | --- | --- |
| A needed path is not in the scope list | parallel (section 4, step 4) | The cure is an operator edit of the brief on `main` and a sync of the branch (its P6). The one scope incident the guide cites is a false stop of this kind (04:74) |
| Second failure of the same result check | agnostic (S2) | This is the adopter's form (one repair) |
| The owner says when reviews are in | parallel (section 10, last row) | The adopter gave this to the coding agent on 2026-11-16 (PLAN-027). Parallel lists it as a trial |
| The operator runs the gate on the head when there is no CI | subtract, parallel, autonomy | Agnostic has no such run |
| Hand resolution of a conflict in the changelog, version or state file | autonomy (its section 9) | J2 |
| "An instruction seems wrong", "cannot finish" | subtract (section 6, step 3) | Kept from template:17-18 |

### 6.3 A stop that agnostic removes without replacing

Agnostic's step description has the agent run the gate and write the output into the record (section 10, step 4). The operator "checks that the record names the head" (step 6). No one else runs the gate. Its own probe P-self shows the shipped gate passes when the agent adds a path to the list, and its section 11 keeps reconciled change 4 "for now", under which the agent still writes the list. Its kernel rule N2 says "The worker cannot edit those checks". As proposed, nothing enforces N2.

## 7. Remaining serial dependencies

| Dependency | subtract | parallel | agnostic | autonomy |
| --- | --- | --- | --- | --- |
| Real code dependency (the task is written after the step it needs has merged) | stays | stays, declared as `Needs` and tested by a presence check (its P7) | stays, declared as "Depends on" | stays |
| Human merge, one at a time | stays | stays | stays | stays |
| One deployment target shared by two steps | stays, untested | stays; the hold is the open PR whose brief names the target, untested | stays, untested | stays, untested; whether a go is needed per deploy is its open decision 4 |
| Version and changelog edited in each PR | removed | removed | removed | **stays** (its section 9; J2) |
| State-file lines every PR rewrites | removed | removed | removed, except `Last verified` when two PRs both verify | plan lines move to the operator; the shipped version line stays with the agent (its simplify 9) |
| Deployed build recorded per target in the state file | stays (its 5.4); conflicts only for rows next to each other (J3) | removed (its M9) | stays (its S7 keeps state:39-45); same limit (J3) | stays; same limit |
| Decision log, one appended row | stays (its section 8; J4) | moved to plan commits, which puts a decision made in a step into a later commit (its M7) | stays (J4) | not treated |
| Next step's handoff written by this step | removed | removed | removed | removed |
| Branch must contain current `main` before merge | no | **added** (section 4, step 8) | no | no |
| Reviews in a fixed order | moved to examples | removed (D14) | "start together" | not treated |
| Operator attention: 30 to 60 minutes of review orchestration per step at five reviewers (01:54) | stays | stays, and named as the possible limit (its section 6, item 8) | stays | stays |

One of these deserves a decision by the author, not a default, and one is smaller than it looks:

- **Sync before merge (parallel).** It is the one new serial rule in any proposal. With N steps open, each merge sends every other open step through a sync and a second run of its checks. The reason given is sound ("Otherwise the merged result is unchecked output", its section 6, item 2), but the other three accept a merge on the checks of the PR head. v2.3.1 has no rule either way.
- **Deployed build in the state file.** On a project where most code steps deploy to a target (the adopter is one: its `AGENTS.md` names four boards), "the state file changes only when a fact changes" still means most code steps edit one table. Two steps that deploy to the same target are serial anyway. Two steps on different targets conflict only when their rows are next to each other (J3). So this is a small residue, and parallel's form removes it at no cost.

## 8. Scores

0 to 10, higher is better. These are my judgments. The reasons are in sections 5 to 7 and 9.

| Proposal | consistency | speed | applicability | control retained | simplicity | evidence |
| --- | --- | --- | --- | --- | --- | --- |
| subtract | 7 | 8 | 8 | 7 | 9 | 7 |
| parallel | 6 | 6 | 7 | 9 | 7 | 8 |
| agnostic | 6 | 7 | 9 | 5 | 6 | 7 |
| autonomy | 7 | 5 | 6 | 8 | 7 | 8 |

- **subtract.** Fewest moving parts that still enforce the rule: one task file, a gate that fails when a named check changes (its P1; my J6 repeats it), four per-step texts. Loses points on control because an existing test that the task does not name can be weakened and the gate passes (J6; the proposal says so in its section 11, item 3), and because the consolidated audit and the closed list go without a trial (its U1, U6). Consistency: three tensions, section 9.
- **parallel.** The only one whose gate closes both K02 and K17 by mechanism: the allowed list is read from the merge-base, so an added path and a weakened existing test both fail (its P4, P5). It pays for that with the scope stop, the sync rule, two auditors at High and a human signal for reviews. Best evidence on the cause of serial work: 25 of 25 adopter merges edited the state file and the decision log (its P2; not rerun by me).
- **agnostic.** Best on broad use: every source-project practice gets a neutral mechanism or leaves, templates keep placeholders, Low tier is the kernel. Weakest on control as written: N2 has no carrier (section 6.3). Thirteen kernel rules, two scope modes and two prompt styles make it the least simple. Its own section 15, row 18, admits one rule that leaves a residue.
- **autonomy.** Strongest reasoning on what the agent may do and the only one that found that the gate must be run from the base copy (its probe 5). For this lens it scores low on speed because two steps in flight still conflict (J2), which it states in its section 9. It does not claim to be a whole design.

## 9. Flaws I checked

### subtract

1. "Two steps with no code dependency can run and merge in any order, because no PR edits a shared line" (section 1, item 5) is too wide. A step that deploys edits "a deployed build" in the state file (5.4). Two such steps on different targets conflict when their rows are next to each other (J3). A small residue.
2. The gate prototype passes when the protected block is absent or its marker is mistyped (J6). In the guide's terms this is F-7: the gate ran, it did not enforce. The fix is one line (exit 2 when no list is found). It is a defect of the prototype, not of the idea.
3. Only tests the task names are protected. Any other existing test can be weakened and the gate passes (J6). The proposal states this and relies on reviewers.
4. Every step needs an operator commit to `main` before it starts (section 6, step 1). The route is open decision 2. With a `main` that accepts only PRs this is a second PR per step.

### parallel

1. Sync before merge is a new serial rule (section 4, step 8). It is not in its list of unproven items, and its P3 ran with the sync, so the probe does not show what happens without it.
2. The closed list stays, and existing tests are outside it unless the step is about them (section 4, part 4). A needed path outside the list stops the agent and needs an operator commit to `main` (step 4; P6). The guide's one cited scope incident is a stop of this kind (04:74).
3. High tier keeps two auditors, reconciled (section 4, last paragraph). With the brief commit, the sync and the "reviews are in" signal the risky step has 11 human actions by my count, the same as v2.3.1.
4. A decision made inside a step reaches the decision log in a later plan commit (M7). That is documentation after the merge, which 02:13 names as the drift the in-PR rule prevents.

### agnostic

1. N2 has no enforcement (section 6.3 above). The deny mode it needs is "Not built" (its section 12, item 2).
2. The operator "checks that the record names the head" (section 10, step 6). If the record is a file in the branch, which open decision 2 allows, this cannot be true (J5).
3. `Last verified` stays as one shared line. Two PRs that both verify conflict. The proposal names it (S7; section 15, row 18) and keeps it.
4. D6 deletes assume:38-41, the only template lines that record the compile check of prescribed code, while High tier keeps that check (section 4, tier table). A kept rule loses its carrier, as in K39.

### autonomy

1. Two open steps still conflict in the changelog and the version (its section 9; J2). For a team working on two steps at once this proposal alone does not deliver.
2. A step whose purpose is to change a protected path is merged on a failing gate (section 10, row 7), while step 11 of section 5 says the operator "sees that the checks are green for the head, and merges".
3. Checks on the PR head by CI are a precondition of the design (section 5, inputs). The guide ships no CI job (its section 8, item 6). Without CI the operator runs build, tests, lint and the gate on every head.
4. The protected list is one file for the project. Tests a task supplies are protected only if the task and its tests are on `main` before the branch (its open decision 2). Until that is settled, per-step acceptance checks are not covered.

## 10. Contradictions inside the proposals

| # | Proposal | Statement 1 | Statement 2 |
| --- | --- | --- | --- |
| 1 | subtract | Section 11, item 8: "The agent's own run is never the record." | Section 6, step 4: the PR body holds "the evidence from the running system", which the agent collects (kernel rule 6; 04:97-103 kept). For a device or a live service the agent's run is the record |
| 2 | subtract | Section 4: intent and acceptance is "K as the one style"; gate 5 (compile before dispatch) is dropped "together with code in prompts" | Section 13, decision 4: "Is code in the prompt removed now for HIGH steps, or kept as an option until U2 has run?" If it is kept, gate 5 has to stay |
| 3 | subtract | Section 1, item 5: "no PR edits a shared line" | Section 5.4: the state file changes in a PR that changes "a deployed build"; section 8: decision-log lines still conflict |
| 4 | parallel | Section 4: "After merge: issues close. Nothing else." | M7: "A decision made inside a step lands one commit later" |
| 5 | parallel | Section 11: reconciled change 16 applies "unchanged" | D13 drops the KPI table of the state file (state-t:67-74). Change 16 adds three rows to that table |
| 6 | parallel | Principle 7: "The brief and the record are the only per-step files" | Section 4: "plus the producer-side bundle audit at Medium and High tier" |
| 7 | agnostic | N2: "The worker cannot edit those checks" | Section 11: change 4 is a "Patch for now"; probe P-self: the agent appends a path to the list and the gate passes |
| 8 | agnostic | Section 11: change 17 "Apply as written" (it edits state:10) | D7 drops state:10-11 |
| 9 | agnostic | Section 4: High tier keeps prescribed code "run through the project toolchain first (05:46)" | D6 deletes assume:38-41, the checkbox that records that run |
| 10 | autonomy | Section 5, step 11: the operator "sees that the checks are green for the head, and merges" | Section 10, row 7: "The gate fails and lists the paths. The operator ... reads the list and merges" |
| 11 | autonomy | Section 4: "Which check is which is decided by where the producer puts it in the task" | Section 3: with supplied code, "If it does not build or a check fails, that is a false precondition of the task, so the agent stops". A result check then stops in one task and is repaired in another |

None of these breaks a proposal. Numbers 1, 7 and 10 touch the one rule and need a sentence in v3. Numbers 5, 6, 8 are bookkeeping.

## 11. Where the proposals give different answers

The author must choose. I give my preference only where a probe or the adopter supports it.

1. **Scope control.** A closed list with directory entries, read from the merge-base (parallel). Protected paths named per task (subtract). One protected list for the project (autonomy). Both, by prompt style (agnostic). Nothing observed favours one; the closed list is the only form a project has run.
2. **Repair of a failed result check.** No stated limit (autonomy; parallel as a trial). One repair, then stop (agnostic). Open (subtract, decision 6). One repair is the form the adopter runs.
3. **Version and changelog.** At release (subtract, parallel, agnostic). In every step PR (autonomy). J2 shows the second form conflicts.
4. **Sync before merge.** Required (parallel). Not required; checks count on the PR head (subtract, agnostic, autonomy).
5. **Home of the step's record.** Note file plus PR body (subtract). Record file plus PR body (parallel). One home, body or file (agnostic). PR report plus changelog entry and note (autonomy).
6. **Finished code in the task at High tier.** Dropped (subtract). Allowed, checked by the toolchain (agnostic). An exception the producer justifies (autonomy). Open (parallel, decision 6). The guide asks for a trial (04:95).
7. **Check of the task before a High step.** One reader, one round (subtract). One audit, at most two rounds (agnostic). Two auditors, reconciled, capped (parallel, autonomy).
8. **Deployed build per target.** A state-file row (subtract, agnostic, autonomy). Read from the target (parallel). J3: the first form conflicts when two steps change rows next to each other.
9. **Who runs the gate that counts.** CI or the operator, from the base copy, on every head (autonomy). A person or CI once (parallel, subtract). The agent (agnostic).
10. **Decision log.** A line in the step's PR (subtract, agnostic). Rows with plan commits (parallel).

## 12. Ideas worth carrying into one v3

| # | From | Idea | Why |
| --- | --- | --- | --- |
| 1 | subtract | One task file of five blocks; everything constant per project written once in `AGENTS.md` | Removes 2 of 3 bundle files and the paste ritual. `templates/README.md:19` already requires `AGENTS.md` |
| 2 | parallel | A step PR adds its own files and edits no line another step PR edits; version and changelog at release | The measured cause of serial work: 3 to 4 conflicted files per pair under v2.3.1; 0 in J1 |
| 3 | autonomy | The gate reads its list from the merge-base and is run from the base copy, on the PR head | Closes K02 without a new artifact. Its probe 5: a branch can replace the gate script |
| 4 | autonomy, subtract | Two kinds of check by position: preconditions stop, result checks are repaired and rerun unchanged | Removes the stops on the agent's own slips. The adopter runs the one-repair form (PLAN-045) |
| 5 | parallel | The deployed build is read from the target, not kept in a state-file cell | Removes the last per-step edit of a shared file for steps that deploy; J3 shows the conflict it avoids |
| 6 | agnostic | Low tier is the kernel; Medium and High add named items; the tier is set by whether a revert undoes the step | Settles which path a small change takes (K38) and gives non-embedded projects a criterion |
| 7 | parallel | `Needs` line plus a presence check, so a step waits only for what its brief names | Replaces the `VERSION` gate and the handoff chain with one line and one command (its P7) |
| 8 | autonomy | Two stops only: a false precondition, and an action a revert of the branch does not undo | One rule the agent can apply without judging what kind of failure it sees |
| 9 | agnostic | Templates hold placeholders; each source-project practice moves to `examples/` with its neutral mechanism left in place | 36 of 122 obstacles to broad use sit in templates that adopters copy (applicability inventory) |
| 10 | subtract | The step note says what the agent did beyond the task and what it did not check; no verdict, no self-grade | Replaces session log, audit and handoff carry-forward with one short file that has a reader |

Two adopter facts that support items no proposal claimed as observed: the coding agent starts the inline review round itself (PLAN-027), and the two external reviews run side by side (PLAN-023). Both remove waits that v2.3.1 writes down (06:23; 06:16-17). I read the decision rows only.

## 13. The v3 I would assemble (opinion)

Base: subtract's shape. Chapter 0 becomes the method. One task file per step: goal and done, tier and limits, preconditions, acceptance, protected paths. Project constants once in `AGENTS.md`. Per step: task, PR body, step note, assessment comment.

Parallel work: parallel's rule that no step PR edits a line another step PR edits. Version and changelog at release. A `Needs` line with a presence check replaces the `VERSION` gate. The deployed build is read from the target. The decision-log line stays in the step's PR; the rare two-line conflict is resolved by hand.

Control: autonomy's gate rules. The list is read from the merge-base, the gate runs from the base copy on the PR head, and it exits non-zero when it finds no list.

Agent: preconditions stop; result checks get one repair, then stop (the adopter's form). Stops otherwise only before an action a revert does not undo.

Tiers: agnostic's. Low is the kernel. High adds one independent read of the task, a rehearsed rollback and the operator's go.

No sync-before-merge rule. Trials, not rules: protected paths in place of the closed list, intent tasks at High, two steps in flight.

Expected counts for this assembly under the assumptions of section 3: step S 4 human actions, 3 sessions, 4 artifacts, 3 waits; step R 8 human actions, 8 sessions, 4 artifacts (no state-file row), 6 waits. Against v2.3.1 full method: 8 / 7 / 11 / 7 and 11 / 9 / 12 / 9.

What this assembly does not fix: the route of the task file to `main`; reviewer starts by hand; the operator's reading time. The first needs the author's decision. The second and third are the guide's premise.

## 14. Limits

- One reader, one pass. No second checker saw this report.
- The counts are design counts under stated assumptions. A different reviewer assumption changes the High rows by the same amount in every column and does not change the order.
- "Human action" and "wait" are my definitions. Two readers could split or join acts differently by one or two per row.
- My probes use toy repositories with squash merges of the first step and a plain merge of `main` into the second.
- I did not rerun the other agents' probes except the test suite on their patched gates and J6 on subtract's gate.
- I did not read other branches or `/home/user/Planning-Workflow`.
