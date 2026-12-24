# Independent check of the two 2026-12-24 documents (one round)

Four checkers, 12 findings each. Each finding was folded into the documents or listed in section 14 of the v3-direction document.


## contradictions

Checked: Method: I read /home/user/audit-branch/Audit-Methodology/2026-12-24_v3-direction.md (169 lines) end to end first, with nothing else open, and listed suspected contradictions from its text alone. Line numbers (L..) refer to that file. Only afterwards, to confirm suspicions, I opened the guide at 450c446: README.md:8-30, 00-minimum-workflow.md (all), 02:50-64 and 86-115, 03:70-84, 04:37-118, 05:60-62, 06:11-30, templates/README.md:12-19, templates/agent-prompt.template.md:1-24 and 133-135, templates/restart-checklist.md, plus greps for "freeze" and "tag". Because section 13 says changes apply "as written", I also read changes 8 to 17 in /home/user/audit-branch/Audit-Methodology/2026-12-23_reconciled-recommendations.md (lines 73-142), and ran one grep of eight terms against the companion comparison document. I did not open the working papers, the playbook, the earlier audits or the adopter repository, and ran no probes; nothing was modified.

Not verified: the counts in sections 1 and 2 (11 to 12 documents, 68 items, 33 constraints, 36 lines) and whether "2 files" in section 1 item 3 is counted on the same basis as "11 to 12 documents".

Lower-ranked points seen in the text and left out of the 12: (a) kernel 5 lists three stops while L96 adds "Change a path outside the task's list: stop" and L86 keeps "stop and flag" for a wrong instruction, against L15 "not by a list of cases" (arguable: both could be read as false preconditions). (b) L111 keeps "a target that only one build can occupy" serial while L153 refuses target locks and L78 removes the per-target table, so no mechanism remains. (c) Trial 3 (L144) asks a session given only the state file, records and tracker "what is deployed", which L78 says is read from the target, and compares with the repository. (d) Section 9 (L125) says a "stopping rule for review rounds" is already placed; the body only bounds re-reads of the task. (e) L153 "The low tier is the hotfix lane" sits badly with kernel 6 when the hotfix needs a production deploy. (f) L35 says the trials test whether v3 is faster, but L34 says operator time was never recorded, so there is no baseline. (g) Decision 7 lets the project decide a task read at Medium; the Medium sentence in L62 omits it. (h) Decision 4 "the only form with any observation behind it" against L105 "its effect was not measured". (i) L162 excludes change 14 whole, though L87 adopts its rule of writing a task after its dependencies merge. (j) L11 "chapter 0 made complete" although guide 00:13 (state file and changelog in the same PR) is removed by section 5.

Clean: Header and status lines (L1-7); section 2 apart from the undefined "two-lens check" and the baseline point noted under "checked"; kernel statements 1, 3 and 7; section 8 (use outside the source project); section 14 (limits). In section 12 I found nothing against the bullets on the playbook, the glossary and rule register, per-workstream state files, the rebase rule (consistent with decision 6 and L113), new KPI rows (consistent with change 16 being listed as superseded) and the protected-path gate (consistent with L79). In section 13 the placement of changes 1, 2, 3, 11, 15, 16 and 8 is consistent with the body as far as I read the reconciled text. Decisions 2, 3, 6 and 8 match the body.

1. [high] v3-direction section 3 (kernel 5 and 6), section 4 (task block 1 and the Medium/High paragraph), section 6 (Gated, row 4)
   - Problem: Three answers to whether the agent may take an irreversible action: kernel 5 always stops, section 6 proceeds when the task names it, High needs the operator's go each time. Medium requires a deploy, and the Medium/High boundary is never defined.
   - Evidence: L45 "before an action that reverting its branch would not undo"; L99 "unless the task names it"; L62 "the operator's go before each irreversible action"; L46 defines only low.
   - Proposed fix: Kernel 5: add "that its task does not name". Kernel 6: add one clause stating what makes a step High, so the operator's go has a defined scope.
2. [high] v3-direction section 1 item 2 and kernel 2, against section 4 step 5, section 6 (Gated, row 5) and section 12 last bullet
   - Problem: Tests are among the "checks that count" but live in the branch the agent edits, and the document admits nothing mechanical stops weakening them. So "out of the coding agent's reach" and "cannot edit the check" do not hold for tests.
   - Evidence: L14 "The checks and their inputs are out of the coding agent's reach"; L58 CI runs "the tests"; L100 "no mechanical check in v3"; L156 "it stays a reviewer's job".
   - Proposed fix: Narrow L14 and kernel 2 to the task, the gate and CI configuration, and name tests in the branch as the exception that reviewers cover.
3. [high] v3-direction section 13 first bullet, against section 6 last paragraph and section 10 decision 4
   - Problem: Section 13 applies reconciled change 13 "as written", but that change keeps the stop on a failed checkpoint as the mandatory rule and leaves one repair only as an option. Section 6 and decision 4 do the opposite.
   - Evidence: 2026-12-23_reconciled-recommendations.md:114 "The stop on a failed checkpoint stays as the mandatory rule (README:14)"; v3 L105 "This changes one of the three constraints README:14 calls mandatory"; L160 lists 13 under "Apply as written".
   - Proposed fix: In L160 write "13, except its sentence that keeps the stop (see decision 4)".
4. [high] v3-direction section 12 bullet 5, against section 4 step 6, section 5 (row "Five reviewers fixed across tiers") and section 13 (change 12)
   - Problem: Section 12 refuses per-tier reviewer numbers as unobserved, and section 13 applies change 12 as written, which says "No per-tier numbers". Yet the body fixes the low tier at one independent review.
   - Evidence: L154 "Per-tier reviewer numbers ... None was observed"; L82 "low is one independent review"; L59 "At least one independent reviewer"; reconciled-recommendations.md:111 "No per-tier numbers: Claude's Low = 1 ... were not observed".
   - Proposed fix: In L154 write "Per-tier reviewer numbers above chapter 0's floor of one review", and note the same exception at change 12 in L160.
5. [medium] v3-direction section 12 bullet 3, against section 4 (constant-text paragraph) and section 5 row 2
   - Problem: Section 12 refuses a template for the agent instruction file as a file v3 "removes or shortens". Sections 4 and 5 move five kinds of constant text and the per-step setup-and-review content into it, so it grows and becomes load-bearing.
   - Evidence: L152 "a full agent instruction file: placeholders for files v3 removes or shortens"; L64 "Constant text (...) lives once in the project's agent instruction file"; L71 "Once, in the agent instruction file".
   - Proposed fix: Delete "and a full agent instruction file" from L152.
6. [medium] v3-direction section 4 steps 2 and 5, against section 1 item 2 and section 5 rows 3, 8 and 18
   - Problem: Preconditions are the stated safeguard for three removed elements, but only the agent runs them; step 5 does not list them among checks run outside its session. That conflicts with "the result that counts is produced outside the agent's session".
   - Evidence: L55 "The agent ... runs the preconditions"; L58 lists "the scope gate, the build, the tests and the acceptance checks"; L72, L77 and L87 name the precondition as what catches the failure.
   - Proposed fix: Add "the preconditions" to the list in step 5 (L58).
7. [medium] v3-direction section 7 first paragraph, with section 1 item 2 and kernel 4 and 8
   - Problem: "Share no edited line" holds only if path lists of open steps are disjoint. No step compares them, directory entries widen them, and a task can be widened mid-flight. "No dependency" is not "no shared path", and kernel 8 requires a check.
   - Evidence: L109 "Two steps with no dependency between them share no edited line"; L79 "directory entries allowed"; L96 "the operator widens the task on `main`"; L48 "Nothing is added to the method without its check".
   - Proposed fix: L109: replace "with no dependency between them" with "whose path lists do not overlap", and say the planning change is where overlap is checked.
8. [medium] v3-direction section 4 step 7, against section 5 (row "Version bump and changelog edit") and section 10 decision 3
   - Problem: Step 7 keeps "tag" after every merge, but section 5 and decision 3 remove the per-step version. In v2.3.1 that tag is the version, so the step has nothing left to tag.
   - Evidence: L60 "After the merge: tag and close, nothing else"; L76 "Set at release from the records"; L133 "No. Set it at release"; guide templates/agent-prompt.template.md:135 "- Tag `<version>`".
   - Proposed fix: L60: "After the merge: close, nothing else."
9. [medium] v3-direction section 5, paragraph "Kept as they are" (L90), against section 5 rows 5 and 7, kernel 4 and section 7
   - Problem: Two items "kept as they are" depend on things this section removes. Restart 3.5 reads the state file's Last verified date and each target's deployed version; the decision log is appended by any deciding session, though kernel 4 and section 7 confine it to planning.
   - Evidence: Guide 03:82 "reports the version you last deployed"; 03:83 "the `Last verified` date in the state file"; 03:72 "Every session that makes an architectural choice appends a line"; v3 L74, L76, L111.
   - Proposed fix: In L90 move "restart after a pause (3.5)" and "the decision log" out of "kept as they are" into the table, each with its one change.
10. [medium] v3-direction section 1 item 4, against section 10 decision 1
   - Problem: Two answers to what a "no" means. Section 1 says most of sections 4 and 7 can wait; decision 1 says stop. Three of the four main changes (checks out of reach, agent freedom, neutral text) do not depend on parallel steps.
   - Evidence: L18 "most of sections 4 and 7 can wait"; L131 "If no, take the reconciled patch path and stop here."; L13 to L16 list four changes, only the first about file ownership.
   - Proposed fix: L131: replace "and stop here" with "; sections 4 and 7 wait".
11. [medium] v3-direction section 11 trial 2 (L143) and section 10 decision 5 (L135)
   - Problem: Trial 2 and decision 5 say guide line 04:95 already asks for a High-tier trial of both styles. That line asks for the intent style on one low-risk step against the existing baseline. A reader would take the High trial as the guide's own.
   - Evidence: v3 L143 "The trial 04:95 already asks for: one High step each way"; guide 04-writing-prompts.md:95 "Trial the second style on one low-risk step, count escapes against the prescriptive baseline".
   - Proposed fix: L143: delete "The trial 04:95 already asks for:". L135: replace "the trial 04:95 asks for" with "trial 2".
12. [medium] v3-direction kernel 4, section 5 (version row) and decision 3 for "release"; section 2 L22; section 5 L82
   - Problem: "Release" edits the shared files, the version and the changelog, but section 4 has no release step, owner or trigger. "Two-lens check" and "the project's own escape record" serve as a basis or safeguard and are defined in neither document.
   - Evidence: L44 "Shared files change at planning or at release"; L76 "Set at release from the records"; L22 "this round's two-lens check"; L82 "The project's own escape record". grep: 0 hits for the last two in the companion.
   - Proposed fix: Add one sentence after step 7 saying who releases and which files it edits; replace "two-lens check" with what was done; delete or define "escape record".

## facts

Checked: About 190 statements, each against its primary source. (1) Guide at 450c446 by printing the cited lines: all 30 file:line references in both documents (README:9, :14, :22-26, :83; 00:10, 00:26; 01:21, 01:35, 01:47, 01:48; 02:11, 02:20, 02:56-62, 02:70; 03:64; 04:9-13, 04:95, 04:115-117; 05:64; 06:19, 06:33, 06:70-75; 07:36; template:7, :14, :17, :84-88; audit template:7; templates/README.md:19) and the section numbers 2.6, 2.7, 3.5, 4.5, 4.9. (2) Reconciliation report and reconciled recommendations, read in full: every K verdict and "raised by" entry used in the comparison's sections 2, 3, 4, 8 and in the v3 Basis column; each of changes 1 to 17 against v3 section 13; the 1,409-byte figure. (3) Working papers: agreement counts recomputed by script from the K "Raised by" column plus the Maps-to cells of map-carbon.md and map-claude2.md (result 1/6/10/15/14/14); verifier totals recomputed per claim from both verdict tables for Carbon (22 both confirmed, 54 narrower, 3 refuted, 79) and Claude-2 (20 both confirmed, 1 refuted by both, 4 adjudicated, 68); Carbon section 5 items and the six failing recommendations against verify-carbon-text/repro rows; every row of the measurement table against metrics-adopter.md; all four inventories' figures against their count sections; judges' probes A1, A2, A8, J1, J2 and "three designers' probes" against judge-control.md and judge-consistency.md. (4) Commands on the adopter at 4f7384f (read-only): sizes of all nine post-adoption prompts and check scripts, the 18 pre-window agent prompts, CURRENT-STATE.md at HEAD and b64cd77, producer-contract.md (94 lines, 28,970 B), the 587,220 and 648,886 B source sets, 610 files and 15,933,739 B in prompts/ and Docs/, consolidated audits 8,225 to 26,570 B, PLAN-045 dated 2026-11-22 and the one-repair text at development-process-guide.md:240. (5) Playbook: `wc -w` = 2,244; never 14, zero 12, every 17; the cited parts 0.4, 0.6, 0.7, II.1, III.1, III.2, III.3, IV.2, IV.3 and the 30 to 40 % and 55/45 figures. Not checked: the pre-window line counts (161, 116) and PR ratios beyond their match with metrics-adopter.md, the judges' probes themselves (not re-run), and the author's own [M] re-checks.

Clean: Comparison: Sources; section 2 table rows (all 17 rows and their verdicts match; only the summary counts are off); section 3 (all seven rows, including "one critical, seven high", "17 text edits, 1,409 bytes fewer" and the three refuted Carbon claims RS-3.2b, PF-4.0, GT-4.1b); section 4 (all eight corrections and the list of missed clusters); section 5 (all bullets, the three corrected labels, the six recommendations that do not work); section 6 apart from the two rows reported (the other nine rows and the four reading bullets match metrics-adopter.md); section 7 bullets on paperwork, constraints and obstacles; section 8 (word counts, playbook part references, table); section 9. v3-direction: section 1; section 2 "Not supported" list and bullets 1 to 5 and 7 as figures; section 3; section 4; section 5 table (all guide line references and K attributions in the Basis column match, including template:7, :14, :84-88, 02:62, 06:19, 06:70-75, 01:35, 01:48, audit template:7, 05:64, and the judges' adjacent-row probe J1); section 6 (README:14 names exactly three mandatory constraints, quoted correctly; the adopter's one-repair rule is dated 2026-11-22); section 7 (A8 reproduced by a judge; clean merges from three designers' probes, not re-run by the judge); sections 8 and 9; section 10 except decision 5's reference to 04:95; section 12's probe results (protected-path gate passed a replaced Makefile test target and a new conftest.py); section 13's descriptions of changes 1, 3, 4, 5, 6, 7, 8, 9, 10, 11, 14, 15, 16; section 14 (01:21 quoted correctly).

1. [high] v3-direction, section 13 (against section 6 and decision 4)
   - Problem: Change 13 is listed under "Apply as written". Change 13 keeps the stop on a failed checkpoint as the mandatory rule and declines the one-repair exception. Section 6 and decision 4 adopt one repair and say this changes that mandatory constraint.
   - Evidence: 2026-12-23_reconciled-recommendations.md:114: "The stop on a failed checkpoint stays as the mandatory rule (README:14). Claude's one-repair exception does not cure brittle counts". v3 section 6: "a failed check of its own work is repaired once, then stops".
   - Proposed fix: Move 13 out of the first bullet: "13 in part (count rule, no weakened tests); its stop rule is replaced by section 6."
2. [high] v3-direction, section 13 (against section 4 step 6, section 5 row "Five reviewers", section 12)
   - Problem: Change 12 is "apply as written", but it gives no per-tier numbers and rejects Low = 1 as not observed. Sections 4 and 5 set low to one reviewer, and section 12 refuses per-tier reviewer numbers. Change 2 as written keeps the `cat VERSION` check that section 5 removes.
   - Evidence: reconciled-recommendations.md:111: "No per-tier numbers: Claude's Low = 1 and Neon's Low = 1–2 were not observed"; :28: `chk VERSION '<value from the live-extract table>' "$(cat VERSION)"`. v3 section 5: "low is one independent review".
   - Proposed fix: In section 13 list 2 and 12 as "in adapted form". In section 12 delete "Per-tier reviewer numbers," or say low = one is chapter 0's existing rule (00:11).
3. [medium] v3-direction, section 11 item 2 and section 10 decision 5
   - Problem: The text says 04:95 already asks for the High-tier trial, one High step each way. 04:95 asks for a trial of the intent style on one low-risk step against the prescriptive baseline. No High-tier trial is asked for in the guide.
   - Evidence: 04-writing-prompts.md:95: "Trial the second style on one low-risk step, count escapes against the prescriptive baseline, and let the data decide the mix."
   - Proposed fix: Replace "The trial 04:95 already asks for:" with "04:95 asks for this trial at low risk; here at High:". In decision 5 write "until trial 2 has run".
4. [medium] v3-direction, section 2, bullet 6 ("Every size budget is prose...")
   - Problem: "The source project overran all of them within 37 days" is false for the producer contract. Its budget is about 150 lines (05:58, 07:15) and the adopter's contract is 94 lines. The comparison's own section 4 says it is inside the limit.
   - Evidence: Reconciliation K52: "its contract grew 57 % within 150 lines". `git show HEAD:prompts/producer-contract.md | wc -lc` on the adopter: 94 lines, 28,970 bytes.
   - Proposed fix: Write "overran the state-file and decision-log budgets within 37 days".
5. [medium] v3-direction, section 2, heading of the "Supported" list
   - Problem: The list is labelled "confirmed by the reconciliation or by this round's two-lens check". Three bullets (11 to 12 documents and 6 of 68 items; 14 of 33 constraints; 36 template lines) come from single-agent inventories that neither the reconciliation nor the two verifiers checked.
   - Evidence: Comparison section 7: "One agent each ... the classifications are that agent's judgment". Section 9: "The inventories and the measurements are each one agent's work. I re-checked a sample". Sources: inventory-ceremony.md:150, inventory-agent-constraints.md:71-75, inventory-applicability.md:41.
   - Proposed fix: Change the label to "Supported (by the reconciliation, by this round's two-lens check, or by one agent's inventory where marked)" and mark those three bullets "inventory".
6. [medium] v3-direction, section 5, sentence "Kept as they are, because they are neutral and no audit refuted them"
   - Problem: Three items in the list are not kept as they are. Section 13 applies change 15, which edits 4.9, and part of change 17, which edits 3.5. The decision log has no row limit in v2.3.1; change 10 adds it. K27 and K30 confirmed defects in 3.5 and 2.7.
   - Evidence: reconciled-recommendations.md:127 and :129 edit 04:114 and 04:116; :137 edits 03:85-86; :94 adds "rows ≤ 300 B, checked". 03-state-and-continuity.md:72 states no size limit for a row.
   - Proposed fix: Write "Kept, with the reconciled edits where section 13 applies them" and delete "as they are" and "and no audit refuted them".
7. [medium] Comparison, section 6, table row "Agent prompt size"
   - Problem: The Before cell "24 to 33 KB" covers only the last two steps of the window (v7.7.1.0, v7.7.1.1). The 18 agent prompts of the window's steps range from 5 to 33 KB, so the row overstates the starting size.
   - Evidence: `git ls-tree -r -l HEAD -- prompts` on the adopter: v7.6.8.2 5,462 B, v7.6.10.0 6,656 B, v7.6.9.4 33,214 B. metrics-adopter.md C1 labels the two rows "pre-adoption, for reference".
   - Proposed fix: Change the cell to "5 to 33 KB".
8. [medium] Comparison, section 6, table row "Per-step check script"
   - Problem: "Larger in eight of nine steps" is not in metrics-adopter.md and does not reproduce as a comparison with the agent prompt, which is the reading the previous row suggests. The script is larger than the prompt in six of nine steps.
   - Evidence: `git cat-file -s` at 4f7384f: checks.sh is smaller than the prompt in v7.7.1.4 (119,007 against 244,187), v7.7.2.2 (199,934 against 306,737) and v7.7.3.1 (252,642 against 273,141).
   - Proposed fix: Write "larger than the step's prompt in six of nine steps", or delete the clause.
9. [low] Comparison, section 1 item 2 (against the table and last paragraph of section 2)
   - Problem: "Four of six raise nine more" disagrees with the table, which has ten rows marked 4. The tail counts (16, 13, 14) sum to 60 only with ten. Recounted from the map files with the table's own convention, three audits raise 15 and two raise 14.
   - Evidence: Rows marked 4: K13, K20, K11, K19, K21, K22, K46, K55, K56, K59. 1+6+10+16+13+14 = 60. K58 ("Neon DOC-2; Claude F27 refuted it", plus Claude-2) counts 2 if treated as K13 is.
   - Proposed fix: Change "nine more" to "ten more"; change "Sixteen" to "Fifteen" and "Thirteen" to "Fourteen", or state that K58 counts Claude-1.
10. [low] Comparison, section 7, bullet "Serial dependencies"
   - Problem: The breakdown does not sum to the total: 25 + 14 + 7 = 46, not 47. The inventory has a fourth class with one item, and two of the seven "essential" items apply only under a project condition.
   - Evidence: inventory-serialization.md:262-270: "47 items"; "incidental ... 25"; "... 14"; "essential: 7 (S25, S26, S35, S43, S44; plus S28 and S37 ...)"; "stated premise of the guide, not derived from the two rules: 1 (S34)".
   - Proposed fix: Add "and 1 is a stated premise of the guide (README:9)".
11. [low] Comparison, Method, step 2
   - Problem: "Every claim that was not the same as a reconciled one (79 and 68)" is inexact for Carbon. 84 of its 133 rows are not "same". The five non-same rows of claims Carbon rejected itself were not sent to the verifiers.
   - Evidence: map-carbon.md section 3: all 133, same 49; self_rejected 7, same 2. verify-carbon-repro.md:5: "the 79 Carbon claims ... (33 findings, 8 numbers, 38 recommendations)".
   - Proposed fix: Write "Every finding, number and recommendation that was not the same as a reconciled one (79 and 68)".
12. [low] v3-direction, section 12, second bullet
   - Problem: The artifact table is attributed to "my own earlier recommendations 8 and 9". In the Claude-2 recommendations the artifact table is item 5; items 8 and 9 are the glossary and the rule register.
   - Evidence: 2026-12-23_claude-2_recommendations.md:50: "| 5 | One artifact table: artifact, author, when, which PR, checked by whom."; :60 "| 8 | A glossary"; :61 "| 9 | One rule register".
   - Proposed fix: Write "(my own earlier recommendations 5, 8 and 9)".

## walkthrough

Checked: Walked all seven cases through /home/user/audit-branch/Audit-Methodology/2026-12-24_v3-direction.md sections 3, 4, 5, 6, 7, 10, 12, 13 (read in full, with the companion comparison document): (a) two people, two independent small steps in a web service; (b) High-tier data migration; (c) urgent fix; (d) file outside the path list; (e) wrong acceptance check; (f) library with no deployment target; (g) fabricated passing result in the change-request body. Text checked against the guide at 450c446: templates/scope-gate.py (whole), 00-minimum-workflow.md:1-40, 02-operating-model.md:10 and 27-64, 04-writing-prompts.md:109-117, README.md:9-27; against 2026-12-23_reconciled-recommendations.md changes 4 to 7 and 14 and reconciliation-report.md:67 (K35); against working papers judge-control.md:1-70 and 98-121, design-parallel.md:22-27 and 98, design-agnostic.md:78, inventory-applicability.md:100. Probes in /tmp/claude-0/s/983388445139/scratchpad/wf2/walk-gate/ (toy repo r, bare origin, gate copied from the guide and run from the origin/main copy): P1 directory entry with the unmodified gate, exit 1; P2 task file fed without extraction, exit 1 (five text lines read as allowed paths); P3 record file at an unlisted path, exit 1; P4 one branch fed two different tasks' lists, exit 1 and exit 0; P5 overlapping lists with my own three-line prefix patch on a scratch copy, both gates exit 0 and git merge-tree exit 1; P6 operator widens the task on main, list from the main tip exit 0 without updating the branch, list from the merge-base exit 1; P7 depth-1 clone, exit 2. Not checked: any hosted CI or platform behaviour, any real project, the judges' own probes. Nothing under GUIDE, AUDITS, PAPERS, DOCS or ADOPTER was modified.

Clean: No case is free of gaps. Parts that hold as written: (a) changelog line and status no longer live in shared files, the serial human merge and the one-build target are named, and two green steps breaking main is stated as unsolved (section 7). (d) the agent has an answer (stop), and widening on main works without updating the branch when the list is read from the main tip (P6). (e) the agent's own conduct is covered: never edit the check, flag an instruction that seems wrong. (g) fabricated build, test or acceptance output is caught by step 5 on the head it ran on, and an agent edit to the task file or the gate fails the gate read from main. (b) the rollback run once and the operator's go before each irreversible action are named. (f) version at release and placeholder-only templates fit a library.

1. [high] v3-direction.md section 4 (steps 3 to 7, High tier) with section 6 row 4; cases b and c
   - Problem: No step says when a deploy or migration runs. Step 7 excludes anything after the merge, so a production migration runs from an unmerged branch at an unstated point relative to steps 5 and 6. Kept rule 4.9 makes production release a human decision.
   - Evidence: v3:60 "After the merge: tag and close, nothing else." v3:99 gated "unless the task names it". v3:90 keeps 4.9; guide 04:115 "production release is a separate, human decision with its own evidence".
   - Proposed fix: Section 4, one clause: "Where an irreversible action falls relative to steps 5 and 6, and who performs it, is not settled here."
2. [high] v3-direction.md section 1 item 2, kernel 2, section 4 steps 4 and 5 and the Medium line; cases g, b
   - Problem: Running-system evidence is posted by the agent (step 4) and is not in step 5's list of things run outside its session. A fabricated device or service result at Medium or High has no named catcher, against kernel 2 and the section 1 claim.
   - Evidence: v3:57 "Check output and evidence go into the change-request body". v3:58 lists only "the scope gate, the build, the tests and the acceptance checks". v3:14 "the result that counts is produced outside the agent's session".
   - Proposed fix: Narrow v3:14 to "build, test and acceptance results". Add to v3:62: "who collects the running-system evidence is open; if the agent does, only review checks it."
3. [high] v3-direction.md section 7 first paragraph, kernel 4; cases a, c, d
   - Problem: "No dependency" is taken to imply "no shared edited line". Nothing compares the path lists of open tasks, and directory entries make overlap easy. A hotfix or a widened task that needs a file another open step lists has no rule.
   - Evidence: v3:109. Probe (gate patched for directories): T3 lists src/, T4 lists src/b/b.py, both need nothing; both gates exit 0; git merge-tree exit 1. design-parallel.md:98 "Two steps with overlapping scope are not forbidden."
   - Proposed fix: v3:109: "Two steps whose path lists do not overlap share no edited line. Nothing in v3 compares the lists; the planner sequences overlapping steps."
4. [medium] v3-direction.md section 4 step 5 with decision 2; cases a, g
   - Problem: Step 5 reads "the task" on main, but with several tasks on main nothing says how a branch is bound to its task. If the branch name or the change-request body decides, the agent picks its own gate input, against kernel 2.
   - Evidence: v3:58; v3:132 "can carry several independent tasks". scope-gate.py:39 takes one --allowed file from the caller. Probe: branch editing src/b/b.py, fed T1's list exit 1, fed T2's list exit 0.
   - Proposed fix: Step 5, add: "Which task a branch belongs to is named by the operator, not the agent; how is open."
5. [medium] v3-direction.md section 4 steps 5 to 7, section 13 second bullet; case g
   - Problem: Step 5 runs before review; review fixes create a new head, and step 7 names no condition. Without CI, nothing says the operator re-runs the checks on the head that is merged. Reconciled change 5 said so and is marked superseded.
   - Evidence: v3:58 "on the head"; v3:60 "The human merges."; v3:161 "Superseded by structure: ... 5, 6, 7". Reconciled change 5: "run again after any later commit".
   - Proposed fix: Step 7: "The human merges a head on which step 5 passed."
6. [medium] v3-direction.md kernel 5 and section 1 item 2 against section 6 row 1 and section 5 row "Exact file list"; case d
   - Problem: Kernel 5 and section 1 give three stop reasons "defined by a property"; section 6 adds a fourth, the path list, which is a list of cases. Widening it needs a change on main (serial planning, human merge): an unacknowledged wait per unforeseen file.
   - Evidence: v3:45 "stops when a precondition of its task is false, before an action that reverting its branch would not undo, and when a check still fails after one repair". v3:96 "stop, the operator widens the task on `main`".
   - Proposed fix: Add the path stop to kernel 5. v3:79, add: "An unlisted file still stops the step (Carbon RS-2 reduced, not removed)."
7. [medium] v3-direction.md section 5 row "Exact file list for every step" (line 79) and section 4 step 5
   - Problem: "The same gate" cannot do what the row describes. The v2.3.1 script matches exact paths and reads a plain list file, so directory entries, reading the list out of a task file and the record file's path need changes the document omits.
   - Evidence: scope-gate.py:67 set difference. Probe, unmodified copy from main: entry src/a/ with new src/a/a2.py exit 1; unlisted record file exit 1; depth-1 clone exit 2. design-parallel.md:27 "Three-line patch".
   - Proposed fix: v3:79 last cell: "The gate, with a patch for directory entries and a list extracted from the task (neither written yet); fails closed on unlisted paths."
8. [medium] v3-direction.md kernel 6 and section 4 tier paragraph (line 62); cases f, b, c
   - Problem: Three tiers, one criterion with two outcomes: nothing separates Medium from High. A library has no running system, so Medium's only added check has no object. A production fix needs a deploy that section 6 calls irreversible, so it is not low.
   - Evidence: v3:46 "A step that a revert undoes is low." v3:62 "Medium adds evidence from the running system". design-agnostic.md:78 had a Medium criterion: "still undone by a revert".
   - Proposed fix: Kernel 6, add: "The line between Medium and High is not defined here." v3:62: "evidence from the running system, where the project has one".
9. [medium] v3-direction.md section 12 fourth bullet with section 4 step 1 and decision 2; case c
   - Problem: "The low tier is the hotfix lane" hides that a low step needs its task file merged to main by a planning change before the branch is cut. An urgent fix therefore waits for two human merges, and planning is listed as serial.
   - Evidence: v3:153. v3:54 "It is on `main` before the branch is cut". v3:132 recommends "A planning change". v3:111 serial: "planning, which edits the plan and the decision log".
   - Proposed fix: v3:153, replace the last sentence: "An urgent fix runs as a low step and still waits for its task to reach main (decision 2)."
10. [medium] v3-direction.md section 4 step 3, section 6 rows 1 and 2, section 5 last row; case e
   - Problem: A wrong acceptance check has no route. The agent may not edit it, and only the path list has a stated correction path. "Execution finds the next defect" covers a check that fails wrongly; one that passes wrongly is left to one reviewer at Low.
   - Evidence: v3:98 "Edit the task, its checks, the gate or CI configuration: never". v3:96 names only "widens the task". v3:88. v3:62 puts the independent task read at High only.
   - Proposed fix: v3:96: "Change a path outside the list, or meet a check that seems wrong: stop, the operator changes the task on `main`."
11. [low] v3-direction.md section 13 third bullet with section 4 steps 2 and 3 and section 6; cases d, e
   - Problem: v3 defines four stops and no way to resume after one. Reconciled change 14 carried the only resume line (K35) and is excluded whole if decision 1 is yes. Step 2 says only "branches, opens the change request".
   - Evidence: v3:162 "Excluded if decision 1 is yes: 14". Reconciled change 14, setup:13: "Resuming after a STOP: skip 1)-2) ...". grep for "resum" in the v3 document: no match.
   - Proposed fix: v3:162: "Excluded if decision 1 is yes: 14, except its resume line (K35), which v3 still needs."
12. [low] v3-direction.md section 4 step 7 against decision 3 and section 5 row "Version bump"; case a
   - Problem: Step 7 keeps a tag after every merge, while decision 3 and section 5 remove the per-step version. In v2.3.1 that tag is the version tag, so the actor has no name for it.
   - Evidence: v3:60 "After the merge: tag and close, nothing else." v3:133 "Set it at release". Guide 02:10 "a version tag when it changes shipped behavior".
   - Proposed fix: v3:60: delete "tag and", or write "close; the tag is set at release".

## silent-drops

Checked: 71 distinct protective rules accounted for, read from README.md:14-26, 00, 02 to 06, templates/agent-prompt.template.md and templates/setup-and-review.template.md at 450c446 (plus restart-checklist, decision-log, CURRENT-STATE and planning-assumption-audit templates for the reverse check), each compared with /home/user/audit-branch/Audit-Methodology/2026-12-24_v3-direction.md by reading and by grep. 17 are SILENT: reading limits (00:8, 03:27); freshness (03:48); one role per session (02:25); generated files (02:21); template:15; template:18; stop comment format (04:50-62); testing belongs to the agent (04:99); deployment hygiene (04:101); credentials (04:103); self-containedness test (4.8); live-extract table (05:42); block B kept from the agent (setup:3); long-running evidence (06:50); phase closure (6.4); calendars (6.6); per-step lessons and DO-NOT list (04:24, 04:29). Findings 3 to 7, 10 and 12 cover 13 of them; not reported singly, as weakly covered or low: 04:101, 4.8, 05:42, 04:24/04:29. Reverse check done on all eight items of the "Kept as they are" sentence (findings 1, 8, 9). The comparison document was only grepped for the same terms; no finding is raised against it. Note: section 14 of the document itself says a dropped-rule check is still owed.

Clean: 54 of 71 treated explicitly (kept, changed or dropped with a citable section or row). Of these 54, 5 are still reported because the stated treatment contradicts another part or does not cover the loss: restart 3.5 (finding 1), running-system evidence of 00:12 (finding 2), step-specific reviewer checks (finding 6), decision-log line per step (finding 8), state lives in the repository against the tracker (finding 11). The other 49 are consistent, including human merge, evidence in the PR body, untrusted content as evidence, rollback exercised, least privilege, deployment targets named, routing of recommendations, superseding line, assumption audit, assess-then-fix, handoff (dropped explicitly), precedence line (dropped explicitly).

1. [high] v3-direction section 5, kept list (line 90) against lines 74 and 78 and decision 3
   - Problem: Restart after a pause (3.5) is listed as kept as it is. Its steps 1, 2 and 5 read and update `Last verified` and compare each target with the version last deployed. Lines 74 and 78 and decision 3 remove those records.
   - Evidence: 03:83 "the `Last verified` date in the state file"; 03:82 "reports the version you last deployed"; 03:86 "updates `Last verified`". v3 line 78: "Build per target kept in a state-file table | Read from the target".
   - Proposed fix: Remove "restart after a pause (3.5)" from the kept list; add one row saying which record replaces `Last verified` and the last-deployed build in its steps 1, 2 and 5.
2. [medium] v3-direction section 1 item 1 (line 11) and section 4 (line 62)
   - Problem: Section 1 calls v3 chapter 0 made complete, with the one-page workflow as the lowest tier. Chapter 0 requires running-system evidence at any size for hardware or live services. v3 moves it to Medium without a row in section 5.
   - Evidence: 00:12 "For anything that runs on hardware or against a live service, the evidence comes from the running system, not from the code." v3 line 62: "Medium adds evidence from the running system".
   - Proposed fix: In line 62 write "A step whose change runs on hardware or a live service, at any tier, adds evidence from the running system", or add the narrowing as a row in section 5.
3. [medium] v3-direction section 4 step 5 (line 58) and kernel 2 (line 42); no row in section 5
   - Problem: Rule 4.7 (the agent runs every test a shell allows; pushing tests to the operator loses the evidence trail) has no row. Step 5 and kernel 2 make CI or the operator produce the results that count, so who produces running-system evidence is undefined.
   - Evidence: 04:99 "Prompts that push testing to the operator lose the evidence trail and the agent's chance to catch its own regression." v3 line 58: "Continuous integration or the operator runs the scope gate, the build, the tests and the acceptance checks".
   - Proposed fix: Add one row to section 5 for 4.7: say who produces the running-system evidence that counts where CI cannot reach the target.
4. [medium] v3-direction section 4 last paragraph (line 64) and section 5 kept list (line 90)
   - Problem: The no-credentials rule is not part of 4.9, the only trust text v3 keeps and carries into the agent instruction file. It sits in 4.7, the template's DO-NOT list and Block B row 9. The document never mentions credentials, secrets or tokens.
   - Evidence: 04:103 "Keep credentials, tokens and private keys out of prompts, PR bodies and posted logs."; template:76 "Do NOT put credentials or tokens in commands, PR bodies or logs". grep -ci 'credential\|secret\|token' on the document returns 0.
   - Proposed fix: In line 64 change "the rules of 4.9" to "the rules of 4.9 and the credentials rule of 04:103".
5. [medium] v3-direction sections 5 and 13 (whole document)
   - Problem: Phase closure (6.4) is neither kept, changed nor dropped; the word closure does not occur. Its issue sweep, plan-versus-delivery comparison, method update and state re-verification have no home. Release appears in kernel 4 and line 76 but is not defined.
   - Evidence: 06:54 "Every phase ends with one closure step whose PR contains:"; 06:64 "skipping closure is how the source project arrived at a plan that contradicted its decision log". v3 line 44: "Shared files change at planning or at release".
   - Proposed fix: Add one row to section 5: "Phase closure (6.4) | kept as the release change that edits the shared files", or state that it is retired and why.
6. [medium] v3-direction section 5, row "Per-step setup-and-review file" (line 71) and line 64
   - Problem: The row says "Its text is a per-project constant" with "Unchanged content". The template holds three step-specific reviewer checks. Line 64 also puts the reviewer checklist into the agent's instruction file, which reverses "Never paste block B to the agent" without saying so.
   - Evidence: setup-and-review.template.md:39 "| 4 | <step-specific check: the interface contract, the data path, the migration, …> |" (also :40, :41); :3 "Never paste block B to the agent."; 04:12 "the reviewer checklist keyed to this step's changes".
   - Proposed fix: Change "Unchanged content" to "Constant rows unchanged; the step-specific reviewer checks (setup:39-41) become the task's acceptance checks; setup:3 retired".
7. [medium] v3-direction section 5, row "State-file edits in every PR" (line 74) and kernel 4 (line 44)
   - Problem: The freshness rule gets no replacement for the facts the state file keeps. Kernel 4 moves shared-file edits to planning or release, so a target or constraint changed by a step stays stale until then (the drift of 02:13). The last cell is a trial.
   - Evidence: 03:48 "If `Last verified` is more than one step old, the session runs verification"; 02:13 "the state file was a step behind". v3 line 74: "Trial 3 tests whether a fresh session still finds its place".
   - Proposed fix: In row 74 say when a kept fact changed by a step reaches the state file, and write "none until trial 3 has run" in the last cell.
8. [medium] v3-direction section 5 kept list (line 90) against section 7 (line 111) and kernel 4
   - Problem: The decision log is listed as kept as it is, but the row limit is new (reconciled change 10), and section 7 with kernel 4 places log edits at planning. Chapter 0 rule 8 and 3.4 make the line a deliverable of the deciding step or session.
   - Evidence: 00:14 "Anything you decided along the way gets one line in the decision log"; 03:72 "appends a line as a deliverable of that session". v3 line 111: "planning, which edits the plan and the decision log".
   - Proposed fix: Move the decision log from the kept list to a table row: "appended at planning from the records' decisions; row size checked (change 10)".
9. [medium] v3-direction section 5, sentence "Kept as they are, because they are neutral" (line 90) against line 84 and section 13
   - Problem: The stated reason is wrong for most items. Sections 2.6, 2.7, 3.5, 4.5 and 5.5 hold source-project narrative or paths that line 84 moves to examples/, and section 13 applies change 15, which rewrites 04:114 and 04:116 inside 4.9.
   - Evidence: 04:86 "`firmware/core/nvs-persistence.h: maybe_yield_nvs_scan_()`"; 02:97 "> **From the source project.**"; 03:82 "(in the source project - the firmware version flashed on each board)"; 2026-12-23_reconciled-recommendations.md:127 and :129 edit 04:114 and 04:116.
   - Proposed fix: Replace "Kept as they are, because they are neutral and no audit refuted them" with "Kept in substance; their source-project narrative moves as in the row above".
10. [low] v3-direction section 6 table, first row (line 96) and section 4 step 3; no row in section 5
   - Problem: The reading limits are reversed without a row in section 5. Chapter 0 rule 2 limits the agent to the state file and the task's files, and 3.1 calls loading history into an execution session a defect.
   - Evidence: 00:8 "The state file (`CURRENT-STATE.md`) and the files the task touches - nothing else."; 03:27 "Loading layer 5 into an execution session is a defect and complete anti-pattern." v3 line 96: "Read any file in the repository".
   - Proposed fix: Add one row to section 5: "Reading limits (00:8, 03:24-27) | retired; the agent reads what it needs | agent-constraints inventory C17".
11. [low] v3-direction kernel 3 (line 43) and section 6 (line 105) against lines 74 and 75
   - Problem: Kernel 3 names the repository and the running system as state, and line 105 says one mandatory constraint changes. Lines 74 and 75 make the tracker the home of status and routed recommendations, which touches a second one: state lives in the repository.
   - Evidence: 03:7 "the state that is not committed to the repository __does not exist__". v3 line 74: "Status is read from git, records and the tracker". v3 line 105: "This changes one of the three constraints README:14 calls mandatory".
   - Proposed fix: In kernel 3 write "in the repository, on the tracker, and what the running system reports", or delete "and the tracker" in line 74.
12. [low] v3-direction section 5 (table and kept list), section 3 kernel 5
   - Problem: No treatment at all for: one role per session (02:25); preamble rules 2 and 5 (template:15, :18; line 80 cites only :14); the stop comment format (04:50-62); never hand-editing generated files (02:21); long-running evidence (06:50); calendars from cadence (6.6).
   - Evidence: 02:25 "Keep every role in its own session"; template:18 "If you run out of context, STOP at the last completed checkpoint and report what remains." The document has no occurrence of "generated", "context", "health" or "famil" (grep -ci: 0).
   - Proposed fix: Add one line after the kept list that marks each as kept, moved to examples/ or retired, citing inventory ids C02, C05, C09, C10 where they exist.
