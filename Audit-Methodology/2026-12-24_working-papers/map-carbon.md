# Map of the Carbon audit onto the reconciliation (label map:carbon)

Date: 2026-12-24. Author: Claude (Anthropic), one specialist agent in a multi-agent review. Read-only work.

Inputs read in full:
- `/home/user/audit-branch/Audit-Methodology/2026-12-23_reconciliation-report.md` (clusters K01-K60, section 4 "not taken", section 5 dropped claims, section 6 unverified).
- `/home/user/audit-branch/Audit-Methodology/2026-12-23_reconciled-recommendations.md` (changes 1-17, "Confirmed, but no edit").
- `/home/user/audit-work/inputs/Carbon-1-pitfalls-and-reasoning-shackles.md` and `/home/user/audit-work/inputs/Carbon-2-recommendations-and-improvements.md`.

## 1. What this file is and is not

This file only maps. It does not judge whether a Carbon claim is true. "same" means the reconciliation holds the same point, not that I re-verified it. References such as `03:49`, `template:58` and `setup:32` follow the reconciliation's convention (guide at `450c446`); they are the locations Carbon cites, copied from its links.

The few things I checked myself against the guide at `450c446`, only to word a note correctly:
- Carbon cites `03:22` for the producer's reading budget. Line 22 is the planning budget; the producer budget ("about 20 K tokens plus the plan") is at `03:23`.
- Change 3's replacement L3 pattern, `see (the previous |v[0-9]+(\.[0-9]+)+ )?(prompt|step)([^[:alnum:]_]|$)` with `grep -niE`, still matches Carbon's sentence "See step 2 below for details." (count 1). So change 3 does not address GT-3.3b.
- `README.md:64` is the source of "one merged step per ~1.4 calendar days". I did not find "3-6 per day" in the README or chapters 00-07 (grep).
- `README.md:43`, `templates/README.md:11`, `templates/agent-prompt.template.md:58-61` and `:94-98`, `templates/CURRENT-STATE.template.md:3,10,74,78`, `templates/session-handoff.template.md:3,10` and `CHANGELOG.md:5-9` read as Carbon and the reconciliation quote them.

## 2. Conventions

- One row per atomic claim: 133 rows.
- Kinds: finding (Carbon-1 parts 1-3), numeric (numbers about the source project), self_rejected (Carbon's "Conservative Calibration"), recommendation (Carbon-2, each sub-bullet).
- `maps_to` lists every cluster or change that addresses the same subject. It is empty when relation is "new". Two rows (R0, R-W1) map to parts of the reconciliation that have no K or change number (rule 1; section 6), so their `maps_to` is empty although the relation is not "new".
- Relation for findings and numbers: same = the reconciliation confirmed the same point; narrower = Carbon claims less; broader = Carbon claims more than was confirmed (the note names the extra part); contradicts = the reconciliation refuted the point or rated it lower in a way that changes the conclusion; new = no cluster covers it.
- Relation for recommendations: same = the same edit was chosen (details may differ); narrower = Carbon's edit does less than the chosen change; broader = Carbon asks for more than, or something beside, the chosen change, and the reconciliation did not decline it; contradicts = the reconciliation explicitly did not take the fix (section 4, a "Leave ..." or "No ..." clause, "Confirmed, but no edit"), or chose a change that cannot coexist with it (the note says which case); new = no cluster or change addresses the subject.
- A severity difference alone does not change the relation. It is recorded in the note (Carbon rates RS-1, RS-2, RS-3, PF-2, PF-3, PF-4 and GT-1 HIGH and PF-1 CRITICAL; the reconciliation's majority rated no cluster high).
- Split rows: where one Carbon sentence holds a confirmed fact and a refuted or declined part, it is two rows (RS-3.2a/b, R2a/b, R10f/g, R11a/b).

## 3. Counts

| Kind | same | narrower | broader | contradicts | new | Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| finding | 27 | 0 | 12 | 5 | 16 | 60 |
| numeric | 6 | 1 | 4 | 0 | 3 | 14 |
| self_rejected | 2 | 1 | 0 | 0 | 4 | 7 |
| recommendation | 14 | 2 | 13 | 13 | 10 | 52 |
| all | 49 | 4 | 29 | 18 | 33 | 133 |

- Clusters Carbon touches (29 of 60): K01, K02, K04, K05, K06, K08, K09, K10, K11, K13, K14, K18, K20, K21, K22, K29, K32, K33, K34, K35, K36, K46, K49, K52, K53, K55, K56, K59, K60.
- Clusters with no Carbon counterpart (31): K03, K07, K12, K15, K16, K17, K19, K23, K24, K25, K26, K27, K28, K30, K31, K37, K38, K39, K40, K41, K42, K43, K44, K45, K47, K48, K50, K51, K54, K57, K58. These include the whole evidence group behind change 11 (K47, K48, K50, K51, K57; K46 and K49 are touched only by numeric and calibration rows), the trust rules behind change 15 (K40, K41, K42, K44), the producer contract (K23, K07), bundle-audit termination (K24), the rollback carrier (K39) and brittle counts and weakened tests (K19, K17).
- Changes with a Carbon counterpart: 1, 2, 3, 4, 5, 6, 7, 8, 10, 11, 12, 14, 16, 17. No Carbon row maps to changes 9, 13 or 15. Change 11 is touched only by N-13 and CAL-3a.

## 4. What matters for the next step

Findings with no cluster (relation new), 16 rows: RS-1.1b, RS-2a, RS-2b, RS-2c, RS-3.1b, RS-4.1, RS-4.2, PF-1b, GT-1.2b, GT-4.2a, GT-4.2b, GT-4.3a, GT-4.3b, GT-4.3d, GT-4.4a, GT-4.4b.
By subject: the pre-written exact file allowlist on intent-tier steps (RS-2a, RS-2b, RS-3.1b) and the "nothing else" reading rule (RS-2c); fragment concatenation with committed generated files presented as a general pattern (RS-4.1, RS-4.2); the producer's reading budget without source code (RS-1.1b); L3 as a growth factor (PF-1b); `Last verified` (GT-4.2a, GT-4.2b); and smaller template and script points (GT-1.2b, GT-4.3a, GT-4.3b, GT-4.3d, GT-4.4a, GT-4.4b).

Findings that go beyond a confirmed cluster (broader), 12 rows: CC, RS-3.1a, PF-1c, PF-2.1, PF-2.3, PF-3b, PF-4.3b, GT-1.1e, GT-1.2a, GT-3.3b, GT-4.1a, GT-4.4e.

Findings the reconciliation refuted or rated lower (contradicts), 5 rows: RS-1.1a, RS-1.3, RS-3.2b, PF-4.0, GT-4.1b. Three of the five rest on K20 and K13: the producer role contradiction and code-in-Markdown round trip (RS-1.1a, RS-1.3) and the F-8 violation (RS-3.2b). The other two are the "deadlock" label (PF-4.0) and the 2:1 breach when reviews are counted (GT-4.1b).

Recommendations the reconciliation declined or that cannot coexist with a chosen change (contradicts), 13 rows: R2b, R3a, R4a, R4b, R4d, R4e, R7a, R9a, R9b, R9c, R10g, R10h, R11b.
- Declined by name in section 4 or in a change: R2b, R3a, R4a, R4b, R4d, R4e, R10g (if it means before the merge), R10h, R11b.
- Rest on a refuted cluster: R7a (K20).
- Cannot coexist with a chosen change, although not declined by name (the reconciliation never saw Carbon): R9a (changes 6 and 14 keep the session log), R9b (change 7 keeps dispositions in the audit and removes them from the PR body, the opposite of Carbon), R9c (change 8 keeps the verdict).

Recommendations with no counterpart (new), 10 rows: R2d, R2e, R2f, R2g, R6c, R8a, R8b, R8c, R11d, R11f.

Numbers: Carbon's end values for the state file and the decision log equal K52's (69,750 and 128,003 bytes). Its start value differs because it measures from a different commit (7,943 bytes at `b64cd77`; K52 has 8,129 bytes at adoption). Not in the reconciliation: audit files of 442-886 KB, 16.9 MB against 587 KB, "3-6 steps per day", and the token conversions.

## 5. Carbon content not turned into rows

- Carbon-1 "Audit Telemetry & Delegation Record" (topology, models, "18 consolidated candidates vetted -> 7 UPHELD, 9 NARROWED, 2 REJECTED", replay labels E-1 to E-8): a description of Carbon's method, not a claim about the guide or the source project.
- RS-4 "Fair context" (the 800- and 2,000-line figures are qualified): the same statement as calibration item CAL-3a.
- Premises that restate the guide without a finding of their own: the in-PR rule and L1 (PF-3), "read on every session by every agent" (PF-1), the "Why" lines of the recommendations.
- Carbon's replay evidence labels are kept in the claim text where they identify a run (E-2, E-3, E-5, E-6b, E-7, E-8).

## 6. Full table

### 6.1 Findings (Carbon-1, parts 1-3)

| ID | Kind | Claim (Carbon) | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| CC | finding | Core conclusion: the workflow moves engineering from the compiler and repository loop into pre-execution Markdown bureaucracy, shackles tool-using agents, breaks under two-person concurrency, ships gates with enforcement gaps and recreates v1's context explosion. | K20, K34, K01, K02, K09, K52, K53 | broader | Composite. Gate gaps, concurrency and growth are confirmed clusters, all medium. The Markdown-bureaucracy part rests on K20, which was refuted. |
| RS-1.1a | finding | Producer 'produces prompts, never code' (02:20), yet High-tier steps make it write finished code, compile it on a scratch branch (05:46) and serialize it into a prompt for two auditors (04:91). | K20 | contradicts | K20 refuted this: 'never code' means the producer does not implement; 05:46 and 02:60 allow code-carrying prompts at High tier. |
| RS-1.1b | finding | The producer's reading budget of about 20 K tokens (cited as 03:22; the text is at 03:23) holds state, decisions and method but no source code, although it must write code. | - | new | Budget argument not examined. K20 refuted the parent contradiction; K23 cites 03:23 for a different point. |
| RS-1.2 | finding | 01:48 ('Size a phase so its prompt production fits one planning session') directly contradicts 02:25 ('Keep every role in its own session'). | K21, change 14 | same | K21 confirms 01:48 against 02:20 and 02:25, as wording; change 14 rewrites 01:48. Carbon files it under a HIGH finding. |
| RS-1.3 | finding | Writing code in the producer session and wrapping it in Markdown pays twice for implementation and moves verification from diffs and tests to prose audits, against 05:64. | K20 | contradicts | K20: audits and reviews are tier costs in either style, and 'role inversion' is a design opinion. The 05:64 argument is not examined. |
| RS-2a | finding | §3 fixes an exact file allowlist before coding (template:16, :58-65), although Low and Medium steps use intent prompts where the agent writes the code (02:58-59, 04:93, template:90). | - | new | No cluster treats the pre-written allowlist as a limit on intent-tier work. K02 and K22 concern the gate's input and the handoff edit. |
| RS-2b | finding | When an unlisted caller, shared type or test must change, the allowlist forces a local hack inside an allowed file or a full STOP and re-dispatch. | - | new | Consequence claim, not examined. K17 covers a different use of template:90 (weakening a test inside §3). |
| RS-2c | finding | 00:8 tells the operator to give the agent the state file and the files the task touches, 'nothing else'. | - | new | Not raised. K38 and K42 concern chapter 0 for other reasons. |
| RS-3.1a | finding | The coding agent is a mid-tier model under literal-execution rules (01:47, template:14-17), yet it judges and rejects the findings of five reviewers (06:25-27). | K13 | broader | K13 confirms the agent can mark findings 'not warranted' and says the operator judges and merges. The model-tier mismatch argument is extra. |
| RS-3.1b | finding | During review the agent stays locked inside §3, so a valid review finding that needs an unlisted file cannot be fixed. | - | new | Not raised in any cluster. |
| RS-3.2a | finding | The coding agent writes the consolidated audit after the last review (06:33), grades its own decisions, justifies 'not warranted' and sets the verdict (audit template:5-24). | K13, change 8 | same | K13 states the same facts (06:33, audit template:5-7, 06:36). |
| RS-3.2b | finding | That self-audit violates F-8, which bans self-reports (05:30, 05:47); rated HIGH. | K13 | contradicts | K13: not an F-8 breach; F-8 is producer-scoped and the grades are 'an indicator, not a proof'. Only a narrow form survives, at medium. |
| RS-3.3 | finding | The audit template (:3, :35-41) makes the coding agent record producer sessions, audit sessions and escaped defects in the PR before merge, numbers it cannot observe. | K55, change 16 | same | K55 says the same; change 16 deletes the audit's §6 and moves the numbers to phase closure. |
| RS-4.1 | finding | Chapter 1 and the templates generalize the source project's fragment concatenation into committed generated artifacts as a standard pattern (01:35, 07:11, CURRENT-STATE.template:63, template:61). | - | new | Not raised. K49 touches only the fragment counts at 01:29. |
| RS-4.2 | finding | Concatenated fragments break per-file compile and LSP checks and created three failure classes: F-6 declaration order (examples:38), L6 ordering (lint-rules-starter.md:16), multi-artifact scope churn (04:74). | - | new | Causal claim, not examined. K50 cites examples:38 for a different sentence. |
| PF-1a | finding | Layers 1 and 2 must stay near 2 K and 3 K tokens (03:15-26), yet 'no third option' routing (03:49) and the append-only log (decision-log.template:3) have no eviction, compaction or archive rule. | K52, K53, K33, change 10 | same | Same mechanism and the same adopter evidence. K53: no text says when a row leaves. |
| PF-1b | finding | L3 forbids cross-prompt references; Carbon lists this as part of the growth mechanism. | - | new | No cluster links L3 to growth. K08 treats L3 only as a linter pattern. |
| PF-1c | finding | This growth repeats v1's pitfalls 5 and 6 (07:13-16) and is CRITICAL to the goal. | K52, K53 | broader | K52 and K53 are rated medium (one lens rated K52 high). The reconciliation does not say the guide repeats pitfalls 5-6. |
| PF-2a | finding | README:9 targets 'a small team' and README:83 reserves caveats for large teams, but the method supports only one step in flight (concurrency 1); rated HIGH. | K34, change 14 | same | K34 confirms it at medium; change 14 edits README:9. |
| PF-2.1 | finding | Every PR edits the same top lines of CURRENT-STATE.md, the changelog, VERSION and the last line of decision-log.md (template:94-98, CURRENT-STATE.template:3-12). | K34 | broader | K34 names collisions on CURRENT-STATE.md and the changelog. VERSION and the decision log are extra. |
| PF-2.2 | finding | §2 asserts exact VERSION equality (template:46), so a parallel step's gate is invalid as soon as the first PR merges. | K34, change 14 | same | Change 14: the other step's merge changes VERSION, so §2 stops (reproduced). |
| PF-2.3 | finding | Steps deploy pre-merge from the branch to live targets (02:40), so two concurrent steps clobber shared targets. | K34 | broader | K34 does not mention deployment-target contention. |
| PF-3a | finding | CURRENT-STATE.template:10 asks for 'main at <short SHA>' inside the PR, before that SHA exists, so it always records step N-1's SHA with step N's version; rated HIGH. | K32, change 17 | same | K32 confirms it at low and says staleness is caught (03:31, 03:48, 03:82); change 17 drops the SHA. |
| PF-3b | finding | session-handoff.template:3 and :10 make step N+1's handoff, written inside step N's unmerged PR, record 'Commit on main (SHA)', which is then step N-1's. | K32, K22, change 14 | broader | K32 covers only the state template. No cluster states the handoff SHA; change 14's rewrite of :3 (written after merge) removes the cause. |
| PF-4.0 | finding | The three PF-4 gaps are 'lifecycle deadlocks', rated HIGH. | K04, K35, K05 | contradicts | K04: 'Not a deadlock'. K35: each failure fails closed and costs operator time. All three clusters are medium. |
| PF-4.1 | finding | No resume path after a mid-step STOP: Block A (setup:10-15) fails on a dirty tree, an existing branch and an existing draft PR; §2 fails on changed counts; restart-checklist.md covers project pauses only. | K35, change 14 | same | K35 reproduced the dirty tree and the existing branch. The draft PR and §2 counts are extra detail; change 14's resume line skips §2. |
| PF-4.2a | finding | The flowchart orders reviews, fixes, then deploy (02:38-40), yet Block B #7 has reviewers check deployment evidence during review (setup:42). | K05, change 5 | same | K05 states the same; change 5 reorders the flowchart. |
| PF-4.2b | finding | The audit is completed after the external reviews (06:17, 06:33, audit template:3), yet Block B #8 has reviewers verify it (setup:43). | K04, change 6 | same | K04 puts the conflict at Block B #1 via template:116 and says a draft satisfies #8; change 6 still takes the audit out of #8. |
| PF-4.2c | finding | The post-review fix prompt (setup:26) never tells the agent to re-run PRE-PR, checkpoints or deployment after fix commits. | K05, change 5 | same | K05: no text re-runs the gate or the deployment after review fixes. |
| PF-4.3a | finding | A batch produced and audited upfront (05:41-42, planning-assumption-audit.md:9-17) pins VERSION and grep counts in later prompts, which step N cannot edit inside its §3; it can amend only the handoff (template:98). | K21, K22, change 14 | same | K21: a batch-produced prompt from step 2 on stops at §2. K22 adds that even the handoff edit fails the scope gate. |
| PF-4.3b | finding | No out-of-band hotfix or rollback procedure exists that does not invalidate pre-audited prompts. | K36 | broader | K36 confirms silence on urgent fixes but says the revert half exists (04:117, 03:40). 'No rollback procedure' is the extra part. |
| GT-0 | finding | Several shipped templates and scripts commit F-7, 'the gate ran' mistaken for 'the gate enforced' (05:29). | K09, K01, K02 | same | K09 names F-7 (05:29) for the linter; K01 and K02 confirm the template gate gaps. |
| GT-1.1a | finding | The agent writes .git/scope-allowed.txt itself (template:58-62); the file is uncommitted and the gate prints only counts (scope-gate.py:67-74), so reviewers cannot see the list; rated HIGH. | K02, change 4 | same | K02 confirms it at medium. |
| GT-1.1b | finding | Writing the output of 'git diff --name-only origin/main' into .git/scope-allowed.txt gives PASS, exit 0 (E-5). | K02 | same | K02 reproduced the same class: adding a path to that file turns FAIL into PASS. Carbon's exact command is not listed. |
| GT-1.1c | finding | CI cannot run scope-gate.py without an external file. | K02 | same | K02: nothing else runs the gate. Section 4 declines a CI variant. |
| GT-1.1d | finding | Block B does not pass the prompt's §3 to external reviewers. | K06, change 6 | same | K06: reviewers read the diff and the PR body (setup:32); change 6 adds §3 and §7. |
| GT-1.1e | finding | To stop allowed-paths.txt being reported as out of scope, v2.3.1 tells the agent to write the list inside .git (CHANGELOG:7), where it is uncommitted. | K59 | broader | K59 treats the v2.3 gate-call defects (CHANGELOG:5-8) as disclosed and fixed; it does not link that fix to self-attestation. |
| GT-1.2a | finding | §3 of the template (:58-61) omits the five mandatory §6 deliverables (:94-98), so committing them would trip the gate. | K22 | broader | K22 reproduced this for the handoff edit only. The other four deliverables are extra. |
| GT-1.2b | finding | templates/README.md:11 names the audit '<step>-PR<n>-audit.md'; the PR number does not exist when the prompt is written, and scope-gate.py matches exact paths with no globs. | - | new | Not raised in any cluster. |
| GT-2a | finding | §2 of the template ships '# Expected:' comments (template:45-54) against 04:66; with a wrong version and count it exits 0 (E-7). | K01, change 2 | same | K01 reproduced it. |
| GT-2b | finding | PRE-PR (template:102-109) lacks 'set -euo pipefail', so a multi-command placeholder can mask an earlier non-zero exit. | K01, change 2 | same | K01: the tail masks a failure only when its placeholder holds several commands; change 2 adds 'set -e'. |
| GT-3.1 | finding | An invalid regex in an adapted rule makes grep exit 2, and '\|\| true' (lint-prompts-starter.sh:34) turns the run into exit 0 (E-6b). | K09, change 3 | same | K09 reproduced it. |
| GT-3.2 | finding | The baseline check is set membership (lint-prompts-starter.sh:50, grep -Fxq), so extra copies of a baseline violation print EXISTING and the run exits 0 (E-2). | K10 | same | K10 reproduced it, but calls it the documented key ('same rule, exact same line'), rates it low and makes no edit. |
| GT-3.3a | finding | L3 needs a trailing space, so it misses 'See v7.7.1.2 prompt.' and 03:68's 'see the previous prompt' (E-3, E-8). | K08, change 3 | same | K08 reproduced both misses. |
| GT-3.3b | finding | L3 fails with exit 1 on harmless intra-prompt prose such as 'See step 2 below for details.' | K08, change 3 | broader | K08 covers only L3's misses and counts 04:76's 'see step 3's list' as caught. Change 3's new pattern still matches this sentence (I ran it). |
| GT-3.3c | finding | L6 ('--check.*--write') checks one line, not the 20-line window of lint-rules-starter.md:16, so it misses multi-line shell blocks. | K08, change 3 | same | K08 confirms the single-line fact; section 5 lists an L6 part of K08 as refuted, and change 3 leaves L6 as advisory. |
| GT-4.1a | finding | The ≤2:1 verification-to-production target (06:75, CURRENT-STATE.template:74) has no numerator or denominator and conflicts with 07:36 and 05:69-70. | K56, change 16 | broader | K56 covers other KPI terms and takes 07:36 as the guide's definition. The three-way formula conflict is extra; change 16 only adds a clause to 07:36. |
| GT-4.1b | finding | Counting PR review sessions breaches ≤2:1 on every step. | K56 | contradicts | K56 refuted the PDF's breach, which counted reviews as verification against 07:36. Carbon states it conditionally and against 2:1, not 5:1. |
| GT-4.1c | finding | 02:62 forbids lowering the reviewer count even on Low-risk code steps. | K14, change 12 | same | K14 confirms the count is fixed across tiers (02:62, 06:19). |
| GT-4.2a | finding | 'More than one step old' (03:48) cannot be evaluated from a YYYY-MM-DD 'Last verified' (CURRENT-STATE.template:3). | - | new | Not raised in any cluster. |
| GT-4.2b | finding | template:94 tells every PR to bump 'Last verified' without re-verifying targets. | - | new | Not raised. Change 17 touches 'Last verified' only for the restart housekeeping PR (03:86). |
| GT-4.3a | finding | The session log is a blocking PR deliverable (02:11, setup:43) with no template in templates/. | - | new | Not raised. K23 covers a different missing artifact, the producer contract. |
| GT-4.3b | finding | consolidated-audit.template.md (:1-3), named '...-PR<n>-audit.md', is reused for pre-dispatch bundle audits where no PR exists. | - | new | Naming collision not raised. K24 uses the template's bundle role (:7) for a different point. |
| GT-4.3c | finding | 04:53-59 carries an older 7-line STOP block than template:143-151. | K29, change 17 | same | K29: 04:52-60 lacks 'Working tree' and 'Last completed checkpoint'. |
| GT-4.3d | finding | README:43 omits scope-gate.py and planning-assumption-audit.md from its list of templates. | - | new | Not raised in any cluster. |
| GT-4.4a | finding | scope-gate.py:41-50 rejects './path' and trailing spaces in --allowed (LOW). | - | new | Not raised in any cluster. |
| GT-4.4b | finding | scope-gate.py exits 1, not the documented 2, on non-UTF-8 input (LOW). | - | new | Not raised in any cluster. |
| GT-4.4c | finding | scope-gate.py exits 2 on shallow CI checkouts with fetch-depth 1 (LOW). | K02, change 4 | same | Section 4 (K02) and change 4 report the same fact, as a reason against a CI variant. |
| GT-4.4d | finding | tests/run-tests.sh leaks 19 /tmp/tmp.* directories per run (LOW). | K11 | same | K11: 19 temp directories per run, immaterial. |
| GT-4.4e | finding | tests/run-tests.sh discards stdout and stderr in 29 of 31 assertions (LOW). | K11, change 1 | broader | K11 confirms lint() discards stdout (:49). The 29/31 count is not there; K11's '29 of 31' measures failures in another layout. |

### 6.2 Numeric claims about the source project

| ID | Kind | Claim (Carbon) | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| N-01 | numeric | v1 on the source project reached a 10:1 verification arms race (README:47-53, 05:17), used as Carbon's benchmark. | K49 | same | K49: 'ten times' is unstated in the record but of its order; change 11 leaves it. |
| N-02 | numeric | CURRENT-STATE.md was 7,943 bytes at b64cd77 (May 2026). | - | new | No size at b64cd77 is given. K52's start value is 8,129 bytes at adoption (8062726), a different commit. |
| N-03 | numeric | CURRENT-STATE.md is 69,750 bytes at 4f7384f (December 2026). | K52 | same | K52 gives the same end value. |
| N-04 | numeric | 69,750 bytes is about 17.5 K tokens, more than the whole 10-15 K execution reading budget (03:24). | K52 | broader | K52 compares with the layer budget (about 9x). The token conversion and the comparison with 03:24 are extra. |
| N-05 | numeric | decision-log.md is 128,003 bytes (about 32 K tokens) at 4f7384f. | K52, K33 | same | K52: 6,876 to 128,003 bytes. The token conversion is Carbon's. |
| N-06 | numeric | Layers 1 and 2 together are about 50 K tokens. | K52 | broader | Derived sum; not stated in the reconciliation. |
| N-07 | numeric | Layers 1 and 2 exceed their budgets 8x to 10x. | K52 | same | K52: about 9x and 11x their budgets. |
| N-08 | numeric | The state file at b64cd77 was about 8 KB (examples:54), which Carbon equates with layer 1's budget of about 2 K tokens. | K52, change 10 | same | Change 10 sets the state-file limit at 8,192 bytes; K52 gives 8,129 bytes at adoption. |
| N-09 | numeric | Single prompts reached 267-300 KB (v7.7.2.2, v7.7.3.1). | K52 | narrower | K52: nine code prompts reached 46-307 KB. |
| N-10 | numeric | Single consolidated audits reached 442-886 KB. | - | new | No audit-file sizes in the reconciliation. |
| N-11 | numeric | prompts/ plus Docs/ hold 16.9 MB against 587 KB of primary firmware and dashboard source. | - | new | No directory totals in the reconciliation. |
| N-12 | numeric | Prompts carry 200+ KB (RS-1), or 200-300 KB (rec 7), of Markdown because finished code is embedded in them. | K52 | broader | The sizes fit K52's 46-307 KB. The attribution to embedded code is not in the reconciliation. |
| N-13 | numeric | Source-project steps run at 3-6 per day or one per 1.4 days (GT-4). | K46, change 11 | broader | One per about 1.4 days is README:64 and stays in change 11. '3-6 per day' is not in the reconciliation; I did not find it in the guide. |
| N-14 | numeric | b64cd77 dates from May 2026; 4f7384f from December 2026, three months after v2.3.1. | K46 | same | Report header: v2.3.1 is 450c446 of 2026-09-24; source history runs to 4f7384f of 2026-12-21. K46 cites b64cd77. |

### 6.3 Conservative calibration (claims Carbon rejected itself)

| ID | Kind | Claim (Carbon) | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| CAL-1 | self_rejected | Rejected: domain or GitHub hardcoding breaks agnosticism; README:75-85, templates/README.md:3, 06:19 and 06:46 tell readers to adapt the examples. | - | new | No cluster raises platform or domain hardcoding, so nothing conflicts with the rejection. |
| CAL-2 | self_rejected | Rejected: environment-variable credentials contradict §4.9; 04:103 and 04:111-118 form one defense-in-depth progression. | - | new | No cluster raises this contradiction. K42 and K43 use the same lines for other points. |
| CAL-3a | self_rejected | Rejected or narrowed: the 800- and 2,000-line figures are labelled adaptable project defaults (README:14, 01:31). | K49, change 11 | narrower | K49 still confirms the 800-line figure as underived, and change 11 removes it. Carbon drops the point. |
| CAL-3b | self_rejected | Rejected or narrowed: five reviewers is an adaptable default (README:14, 06:19-21); only the ban on per-tier scaling is kept. | K14 | same | K14: 'Five is not mandatory'; what remains is the count fixed across tiers. |
| CAL-3c | self_rejected | The guide already recommends CLI or API scripting over manual copy-paste (06:19-21). | K60 | same | K60 refuted the 'clipboard bus' claim on the same ground: 06:21 already says to script it. |
| CAL-4a | self_rejected | Falsified: a '--baseline ./path' defect; 'git show HEAD:./file.md' works from the repository root. | - | new | No cluster raises a baseline path defect. |
| CAL-4b | self_rejected | Falsified: missing L9 and L10 rules; 05:43-44 describes them as future rules, matching lint-rules-starter.md:26-27. | - | new | No cluster raises L9 or L10. K08 notes only that the starter has no L7. |

### 6.4 Recommendations (Carbon-2)

| ID | Kind | Claim (Carbon) | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| R0 | recommendation | Design constraint: delete redundant ceremony, close gate bypasses and remove shackles; never add audit layers or longer prose rules. | - | same | Matches rule 1 of the reconciled recommendations: replace or delete text, add no section. |
| R-ORD | recommendation | Order: wave 1 broken gates and impossible template fields, wave 2 size caps and concurrency, wave 3 shackles and per-step ceremony, wave 4 open loops and KPIs. | change 1, change 2, change 3, change 4 | same | Both start with gates (changes 1-4). Later order differs, and Carbon has no counterpart to change 11 (evidence correction). |
| R-W1 | recommendation | Wave 1 comes first because users copy templates/ directly into their repositories (templates/README.md:3). | - | broader | Report section 6 lists the same assertion (from Claude) as unverified: one adopter, who changed several templates. |
| R1a | recommendation | CURRENT-STATE.template:10: record only the version, or the previous baseline SHA. | K32, change 17 | same | Change 17 makes :10 'Current version: X.Y.Z'. |
| R1b | recommendation | session-handoff.template:10: label the SHA 'Base commit on main when drafted', or resolve it live at step N+1 start. | K22, change 14 | narrower | Change 14 has the producer write the whole handoff from main after the merge (:3), which covers 'resolve live'; :10 is not relabelled. |
| R2a | recommendation | Parse allowed paths from a committed section of the prompt instead of an agent-written .git/scope-allowed.txt (template:58, :103). | K02, change 4 | broader | Change 4 keeps the file but fills it by a heredoc copied from §3. Parsing the prompt directly is in no change. |
| R2b | recommendation | Alternative: run scope-gate.py in CI against a committed manifest or PR label. | K02, change 4 | contradicts | Section 4 (K02) declines a CI gate on a committed list: it needs bundles on main, a required status and full history. |
| R2c | recommendation | Print the actual allowed list in scope-gate.py output. | K02, change 4 | broader | Change 4 prints the head and has Block B #2 compare the diff with §3; it does not print the list. |
| R2d | recommendation | Add the mandatory in-PR deliverable paths to §3 of the template (:58-62). | - | new | No change adds them. Change 4 rewrites :58-61 without them; change 14 removes the handoff from the deliverables. |
| R2e | recommendation | Drop 'PR<n>' from the audit filename (templates/README.md:11) so it is known before the PR is opened. | - | new | No change touches the audit filename. |
| R2f | recommendation | scope-gate.py:46-59: strip whitespace and a leading './' from allowed paths. | - | new | No change does this. |
| R2g | recommendation | scope-gate.py: catch UnicodeError and exit 2. | - | new | No change does this. |
| R2h | recommendation | Note 'fetch-depth: 0' (or 'git fetch origin main') for CI runners. | K02, change 4 | broader | Change 4 records that a depth-1 checkout exits 2 but adds no note to the guide. |
| R3a | recommendation | Add 'set -euo pipefail' to §2 (template:45-54). | K01, change 2 | contradicts | Section 4 (K01) and change 2: do not add it to §2; alone it fails both ways, and with test assertions no values are printed. |
| R3b | recommendation | Add 'set -euo pipefail' to the PRE-PR block (template:102-109). | K01, change 2 | broader | Change 2 makes 'set -e' the block's first line; '-u' and 'pipefail' are extra. |
| R3c | recommendation | Replace the '# Expected:' comments in §2 with assertions such as 'test "$(cat VERSION)" = "<expected>" \|\| exit 1'. | K01, change 2 | narrower | Change 2's chk() also prints expected and actual into the PR body; the reconciliation notes plain test assertions stop but print nothing. |
| R4a | recommendation | In scan() (lint-prompts-starter.sh:34), allow grep exit 1 and fail with exit 2 on an invalid regex instead of '\|\| true'. | K09, change 3 | contradicts | Section 4 (K09) declines the fix inside scan(): a broken WARN pattern still passes. Change 3 checks every pattern up front. |
| R4b | recommendation | Compare occurrence counts against the baseline instead of set membership (lint-prompts-starter.sh:50). | K10, change 3 | contradicts | K10 (a) is 'confirmed, no edit', and change 3 says to leave baseline multiplicity. |
| R4c | recommendation | Fix L3 (:16) to catch 'see (the) previous, prior or versioned prompt or handoff' across punctuation and line end, without flagging 'See step 2 below'. | K08, change 3 | broader | Change 3 fixes the previous, versioned, punctuation and line-end misses. Dropping bare 'see step' matches and adding 'prior' and 'handoff' are extra. |
| R4d | recommendation | Make L6 (:21) scan a multi-line window, or change lint-rules-starter.md:16 to match. | K08, change 3 | contradicts | Change 3: leave L6 on one line (advisory). |
| R4e | recommendation | Add a trap cleanup for the mktemp directories in tests/run-tests.sh. | K11 | contradicts | Section 4 (K11) declines a trap: the leak is immaterial. |
| R4f | recommendation | Assert rule IDs on stdout in tests/run-tests.sh (:14-96). | K11, change 1 | broader | Change 1 asserts printed output in one WARN case only. |
| R5a | recommendation | Put a hard ceiling on CURRENT-STATE.md, for example 250 lines or 10 KB, checked by CI (03:31-51). | K52, change 10 | same | Change 10: 8,192 bytes, checked by '--sizes' in CI. Only the number differs. |
| R5b | recommendation | Route deferred recommendations to the issue tracker; keep only the current phase's active blockers in CURRENT-STATE.md (06:54-63). | K53, change 10 | same | Change 10: a tracked issue or declined with a reason; the table is removed. |
| R5c | recommendation | Split decision-log.md into active invariants (at most 100 lines) and an archive rotated at phase closure and not loaded by default. | K52, K33, change 10 | broader | Change 10 uses a 300-byte row limit and drops the log's total. An archive split with a line total is in no change. |
| R6a | recommendation | Option (a): state at README:9 that the default template set assumes single-stream serialized execution, concurrency 1. | K34, change 14 | same | Change 14 edits README:9 to 'a small team working one step at a time'. |
| R6b | recommendation | Option (b): stop changing VERSION, the changelog and the state file's top lines in every feature PR; bump at release or use changelog fragments; update state only on real change. | K34, change 14 | broader | The reconciliation takes option (a). Section 4 (K34) declines a different redesign, per-workstream state, because it grows the method. |
| R6c | recommendation | Gate pre-merge target deploys behind an explicit target lock or an ephemeral environment. | - | new | No cluster or change addresses deployment-target contention. |
| R7a | recommendation | Stop having the producer write finished code for the prompt (04:90-96, 05:46); for High risk give invariants, signatures, rollback proofs and negative tests, and let the agent produce the diff. | K20 | contradicts | K20 is refuted and rule 5 bars changes that rest on it. Prescription is 'allowed' at High tier (02:60), its share decided by data (04:95). |
| R7b | recommendation | Reconcile 01:48 with 02:25 on planning versus prompt-writing sessions. | K21, change 14 | same | Change 14 rewrites 01:48. |
| R8a | recommendation | Keep closed file allowlists for narrow High-risk patches; on Low and Medium intent steps use a MUST-NOT-touch list plus a diff-size or directory budget, extra files justified in the PR body (04:72-77, template:56-68). | - | new | No change relaxes §3. Change 4 keeps the closed list and copies it verbatim into the gate. |
| R8b | recommendation | 00:8: give the state file and target files as starting pointers and let the agent read callers, types and tests freely. | - | new | No change edits 00:8. |
| R8c | recommendation | 01:35: recommend standard language modules with ignored build outputs first; fragments with committed generated files only as a fallback. | - | new | No change edits 01:35. |
| R9a | recommendation | Stop requiring a separate session-log file in every PR (02:11, template:96); fold it into the PR body. | change 6, change 14 | contradicts | Not declined by name, but incompatible: change 6 keeps the session log in Block B #8 and change 14 adds content to it. |
| R9b | recommendation | Stop requiring a separate consolidated-audit file (template:97); keep checkpoint outputs and the reviewer-disposition table in the PR body §8. | K18, change 7, change 8 | contradicts | Opposite choice for K18: change 7 deletes the PR-body round summary and keeps dispositions in the assessment comments and the audit. |
| R9c | recommendation | Remove 'Verdict: PASS' from the coding agent's duties (audit template:5-42). | K13, change 8 | contradicts | Not declined by name, but incompatible: change 8 keeps the agent-written verdict and makes an unfixed HIGH finding fail it. |
| R9d | recommendation | Remove the self-graded 'Helpful / harmful' autonomous-decision scores from the coding agent's duties. | K13 | broader | K13 calls the grades 'an indicator, not a proof' (06:40) and no breach; no change removes them. |
| R9e | recommendation | Remove the producer-session, audit-session and escaped-defect counters from the agent's audit; record them once per phase at closure. | K55, change 16 | same | Change 16 deletes the audit's §6 and has the operator record the numbers in the closure PR. |
| R10a | recommendation | Make Block A (setup:9-17) idempotent for resuming an interrupted branch or draft PR. | K35, change 14 | same | Change 14 adds one resume sentence at setup:13 (skip 1)-2) and the §2 gate, check out the existing branch) instead of rewriting Block A. |
| R10b | recommendation | On resume after task group K, the new session verifies checkpoint K, not the pre-edit §2 counts. | K35, change 14 | broader | Change 14 skips the §2 gate and follows the operator's reply. Re-verifying checkpoint K is extra. |
| R10c | recommendation | Run PRE-PR and target verification before the external reviews (02:38-40, 06:25-33, setup:24-45). | K05, change 5 | same | Change 5 moves 'Deploy + evidence in PR' before the reviews in the flowchart. |
| R10d | recommendation | Change the post-review fix instruction (setup:26) to re-run PRE-PR, checkpoints and target verification after any review-fix commit. | K05, change 5 | broader | Change 5 puts the re-run in template:113, :115 and the flowchart, redeploys only after runtime changes, and neither re-runs checkpoints nor edits setup:26. |
| R10e | recommendation | Remove Check #8 (consolidated audit) from the mid-review checklist. | K04, change 6 | same | Change 6 rewrites Block B #8 without the audit. |
| R10f | recommendation | Do not produce prompts in large pre-extracted batches; produce them just-in-time. | K21, change 14 | same | Change 14: produce each step's bundle from main after the steps it depends on have merged. |
| R10g | recommendation | Timing for just-in-time production: 'one step ahead'. | K21, change 14 | contradicts | If this means before the previous step merges, section 4 (K21) declines it: 1-2 steps ahead still stops at §2. Carbon's wording is ambiguous. |
| R10h | recommendation | Add a 5-line Hotfix / Revert note: a hotfix merges through the minimum workflow, and the next step refreshes its §2 baseline. | K36 | contradicts | K36 is 'confirmed, no edit': a lighter path for AI-written fixes would contradict 00:26 and README:14. |
| R11a | recommendation | Let the code-review count scale by risk tier (02:56-63) instead of a fixed five-reviewer floor. | K14, change 12 | same | Change 12: decide each tier's reviewer count in advance. |
| R11b | recommendation | Example counts: 1 independent reviewer on Low, 2-3 on Medium, 3-5 on High. | K14, change 12 | contradicts | Change 12 and section 4 (K14): no per-tier numbers; Low = 1 was not observed and the adopter kept five on LOW. |
| R11c | recommendation | Write one explicit formula for the verification-to-production ratio across 05:68-74, 06:75 and 07:36. | K56, change 16 | broader | Change 16 adds a clause to 07:36 and renames two other KPIs; it does not bring 06:75 or 05:68-74 to one formula. |
| R11d | recommendation | Record 'Last verified' as 'YYYY-MM-DD at <step/tag>' and bump it only when target checks are actually run (CURRENT-STATE.template:3). | - | new | No change edits the 'Last verified' line or template:94's bump. |
| R11e | recommendation | Sync the STOP block at 04:53-60 with template:143-151. | K29, change 17 | same | Change 17 replaces the chapter's copy with a pointer to the template. |
| R11f | recommendation | Add scope-gate.py and planning-assumption-audit.md to README:43. | - | new | No change edits README:43. |
