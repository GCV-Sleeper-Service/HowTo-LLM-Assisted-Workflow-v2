# Verification of the "Claude-2" audit, text and context lens

Task label: verify:claude2:text. Date: 2026-12-24.
Guide: `/home/user/HowTo-LLM-Assisted-Workflow-v2` at `450c446` (v2.3.1). Adopter: `/home/user/ESP32-GW-multi-sensor` at `4f7384f`.
Audit files checked: `inputs/01-pitfalls-and-reasoning-shackles.md`, `inputs/02-recommendations.md`.
Scratch: `/tmp/claude-0/s/983388445139/scratchpad/wf/verify-claude2-text/` (probes, copies, throwaway repositories). Nothing was written in the guide, the audits, the inputs or the adopter.

References: `R` = README.md, `00`..`07` = chapters, `CL` = CHANGELOG.md, `EX` = examples/esp32-gateway/README.md, `T-agent`, `T-setup`, `T-audit`, `T-state`, `T-assume`, `T-handoff`, `T-lint` (lint-rules-starter.md), `T-readme` = files in `templates/`. `Kxx` and "change n" are the reconciliation's clusters and changes.

Verdict words: confirmed (true as stated); narrowed (true only in the narrower form given); refuted; unverifiable. Severity is for the guide's stated goal (README.md:5-9), on the scale given in the task.

## 1. Summary

68 claims checked: 23 confirmed, 40 narrowed, 3 refuted, 2 unverifiable (section 6 lists each). Severity: 25 medium, 40 low, 3 not material. No claim reached severity high.

What the audit got right, beyond the reconciliation:

- T3 is real and has a precedent. An audit that quotes a linted phrase fails the starter linter (probe, exit 1). The source project's own linter carries an exclusion list for "files that legitimately quote forbidden patterns (audit reports, ...)" (`scripts/lint-prompts.sh:29-43`). The starter dropped that list.
- T5 and T6 reproduce. The scope gate matches exact paths only, and it passes when the state file did not change. Both are documented behaviour (`scope-gate.py:7-10`), so they are gaps in what is checked, not bugs.
- The link-check argument (O5, R18) holds on the guide's own rule. Broken links were fixed in two releases (CL:19, CL:37). A 30-line checker run on the old commits finds 1 broken anchor at `8c76384` and 2 at `c776ada`, and none at `450c446`. `lint-rules-starter.md:34` says a rule is added when its class has recurred. The reconciliation's reason for declining a link check speaks of a different drift class.
- O1's numbers reproduce exactly (`wc -w` per commit).
- C12 (two prescriptions for a small change; audit in every PR against non-trivial only) holds on the text.
- U4, U5, U7, N1, N2, N3 are true and were not in the reconciliation. All are low.

What the audit overstated:

- C1/S9 (self-certification). The facts are right. It is not a breach of the one rule as README:26 words it, because the checks are defined in advance by another party and "a review" is one of the allowed checks. What is missing is any independent re-run of the results the agent reports. Medium, not high.
- C6: "reviewer check 8 cannot pass as written" is wrong. The template drafts the audit in Task group N before the PR is ready (T-agent:92-97).
- C8, first half: K20's refutation stands. "Never code" at 02:20 is loose wording, not a contradiction.
- C9: "three lint rules mandated up front" is one rule (the cross-prompt reference) stated in three places (03:68, 04:76, 05:45).
- S2: the agent has two self-repair lanes, not one: failing tests (04:64) and review findings (06:25).
- S5: 02:84 applies the list to the state question only and separates behaviour in the next sentence. No conflict with 02:70.
- O4: chapters 1 to 7 attribute statements to the source project or mark estimates about 52 times. "The chapters do not carry the caveat" is false in general.
- U9: "no sentence is marked" is too strong. Three passages are attributed to the author (R:5, R:18-24, 02:97). None of the categorical defaults is marked.
- A4 measured the wrong files. The adopter's contract is `prompts/producer-contract.md`: 94 lines, 28,970 bytes.

Where the audit and the reconciliation disagree (relation "contradicts"), my reading of the primary source:

| Claim | Who is right | Why |
| --- | --- | --- |
| C8 (K20) | Reconciliation on the first half; the audit on the second half, in weak form | 02:20 is a role statement. 01:47 ("the prompt ... does the reasoning for them") does sit uneasily with 04:93 ("The agent writes the code"), but the tier design is coherent. |
| S5 (K28) | Reconciliation | 02:84: "Whether it works on the boards is a separate question". |
| D6, R14 (K28) | Reconciliation | 02:70 already states the three questions. Dropping the ranked list breaks 02:82, 02:84, 03:84 and restart-checklist:22. |
| D3, R3 (K19) | Both, on different failure causes | The reconciliation's reason (a repair cannot change a wrong expected value) is correct for wrong counts. It does not cover the agent's own slip. The adopter runs the two-type rule since 2026-11-22 (decision log, PLAN-045 item 4). Effect not measured. |
| D4, R2 (K02, K05) | Neither refutes the other | The CI variant works in a scratch repository. The reconciliation's three preconditions are real costs (a depth-1 clone exits 2, reproduced), not breakage. Change 4 leaves the list writable by the agent. |
| R17 (K20) | Reconciliation | No contradiction to fix. The wording edit is harmless. Model-tier advice per prompt style would have no observation behind it (04:95 says trial first). |
| A4 (K23, K52) | Reconciliation | See above. |

## 2. Probes run (all in scratch)

1. Starter linter, one line per file, exit code:
   - `Scope: see the previous prompt` -> 0 (missed)
   - `Scope: see v7.7.1.2 prompt.` -> 0 (missed)
   - `Scope: see the v7.7.1.2 prompt` -> 0 (missed)
   - `Scope: see v7.7.1.2 prompt for the list` -> 1
   - `Scope: see step 3's list` -> 1
   - audit-table row quoting `"## §9 - Post-Merge Deliverables"` -> 1 (L1)
   - audit-table row quoting `"Scope: see step 3's list"` -> 1 (L3)
   - `## §9 - Post-merge deliverables` -> 0 (case)
2. Change 3's proposed L3 pattern (`grep -ciE`): catches "see the previous prompt" and "(See v7.7.1.2 prompt.)"; does not catch "see the v7.7.1.2 prompt" (0 matches).
3. Scope gate, branch with `src/a.c` edited and new `tests/new_test.c`:
   - exact paths plus unchanged `CURRENT-STATE.md` in the list -> PASS, exit 0 (T6)
   - `tests/`, `tests`, `tests/*`, `tests/**` as entries -> FAIL, exit 1, `tests/new_test.c` out of scope (T5)
4. §2 block extracted from the agent template, filled with a wrong VERSION and a wrong count, build line `true` -> prints `1.2.3` and `1`, exit 0.
5. R2 mechanism (`tools/ci-gate.sh`, 12 lines): list and required-deliverables list read with `git show <merge-base>:<path>`.
   - code changed, state file not -> exit 1 ("required deliverable not changed")
   - code and state file -> exit 0
   - branch adds an extra file and adds it to the committed list -> exit 1 (both paths out of scope)
   - depth-1 clone -> exit 2 (no merge base)
6. R15, tests from an adopter layout: unmodified `run-tests.sh` with the tools under `scripts/` -> 2 passed, 29 failed. With `GATE=${GATE:-...}` and `LINT=${LINT:-...}` on lines 6-7 and the two variables set -> 31 passed.
7. R13, starter without L4 and L5: `run-tests.sh` -> 29 passed, 2 failed (cases at lines 55-56). With an empty `ERROR_RULES` the linter runs on bash 5.2 (WARN printed, exit 0). Not tested on bash older than 4.4.
8. R11, size rules of change 10 plus one agent prompt, on copies of the adopter's files: state file 69,750 > 8,192; 99 log rows > 300 B; contract 28,970 > 6,144; `v7.7.3.2-agent-prompt` 167,100 > 20,480. Exit 1.
9. Link checker (`tools/linkcheck.py`, relative links and heading anchors): `450c446` 58 links, 0 bad; `afec14c` 0 bad; `c776ada` 2 bad (both `#27-before-any-plan-the-assumption-audit`); `5e66de6` 0 bad; `8c76384` 1 bad (`02-operating-model.md#24-Risk-tiers`).
10. Word counts per commit (`git show <c>:<f> | wc -w`): chapters and README 8,357 (`2b3f597`, 2026-09-18), 9,762 (`78bb8b4`), 10,673 (`5e66de6`, v2.1), 12,304 (`c776ada`, v2.2), 12,469 (`afec14c`, `450c446`). Templates, tests, examples: 3,296 (`6ea3d86`, 2026-09-19), 3,462, 4,253, 6,006, 6,297. Files: 9, 19, 21, 24, 28.
11. `grep -rnoi audit --include=*.md .` -> 86. Whole-word "audit" -> 50.
12. Adopter sizes at `4f7384f`: decision log 170 lines, 128,003 B, 85th and 86th sorted line lengths 431 and 437, longest 9,732 B (9,731 characters); 147 table rows, mean 864. `prompts/producer-contract.md` 94 lines, 28,970 B. `Docs/development-process-guide.md` 399 lines. `Docs/planner-start-here.md` 134 lines. Step prompts v7.7.2.1, 2.2, 2.3, 3.1, 3.2: 115,699; 306,737; 158,519; 273,141; 167,100 B. Their `checks.sh`: 119,340; 199,934; 219,680; 252,642; 270,945 B. Lint rule comments `# L1:` to `# L11:`; L8 to L11 added in `1a7bf84` (2026-11-16); at adoption (`8062726`) L1 to L7.
13. `diff` of the adopter's `scripts/scope-gate.py` against the template: identical.

## 3. Findings, claim by claim

### Contradictions

**C1** (narrowed, medium). Facts confirmed: the agent runs the checks and posts the output (00:10, 04:101, 06:48), writes the audit with a verdict (06:33, T-audit:7) and grades its own decisions (06:36); reviewers compare pasted output (T-setup:36-38). README:26 asks for "a check that confirms it ... a build, a test, a grep count, a measurement from the running system, a review". The checks are written in advance by the producer, and five reviewers read the diff, so the rule as worded is met. The gap: nothing re-runs or cross-checks what the agent reports (no rerun text found by grep), and §2 prints no expected values (probe 4). 05:47 bans a self-report "from the producer"; 06:40 calls the agent's score "an indicator, not a proof", which is the same treatment (input, not evidence). So no literal contradiction. K13's narrow form plus K02, K05, K06 cover the consequences.

**C2** (narrowed, medium). Confirmed: 04:64 and T-agent:90 define a checkpoint as a test of what the prompt assumed, and T-agent:84-88, 04:30 and EX:7-16 place checkpoints after the agent's edits, where a mismatch can also come from the agent's own slip. "Contradiction" is too strong: 04:64 says "assumption or safety gate". The KPI point holds by logic: 06:40 and 06:73 count every save as a prompt error. The adopter split the two cases on 2026-11-22 (PLAN-045 item 4: "repairs its edit once").

**C5** (narrowed, medium). Three ownership conflicts confirmed: handoff (02:20 and 04:13 give the bundle to the producer; 03:64 "written or amended inside step N's PR ... by the coding agent"; T-handoff:3); assumption audit (02:19, 02:105 planner; T-assume:3 and 05:42 producer); per-batch metrics in a per-PR file (05:68; T-audit:1, :35). No sentence says through which PR a bundle reaches `main` (grep of "bundle" with commit, PR, merge, main, land, push). "Two sessions each assume the other wrote the file" is inference. 03:88 records a bundle "produced and never committed", but gives a pause as its setting, not an ownership mix-up.

**C6** (narrowed, medium). Refuted part: check 8 can pass, because T-agent:92-97 drafts the audit as a task group before the PR is ready, and T-agent:116 and T-audit:3 say it is completed after the last review. Confirmed: 06:33 alone says the agent "writes it ... after the last review round", and EX:42 quotes the source rule that the audit is in the branch before "ready". The flowchart deploys after review fixes (02:38-40) while the templates post evidence before review (T-setup:19, :36, :42). No text requires a rerun after review fixes (grep for re-run, rerun, redeploy, retake: no hits).

**C8** (narrowed, low). First half: K20 stands. Second half: 01:47 says the prompt "does the reasoning for them"; 04:93 says "The agent writes the code" for low and medium tiers. The guide's design answers it in part: 01:16 lists "Translate a precise, bounded instruction into working code" as what agents do reliably, and high-risk steps keep prescription. No advice on model tier per style exists.

**C9** (narrowed, low). 05:9 ("owns every rule it can express") against T-lint:3 and :34 ("added only after its defect class has recurred") is a real difference in policy. 03:68, 04:76 and 05:45 are one rule, not three. 05:43-44 are already recurrence-first. No retirement step exists (06:58-59 add; 05:54 keeps a line per linted rule). "05:56 cannot be met" depends on the reading: if a prose rule is one enforced only by prose, linting it lowers that count.

**C11** (confirmed, low). 03:49, 06:62, 07:10, T-state:49 against T-audit:45 and T-assume:27.

**C12** (confirmed, medium). 00:3 and R:16 send a small change to the one-page route (one review, no bundle). 02:10 and 02:58 make it a Low-tier step with a bundle, lint and the project's reviewer count. No sentence chooses for a project that already runs the full method; 00:17-25 gives project-level triggers. 02:11 lists the consolidated audit among the deliverables of every PR; 06:33 and T-audit:3 require it for non-trivial steps only. R:52 against 02:62 is the wording K14 already has (02:64 scopes the tier to producer-side cost).

**C13** (narrowed, low). Not a contradiction on a fair reading: 02:70 scopes the list to the state question, and "not a ranking to apply" is about disagreement between the three questions. Item 2 is in the list as evidence of state. 03:84 ranks documents that make claims about state. Residual: the list does not say that item 2 counts only as evidence of state, and two sources of the worked example (agent instructions, lessons file, 02:84) have no rank in 02:72-80.

### Terms

**U2** (confirmed, low). R:63 defines fix cycles as "review rounds after the first PR". 05:71 and T-audit:39 use "fix-cycle PRs" as a per-batch count without a definition.

**U3** (narrowed, low). Three wordings confirmed (02:64 effort; 06:75 "sessions"; 07:36). 07:36 does define the terms: "sessions spent on audits and methodology divided by sessions spent on steps that merge code". Code reviews are named in neither term. The conditional "exceeds 2:1 by construction" needs a reading that 07:36 does not support (K56).

**U4** (narrowed, low). Units: `Last verified` is a date (T-state:3); the trigger is "more than one step old" (03:48, T-state:78), and 07:38 mixes both ("Days since ... More than one step"). T-agent:94 bumps the date in every step PR, so the trigger fires only after a PR that skips the state file or after a pause. That is the designed case. My opinion: the weaker point is that the bump is not tied to any verification.

**U5** (confirmed, low). Five uses: planner's assumption audit (02:19, 02:105); producer's pre-batch assumption audit (T-assume:1, 05:42); independent audit of a bundle before dispatch (05:47, 02:59-60); consolidated audit of a PR by the coding agent (06:33); methodology audit (05:15). One template serves the third and the fourth (05:50).

**U6** (narrowed, medium). No template for any of the seven. Partly described: `AGENTS.md` (T-readme:19, one sentence, disclosed as "also create") and the session log (T-agent:96). No definition of place or form: process guide, critical rules list, lessons, errata. The contract has one sentence (05:58). 01:78's "see templates in this repo" is true for the state file and the decision log, false for `AGENTS.md` and CI path filtering (only a note at T-lint:33).

**U7** (confirmed, low). 05:47 and 02:59-60 require independent auditors, two from different families at High; 02:17-23 lists five roles and no auditor.

**U8** (confirmed, low). T-audit:7 against T-audit:13.

**U9** (narrowed, low). The word "opinion" marks no sentence (grep: R:14 and R:40 only). Attributed to the author: R:5 ("deep conviction of the author"), R:18-24, 02:97. The unlabelled categorical defaults K58 lists stay unmarked.

### Numbers

**N1** (confirmed, low). 01:29 (~800), 01:34 ("act on it before agents start failing"; ~2,000), 01:31 (2,300-line handler), R:65. The guide discloses the tension at 01:31 and tells the reader to use their own signal.

**N2** (confirmed, low). 03:15 (~2 K) plus 03:18 (10-20 K) is 12-22 K against 03:24's 10-15 K. 03:18 names reviewers as readers of the bundle; 03:25 leaves it out (K06). The figures are labelled approximate (03:20).

**N3** (narrowed, low). 01:37 and 03:18 as cited. 30 KB is about 7.5 K tokens at 4 bytes per token; that rate is the audit's estimate, and code may tokenize more densely. Units are mixed: tokens at 01:36 and 03:15-25; KB at 01:37, 07:16 and EX:54.

**N5** (confirmed, low). R:11 "seven chapters", R:34-41 lists 0 to 7. R:7 "six LLM platforms in five roles", R:70 names five vendors, and 02:15-23 counts the human Operator among the five roles. R:66 says "7 rules" in a row labelled "defect classes" and lists six classes; the rule count itself is right (K51).

### Tooling

**T1** (confirmed, medium). Probe 1. Change 3's pattern still misses the third phrase (probe 2).

**T3** (confirmed, low). Probe 1; T-audit:11, T-readme:11, T-lint:3. A new audit file has no baseline, so `--baseline` does not help. It fails closed. Source precedent: `EXCLUDED_FILES` in the source linter.

**T5** (confirmed, medium). Probe 3; `scope-gate.py:7`; 04:74 ("List files, not descriptions"); T-agent:16. With intent-style prompts the producer must predict every new file. EX:34 records one real stop from an incomplete list.

**T6** (confirmed, medium). Probe 3; `scope-gate.py:9-10` ("An allowed path does not have to change"). The only checks of in-PR deliverables are a §7 checkbox (T-agent:116) and reviewer item 8 (T-setup:43).

### Evidence status

**E6** (confirmed as inference, low). 05:36 and R:50 do not say whether the linter fired. With a blocking CI lint, merged prompts cannot hold a linted pattern outside the baseline. K47's timeline finding is stronger and makes this moot.

**E8** (confirmed, medium). R:57-66 names no method version; R:47 as quoted. K46 shows the figures predate most of v2.

### Reasoning shackles

**S1** (narrowed, low). Fact: one preamble for both styles (04:7, 04:23, T-agent:11-18); 02:21 "Executes literally". Not shown as a contradiction: "Execute them literally" governs the instructions, and an intent-style instruction leaves the code to the agent; 06:36 expects autonomous decisions. Whether it constrains a model's reasoning is opinion and untested.

**S2** (narrowed, medium). Five stop triggers confirmed (T-agent:17, :18, :43, :88, :104; 04:23); only the operator overrides (02:23); operator time is the scarce resource (01:45). Self-repair lanes are two: a failing test (04:64) and review findings (06:25). The stop is a stated mandatory constraint (R:14). No resume path exists (K35).

**S3** (narrowed, low). Unlabelled: KPI Target column (06:70-75), 6-12 steps (02:9), 150 lines (05:58, 07:15), 2:1 (07:36), x1.6 (06:88). Labelled as the source project's: 2,000 lines (01:34, 01:75, 07:11), ±40 % (06:87), five reviewers (02:62, 06:19).

**S4** (narrowed, low). 01:12 ties the table to the source project. No rule re-tests the table. Generic re-test mechanisms exist: 05:75 (keep or revert by data), 04:95 (trial), 01:31 (own signal), 06:61 (record behaviour change).

**S5** (refuted, not material). See section 1.

**S6** (narrowed, low). The cause at 01:27 is asserted, not tested. "Far below any context window" is an estimate (800 lines is roughly 8 to 12 K tokens; 01:36 speaks of 60-80 K token loads). K49: no failure near 800 lines is in the source record. The practical rule (use your own fix-cycle signal, 01:31) does not depend on the cause.

**S7** (confirmed, medium). Each release from v2.1 to v2.3.1 raised the word count (probe 10). 06:58-59 add lessons, rules, pitfalls and template text at every closure, with no removal step. The guide names the pattern as a failure (05:34, 05:56).

**S8** (narrowed, low). The guide states the limit itself (05:54, T-lint:3). 05:36 still words its evidence at class level.

**S9** (narrowed, medium). As C1.

**S10** (confirmed, low). Probe 11. Overlap of gate and checkpoint: 02:21 "checkpoint/gate", 04:26, 04:74 "scope checkpoint", EX:34 "scope gate".

### Origins

**O1** (narrowed, low). Numbers exact. Corrections: the 19 files date from 2026-09-19 (`6ea3d86`); of the 4,112 words added to chapters and README, 1,796 came in v2.2 to v2.3.1 (the review rounds, including the new 531-word chapter 0) and 2,316 before, in the author's own edits and v2.1. v2.2, v2.3 and v2.3.1 were committed on 2026-09-24. Seams checked with `git log -G`: "a comment cannot fail" and "not a ranking to apply" entered in v2.2 (`cc4768e`); "completed after the last review round" and "a rule is added only after" in v2.1 (`95557ed`); reviewer item 8 in v2.2 (`c776ada`); "owns every rule it can express" in the first upload. Cause is inference.

**O2** (narrowed, low). 06:25 and T-setup:26 differ by three words and mean the same. Two normative versions of the failure comment (04:52-60; T-agent:142-152); EX:23-27 is a dated quote of the source document. Section lists and the five questions exist in chapter and template with small differences.

**O3** (narrowed, low). The v1 text is not in these sources. Indirect support: the literal-execution preamble is in the source project's May 2026 prompts (`git grep` at `b64cd77`), "intent and acceptance" has no hit there, and CL:48 lists the two styles as new in v2.0. The "never code" half rests on C8's first half, which is not a contradiction.

**O4** (narrowed, low). See section 1. What holds: specific flat lines (02:9, 02:62, 04:15, 04:101; K57, K58).

**O5** (confirmed, low). `tests.yml` runs one script that covers the two tools. Probe 9. CL:13, CL:25. R:91 says the method was "applied to the guide itself".

### Adoption signal

**A2** (confirmed, medium). Probe 12. 431 is the lower median; the conventional median is 434.

**A3** (narrowed, medium). True for the last five version-step prompts under `prompts/phase7/`. Other agent prompts of the same weeks (`prompts/handoff/phase7/`) are 23 to 66 KB. 07:16 reads "Prompts over ~20 KB with fenced source blocks" and is the signal of pitfall 8, not a size budget.

**A4** (narrowed, not material). Line counts right; neither file is the contract.

**A5** (confirmed, not material). L8 to L11 were added two days after adoption. 05:56 expects lint rules to rise. Side fact: the adopter's L9 and L10 are different rules from the candidates the guide calls L9 and L10 (05:43-44, T-lint:26-27).

## 4. Recommendations

Feasible means: can be applied to the guide as written and does what it says without breaking another rule or gate.

| ID | Verdict | Result |
| --- | --- | --- |
| D3, R3 | narrowed | Feasible. It extends the existing "failing test" lane (04:64) to post-edit result checks and makes "checkpoint saves" match its own definition (06:40). It needs a rewording of "checkpoints stop the agent" (R:14, 02:47). It does not cure a wrong expected count; change 13 does that. The two are complementary. |
| D4 | narrowed | Feasible for gates CI can run on the head (scope, lint, build, tests, final-state checks). Not for §2, which tests the tree before any edit, nor for device evidence. The guide already assumes CI (01:35, 04:93). |
| R2 | narrowed | Works in scratch (probe 5). Precondition: the bundle's lists are on `main` before the branch is cut. The guide defines no such route, and in the adopter the bundle arrives with the step's own PR (`prompts/producer-contract.md` rule 1.2). The deliverables check needs a per-step list, because not every step changes the state file (03:32). |
| D5 | narrowed | A decision, feasible either way. "The minimum workflow is not the low tier" is a one-sentence edit. Making it the low tier changes 02:10 and 02:62 and has no observation behind it. |
| R12 | confirmed | Narrowing R:52 to producer-side verification matches 02:64 and 06:19. |
| D6, R14 | refuted | See section 1. Least fix, if any: one clause at 02:73. |
| R5 | narrowed | Feasible as added columns in the existing table at T-readme:5-17. It resolves C5 only once the ownership decisions are made; the route of a bundle to `main` is the part no reconciled change settles. |
| R7 | narrowed | Deleting the chapter copies of the review line, the failure comment and the PR sections is feasible. The five questions (02:107-111) are not verbatim in the template, so deleting them loses content. After deletion a uniqueness check has nothing left to watch (05:79). |
| R8 | narrowed | Feasible. It helps only if the text then uses the new names; otherwise it is one more place to drift. Change 14 already removes "batch". |
| R9 | narrowed | Feasible as a column format for a project's contract: the adopter's contract already tags each rule with what enforces it. As one register for the guide and the project it has no size bound and conflicts with "only the binding MUSTs" (05:58). |
| R10 | narrowed | Definitions are feasible. A command exists only for some KPIs. The drop rule would remove operator time, preventable findings and the session ratio, which 07:14, 07:36 and 05:62 use. |
| R11 | narrowed | Reproduced (probe 8). The linter's baseline mode keys on rule and line, so it cannot hold a file's size debt. 07:16 is not a prompt budget, so a prompt threshold must be chosen. |
| R13 | narrowed | Feasible. Removing L4 and L5 needs the two test cases removed in the same commit (probe 7). "Recurrence first" needs 05:9 and the three statements of the cross-prompt rule reworded. |
| R15 | narrowed | All four parts feasible (probes 1, 2, 6). Change 3's pattern still misses "see the v7.7.1.2 prompt". In an adopter's layout the template path and the patterns also differ, so the path override alone is not enough. |
| R16 | confirmed | Text edits only. |
| R17 | narrowed | See section 1. |
| R18 | confirmed | Probe 9. |
| L2 | unverifiable | Cannot be run here. Nothing in the guide blocks it. Cost as specified: 10 questions x 2 vendors x 3 runs, before and after. No evidence of how well it discriminates. |
| L3 | narrowed | Feasible, and it can be done in scratch repositories on the guide's templates without touching the project. At v2.3.1 seeds 1, 2, 3 and 5 pass undetected (probes 1, 3, 4; K02), and seeds 4, 6 and 7 have no mechanical gate, so the drill presupposes R1, R2, R4 and R11. |
| L4 | unverifiable | Cannot be run here. Byte measures are computable (probe 12). PR-platform measures were not checked. |

## 5. Limits

- One lens (text and context). No second checker reviewed these verdicts.
- History was read only on the checked-out `main` of the guide and the adopter (`git log`, `git show`, `git archive` into scratch). No other branch and no planning repository was read.
- The link checker approximates GitHub's anchor rules.
- Adopter facts show what one adoption did. They are not a comparison.
- Severity is my judgment on the task's scale. Statements marked "opinion" are mine.

## 6. Verdict table

| ID | Verdict | Severity |
| --- | --- | --- |
| C1 | narrowed | medium |
| C2 | narrowed | medium |
| C5 | narrowed | medium |
| C6 | narrowed | medium |
| C8 | narrowed | low |
| C9 | narrowed | low |
| C11 | confirmed | low |
| C12 | confirmed | medium |
| C13 | narrowed | low |
| U2 | confirmed | low |
| U3 | narrowed | low |
| U4 | narrowed | low |
| U5 | confirmed | low |
| U6 | narrowed | medium |
| U7 | confirmed | low |
| U8 | confirmed | low |
| U9 | narrowed | low |
| N1 | confirmed | low |
| N2 | confirmed | low |
| N3 | narrowed | low |
| N5 | confirmed | low |
| T1 | confirmed | medium |
| T3 | confirmed | low |
| T5 | confirmed | medium |
| T6 | confirmed | medium |
| E6 | confirmed | low |
| E8 | confirmed | medium |
| S1 | narrowed | low |
| S2 | narrowed | medium |
| S3 | narrowed | low |
| S4 | narrowed | low |
| S5 | refuted | not material |
| S6 | narrowed | low |
| S7 | confirmed | medium |
| S8 | narrowed | low |
| S9 | narrowed | medium |
| S10 | confirmed | low |
| O1 | narrowed | low |
| O2 | narrowed | low |
| O3 | narrowed | low |
| O4 | narrowed | low |
| O5 | confirmed | low |
| A2 | confirmed | medium |
| A3 | narrowed | medium |
| A4 | narrowed | not material |
| A5 | confirmed | not material |
| D3 | narrowed | medium |
| D4 | narrowed | medium |
| D5 | narrowed | medium |
| D6 | refuted | low |
| R2 | narrowed | medium |
| R3 | narrowed | medium |
| R5 | narrowed | medium |
| R7 | narrowed | low |
| R8 | narrowed | low |
| R9 | narrowed | low |
| R10 | narrowed | low |
| R11 | narrowed | medium |
| R12 | confirmed | medium |
| R13 | narrowed | low |
| R14 | refuted | low |
| R15 | narrowed | medium |
| R16 | confirmed | low |
| R17 | narrowed | low |
| R18 | confirmed | low |
| L2 | unverifiable | low |
| L3 | narrowed | medium |
| L4 | unverifiable | low |
