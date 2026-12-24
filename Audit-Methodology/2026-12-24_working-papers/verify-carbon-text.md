# Verification of the Carbon audit, text and context lens (label verify:carbon:text)

Date: 2026-12-24. Author: Claude (Anthropic), one specialist agent in a multi-agent review. Read-only on the guide, the audits, the inputs and the adopter. All probes ran on copies under `/tmp/claude-0/s/983388445139/scratchpad/wf/vct/`.

Sources:
- Guide: `/home/user/HowTo-LLM-Assisted-Workflow-v2` at `450c446` (working tree clean before and after).
- Carbon: `/home/user/audit-work/inputs/Carbon-1-pitfalls-and-reasoning-shackles.md`, `Carbon-2-recommendations-and-improvements.md`.
- Reconciliation: `/home/user/audit-branch/Audit-Methodology/2026-12-23_reconciliation-report.md` (K01-K60) and `2026-12-23_reconciled-recommendations.md` (changes 1-17).
- Adopter: `/home/user/ESP32-GW-multi-sensor` at `4f7384f` (working tree clean before and after). I read two history commits that are ancestors of that head (`b64cd77`, `8062726`) with `git cat-file -s` only.
- Mapping: `/home/user/audit-work/out/map-carbon.md`.

Reference style: `03:49` is `03-state-and-continuity.md` line 49; `template:58` is `templates/agent-prompt.template.md` line 58; `setup:32` is `templates/setup-and-review.template.md` line 32; `audit:7` is `templates/consolidated-audit.template.md` line 7; `lint:34` is `templates/lint-prompts-starter.sh` line 34.

## 1. Result in short

79 claims checked (33 findings, 8 numbers, 38 recommendations).

| Verdict | Findings | Numbers | Recommendations | Total |
| --- | ---: | ---: | ---: | ---: |
| confirmed | 11 | 3 | 13 | 27 |
| confirmed_narrowed | 19 | 5 | 25 | 49 |
| refuted | 3 | 0 | 0 | 3 |
| unverifiable | 0 | 0 | 0 | 0 |

No claim is high by the task's definition (control lost in normal use with no other safeguard). In every case either the failure stops the work (fails closed), or the operator still reads the reviews and merges (01:61, 01:63, 02:23).

What I consider the main points (opinion, based on the checks below):

1. Carbon's three headline contradictions do not hold as contradictions: "never code" (RS-1.1a), the F-8 breach (RS-3.2b) and the "deadlocks" (PF-4.0). On each the reconciliation is right on the text.
2. Carbon's cost argument behind RS-1 does not depend on that contradiction and is supported by a measurement the reconciliation did not make: in the adopter's two HIGH-tier prompts above 240 KB, fenced C++ is 70 % and 71 % of the file (section 3, probe P14). The guide itself names the alternative (README:51, 04:93) and asks for a trial (04:95). So R7a is not refuted by the refutation of K20.
3. The closed file list applies to intent-tier prompts too (RS-2a, confirmed), and the shipped gate can express nothing else (exact paths only, probe P1). Any relaxation (R8a) needs a gate change, not only a wording change.
4. Four Carbon recommendations that the reconciliation declined are checked as follows: R3a and R4a do not work in the form Carbon gives (reproduced), R10g works only in the reading that equals change 14, and R10h is not blocked by the reason the reconciliation gives (chapter 0 keeps 00:26); its real conflict is 00:3.
5. One correction to the mapping file: "3-6 per day" is in the guide, spelled out, at 01:43 ("three to six per day"). N-13 is therefore the guide's own figure.
6. One fact for the "unverified" list of the reconciliation (section 6, "adopters copy the templates as they are"): the adopter's `scripts/scope-gate.py` is byte-identical to `templates/scope-gate.py` (`diff`: 0 lines). Its linter is its own, older script (427 lines against 65).

## 2. Verdict table

Severity is for the guide's stated goal, for the form of the claim I stand behind.

### 2.1 Findings

| ID | Verdict | Severity | Form I stand behind | Evidence |
| --- | --- | --- | --- | --- |
| CC | confirmed_narrowed | medium | Three parts hold: gates with gaps, one step in flight, always-read files with no exit rule (the adopter overran them). "Markdown bureaucracy" is opinion: prose audits are added before dispatch, and the PR diff, CI and reviews remain. "Recreates v1" was not measured by the pitfalls' own signals. | K01, K02, K09, K34, K52; 06:13; 07:13-14; probes P1-P5, P13 |
| RS-1.1a | confirmed_narrowed | low | Not a contradiction on a fair reading: the producer's deliverable is a prompt, and it does not implement. True part: for prescriptive prompts, "allowed" at High tier and not required, the producer writes finished code, compiles it on a scratch branch, and two auditors read the prompt. | 02:20; 02:60 "Full prescription allowed"; 04:91; 05:46-47 |
| RS-1.1b | confirmed_narrowed | low | 03:23 budgets layers 1-3 plus the plan and names no source code. But 05:42 has the producer pull values from live `grep`, and the budgets are labelled approximate ("measure your own"). Carbon's cite 03:22 is the planning line. | 03:21-23; 05:42; README:14 |
| RS-1.3 | confirmed_narrowed | medium | Prescriptive prompts add producer-side coding, a scratch compile and prose audits before the agent applies the code. Verification is added, not moved: the PR still gets a diff, CI and reviews. The guide states this cost itself; 05:64 is not contradicted. | 04:91; README:51; 07:16, 07:26; 06:13; 04:95; probe P14 |
| RS-2a | confirmed | medium | Both prompt styles use one skeleton. §3 is a closed file list ("complete list; nothing else") and preamble rule 3 forbids any other file, also on intent prompts where the agent writes the code. | 04:7; 04:27; 04:74; 04:93; template:16, :58; probe P1 (a directory entry fails) |
| RS-2b | confirmed_narrowed | medium | The only sanctioned path for an unlisted file is STOP and an operator decision; no rule lets the agent add a path. The "local hack" is a possible agent behaviour, not something the guide forces. How often it happens is not recorded. | template:16-17, :106; 02:37; examples:34 (one recorded scope stop) |
| RS-2c | confirmed | low | The quote is exact: "The state file (`CURRENT-STATE.md`) and the files the task touches - nothing else." Read fairly it limits the context the operator supplies, not what a tool-using agent may read; the text does not say that. | 00:8; 02:21; 03:27 |
| RS-3.1a | confirmed_narrowed | low | True as text: a mid-tier literal executor runs assess-then-fix. Narrowed: the operator holds "judgment on findings" and reads every review; the verbatim line follows the inline reviews, and the audit covers all reviewers. | 01:47; 02:21-23; 01:61; 06:23-27; audit:15-18 |
| RS-3.1b | confirmed_narrowed | low | No text lifts or restates §3 for review fixes, so preamble rule 3 still binds. Not "cannot be fixed": the finding can become an issue or go to the operator. Since no gate re-runs after review (K05), an out-of-scope fix would also go unchecked. | template:16; setup:26; 06:35; audit:13 |
| RS-3.2b | refuted | low | F-8 and the "no self-report file" rule are producer-scoped, and the guide labels the agent's score "an indicator, not a proof". The operator merges. The narrow gap (K13) is a separate claim. The reconciliation is right. | 05:19, 05:30, 05:47; 06:40; 02:23 |
| RS-4.1 | confirmed_narrowed | low | 01:35 recommends ("prefer") fragments, a deterministic assembly step and a CI identity check, which presumes committed artifacts; 01:74, 07:11 and two templates carry the same model. It is a default (README:14). The guide never names ordinary modules with ignored build outputs. | 01:35; 01:74; 07:11; CURRENT-STATE.template.md:63; template:61 |
| RS-4.2 | confirmed_narrowed | low | By construction, L6 and the regenerate-then-check rule exist only because generated files are committed, and regenerated artifacts lengthen scope lists. The F-6 link is inference: the guide attributes F-6 to uncompiled code in prose. | 04:69; 04:74; 05:28; 05:46; adopter: 5 of 9 fragments have no `#include` (P15) |
| PF-1b | confirmed_narrowed | not_material | L3 and 04:76 do forbid cross-prompt references. They apply to prompts and handoffs, not to the state file or the decision log that PF-1 measures. Any effect on prompt size is unmeasured; prompts may still cite repository files. | lint:16; 04:76; 04:25; 03:68 |
| PF-1c | confirmed_narrowed | medium | The mechanism is in the text (no exit rule for rows; append-only log) and the adopter overran both budgets in 37 days. "Repeats pitfalls 5 and 6" is shown only as corpus growth; the pitfalls' signals were not measured. Part of the growth breaks the guide's own one-sentence rule. | 03:49; 03:72; decision-log.template.md:3; 07:13-14; adopter 8,129 to 69,750 B; rows mean 865 B (P13, P16) |
| PF-2.1 | confirmed_narrowed | medium | Every step PR edits the state file's top lines and the changelog. VERSION changes only on steps that change shipped behaviour, and the decision log only when a decision is made. Where two open PRs do all four, all four files conflict (reproduced). | template:94-95; 02:10; 03:72; probe P11 |
| PF-2.3 | confirmed_narrowed | low | The flowchart deploys before the merge, to targets named in the prompt. Two open steps collide only if both name the same target. The guide has no rule for that, and it already assumes one step in flight (K34). | 02:40-41; 04:115; 04:99 |
| PF-3b | confirmed_narrowed | low | True: a handoff written in step N's PR records `main` before N merges. But the table is headed "State snapshot this step was written against", so the value is one merge old, not false, and §2 re-checks at step start. | session-handoff.template.md:3, :5, :10; template:43 |
| PF-4.0 | refuted | medium | None of the three is a deadlock. Each fails closed or is an inconsistency, and the operator can proceed (a STOP ends in "operator decides"; Block B allows "not applicable"). The gaps are real and cost operator time. The reconciliation is right. | 02:37; template:151; setup:32; probe P11 (Block A on an existing branch: `fatal`) |
| PF-4.3b | confirmed_narrowed | medium | No hotfix path: `grep -i 'hotfix\|urgent'` over the guide gives 0 hits. A rollback rule exists at 04:117, in prose only. A merge between production and dispatch makes a pre-produced prompt stop at §2, which fails closed. | 04:117; README:16; 00:3; grep (P17) |
| GT-1.1e | confirmed | medium | CHANGELOG:7 and template:58 say this. The earlier working-tree file was agent-written too, so v2.3.1 did not introduce self-attestation; it took the list out of the diff. A list made from the agent's own changed paths passes (reproduced). Same defect as K02. | CHANGELOG.md:7; template:58; probe P1 |
| GT-1.2a | confirmed_narrowed | low | §3's example bullets name no deliverable, and a state-file commit that is not listed fails the gate (reproduced). But `<path>` is a generic slot under "complete list", so four deliverables can be listed. The handoff conflicts with template:64 and the audit name needs the PR number. | template:58-64, :94-98; 04:27; probe P1 |
| GT-1.2b | confirmed | low | All three facts hold: the index names the audit with `PR<n>`, Block A opens the PR after the prompt exists, and the gate matches exact paths (a glob entry fails; reproduced). The agent knows the number when it writes the list, so §3 and the list then differ. | templates/README.md:11; setup:14; scope-gate.py:67; probe P1 |
| GT-3.3b | confirmed | low | Reproduced: exit 1. It fails closed and costs a rewording. But 04:76 gives "see step 3's list" as the phrase to catch, and one pattern cannot tell the two apart; in the guide's terms a "step" is another PR. | lint:16; 04:76; 02:10; probe P2 |
| GT-4.1a | confirmed_narrowed | low | 06:75 and the state template give no formula in place, but 07:36 defines the ratio under the same name with the same 2:1 and 5:1 thresholds, so they do not conflict. 05:68-73 lists raw counts, not a ratio. "Production" is used loosely at 02:64 and 05:17. | 06:75; 07:14; 07:36; 05:68-73; CURRENT-STATE.template.md:74 |
| GT-4.1b | refuted | not_material | By 07:36 a step's reviews are sessions spent on a step that merges code, so they are not in the numerator. Carbon's arithmetic holds only under its own counting (five reviews against one or two production sessions). The reconciliation is right. | 07:36; 01:43 |
| GT-4.2a | confirmed_narrowed | low | The file stores a date while the rule counts steps, and 07:38 mixes both. The rule can be evaluated against merge dates in `git log`, but not from the file alone, and not when several steps merge on one day. | 03:48; CURRENT-STATE.template.md:3, :41, :78; 07:38; 01:43 |
| GT-4.2b | confirmed_narrowed | low | template:94 says "bump Last verified" with no condition. The line's own format asks what was verified, and runtime steps do verify their named targets. A documentation-only step would move the date with nothing verified. | template:94, :115; CURRENT-STATE.template.md:3; 06:60 |
| GT-4.3a | confirmed | low | 02:11 requires a session log and Block B #8 checks it. `templates/` has no session-log file and the index has no row. template:96 gives its contents in one line, which is the only specification. | 02:11; setup:43; template:96; `ls templates/` |
| GT-4.3b | confirmed | low | The audit template's title has "PR #<n>" and its first line says "Written inside the PR, completed after the last review round", yet the same line and 05:50 assign it to pre-dispatch bundle audits. The guide does not say where a bundle audit is filed. | audit:1, :3; 05:47, 05:50; templates/README.md:11 |
| GT-4.3d | confirmed | not_material | README:43 lists nine template items and names neither `scope-gate.py` nor the assumption audit. `templates/README.md` lists every file, so nothing is hidden from a reader who opens the folder. | README:43; templates/README.md:5-17 |
| GT-4.4a | confirmed | low | Reproduced: `./src/a.c` and `src/a.c ` each give FAIL, exit 1, for a path that is in scope. It fails closed, and template:58 asks for bare paths. | scope-gate.py:47; template:58; probe P1 |
| GT-4.4b | confirmed | low | Reproduced: an uncaught `UnicodeDecodeError`, exit 1, where the docstring promises exit 2 for bad input. The exit is still non-zero, so the gate does not pass. | scope-gate.py:20-21, :45-50; probe P1 |
| GT-4.4e | confirmed | low | Counted: 14 `gate()` cases, 2 direct gate calls and 13 `lint()` cases send stdout and stderr to `/dev/null`; the 2 template cases read the output. 31 cases in all. | tests/run-tests.sh:19, :42, :45, :49, :86-94 |

### 2.2 Numbers

| ID | Verdict | Severity | Form I stand behind | Evidence |
| --- | --- | --- | --- | --- |
| N-02 | confirmed | low | 7,943 bytes at `b64cd77` (2026-05-10). At adoption (`8062726`, 2026-11-14) it was 8,129, so the growth to 69,750 happened in the 37 days after adoption. | `git cat-file -s b64cd77:CURRENT-STATE.md` = 7943; same for `8062726` = 8129 |
| N-04 | confirmed_narrowed | medium | 69,750 / 4 = 17,438: a bytes/4 estimate, no tokenizer run. The file exceeds 15 K tokens at any ratio below 4.65 bytes per token. Layer 1's own budget is about 2 K tokens. | `wc -c CURRENT-STATE.md` = 69750; 03:15, 03:24 |
| N-06 | confirmed_narrowed | medium | (69,750 + 128,003) / 4 = 49,438, the same bytes/4 estimate. Execution sessions read layer 1 only; planning and production sessions read both. | `wc -c` on both files; 03:15-16 |
| N-09 | confirmed | medium | 273,141 bytes (v7.7.3.1) and 306,737 bytes (v7.7.2.2), which is 266.7 and 299.5 KiB. | `wc -c prompts/phase7/v7.7.{3.1,2.2}-agent-prompt-gpt-codex.md` |
| N-10 | confirmed_narrowed | medium | The sizes hold in KiB (452,111 and 907,185 bytes), but the files are "the producer audit of the bundle" (audit prompts, reports, dispositions). The agent-written consolidated audits are 8,225 to 26,570 bytes. | `ls -lS prompts/phase7/*audit*`; first line of `v7.7.1.4-audit.md` and `v7.7.2.2-audit.md` |
| N-11 | confirmed_narrowed | low | 16,928 KiB is `du` block usage; file content is 15,933,739 bytes in 610 files. 587,220 bytes is the nine `firmware/core` fragments plus `dashboard/dashboard.js`, a generated bundle; the hand-edited sources are 648,886 bytes. | `du -sck prompts Docs`; `git ls-tree -r -l HEAD` |
| N-12 | confirmed_narrowed | medium | Fenced C++ is 71 % of v7.7.2.2 (218,099 of 306,737 B) and 70 % of v7.7.1.4, both HIGH. It is 46 % of v7.7.3.1 (MEDIUM) and 0.2 % of v7.7.3.2 (167,100 B), so embedded code does not explain all prompt growth. | probe P14 (bytes inside fences by tag) |
| N-13 | confirmed | not_material | Both figures are the guide's own, at 01:43: "one merged step per 1.4 calendar days" and "three to six per day" for refactoring steps. The mapping missed the second because it is spelled out. | 01:43; 06:85; README:64 |

### 2.3 Recommendations

"Confirmed" means feasible on the guide as written and it resolves what it says without breaking another rule or gate.

| ID | Verdict | Severity | Form I stand behind | Evidence |
| --- | --- | --- | --- | --- |
| R-W1 | confirmed_narrowed | medium | The guide tells adopters to copy and adapt. One adopter is known: its `scripts/scope-gate.py` is byte-identical to the template, and its linter is its own. Gates first matches the reconciliation's order. | README:12; templates/README.md:3; `diff` of the two gate files: 0 lines |
| R1b | confirmed | low | One cell of the handoff template. The table is already headed "State snapshot this step was written against"; the label makes the row say so. Compatible with change 14. | session-handoff.template.md:5, :10 |
| R2a | confirmed_narrowed | medium | Works in a prototype: the list is read from the prompt at the merge-base, and an agent edit of the prompt then fails the gate. It needs the bundle committed on `main` before the branch is cut and a fixed §3 block; the guide states neither. | probe P7; K25 |
| R2b | confirmed_narrowed | medium | Feasible only with three things the guide lacks: the list committed before dispatch, a full-history checkout and a required status. A PR label is platform-specific. The reconciliation's facts hold; they are conditions, not an impossibility. | probe P7 (depth 1: exit 2); reconciliation section 4, K02 |
| R2c | confirmed | low | Three lines; the 31 tests pass. Reviewers then see the list in the PR body. The agent pastes that output, and reviewers still lack §3 unless change 6 is applied. | probe P6; setup:21, :32 |
| R2d | confirmed | low | Feasible for the state file, changelog, session log and audit. The next step's handoff conflicts with template:64 (K22), and the audit path needs R2e. | template:58-64, :94-98; 04:27 |
| R2e | confirmed | low | One cell. Nothing else depends on the name: no test, gate or chapter cites it. It also removes the PR number from bundle-audit names (GT-4.3b). | templates/README.md:11; `grep -rn 'PR<n>'` |
| R2f | confirmed_narrowed | low | Feasible; the 31 tests pass. Side effect: a file name that ends in a space can no longer be listed (the shipped gate accepts it, the patched gate fails). Both original behaviours failed closed. | probe P6 |
| R2g | confirmed | low | `except (OSError, UnicodeError)` gives a message and exit 2; the 31 tests pass. | probe P6 |
| R2h | confirmed_narrowed | not_material | The fact is true: a depth-1 clone exits 2, and so does a depth-1 fetch of `main`. The guide never runs the gate in CI, so the note matters only if R2b is adopted. | probe P7 |
| R3a | confirmed_narrowed | medium | Alone it does not work: a wrong VERSION still exits 0 and a correct zero-count line aborts. Paired with R3c it stops, including on a failing build line, but prints no values. The reconciliation is right about "alone". | probe P4 |
| R3b | confirmed | medium | The 31 tests pass with it. A multi-command tail no longer masks a failure. `pipefail` also catches a failing command inside a pipeline, which `set -e` alone does not. | probe P5 |
| R3c | confirmed_narrowed | medium | Stops on a mismatch and on an unreadable file. Prints nothing, so §8's "verbatim §2 output" and Block B #3 have no values to show, and a build line needs its own `\|\| exit 1`. Change 2's `chk()` covers both. | probe P4; template:122-123; setup:38 |
| R4a | confirmed_narrowed | medium | Implemented and run: a broken ERROR pattern then exits 2, but a broken WARN pattern still exits 0, because the WARN loop reads `scan()` through a process substitution. The reconciliation's up-front check is the complete fix. | probe P3; lint:62 |
| R4b | confirmed_narrowed | low | Feasible: three lines, the 31 tests pass, copies become ERROR. It changes documented behaviour, needs bash 4 arrays, and today the copies are printed as EXISTING, not hidden. Leaving it is defensible; neither side is wrong on facts. | probe P3; lint:5-7, :50; lint-rules-starter.md:31 |
| R4c | confirmed_narrowed | low | Catching previous, prior and versioned forms is feasible. Sparing "See step 2 below" while still catching 04:76's "see step 3's list" is not possible with one pattern: dropping bare "see step" passes the guide's own example. It needs an exclusion stage. | probe P2 |
| R4d | confirmed_narrowed | not_material | The doc-alignment option costs one clause and is compatible with "leave L6 on one line". lint-rules-starter.md:16 describes the source project's check and :3 calls the starter minimal. L6 only warns, so a window adds code and no enforcement. | lint-rules-starter.md:3, :16; lint:21 |
| R4e | confirmed | not_material | One line: 19 directories are left without it, 0 with it, and the 31 tests pass. The leak changes no result, so "immaterial" also holds. | probe P8 |
| R4f | confirmed | low | Feasible. A mutant with the WARN loop deleted passes all 31 cases today; an assertion on a printed `WARN L6` line catches it. | probe P9 |
| R5c | confirmed_narrowed | medium | Feasible, and it bounds the log's total, which a row limit alone does not. A line cap does not bound bytes (adopter rows average 865 B: 100 rows are 86 KB). An unloaded archive weakens 03:74's supersede rule and adds a closure task. | probe P16; 03:72-74; 06:54-62 |
| R6b | confirmed_narrowed | medium | Changelog fragments and a version set at tag time fit the in-PR rule and remove two conflict points. Updating the state file only at milestones contradicts 02:11, 02:48 and 03:66 and removes §2's VERSION signal. It is a redesign, not an edit. | 02:11-13; 02:48; 03:31; 03:66; 00:13 |
| R6c | confirmed_narrowed | low | Needed only when two steps are open at once, which the method does not support (K34). 04:115 already names targets per prompt. A lock is a new artifact, and hardware targets have no ephemeral environment. | 04:115; 02:40; K34 |
| R7a | confirmed_narrowed | medium | Feasible as an edit, and the guide already names it as the alternative. It does not depend on K20. No data in the guide or the adopter compares defect rates of the two styles at High tier; 04:95 asks for a trial first. | README:51; 04:91-95; 07:16; probe P14 |
| R8a | confirmed_narrowed | medium | Not feasible on the shipped gate, which matches exact paths (a directory entry fails). With a prefix or deny-list mode and tests it stays a check defined in advance. "Justify in the PR body" alone is a self-report. No data either way. | probe P1; scope-gate.py:67; 04:74; README:26 |
| R8b | confirmed | low | One sentence at 00:8. No gate or other rule depends on it; 03:27 (no history in execution sessions) stays. | 00:8; 03:27 |
| R8c | confirmed | low | One bullet at 01:35. 01:74, 07:11 and the two template lines stay valid for projects that do have generated files. No gate depends on it. | 01:35; 01:74; 07:11; template:61 |
| R9a | confirmed_narrowed | low | Feasible: §8 already holds the validation outputs. But the PR body is outside git, the adopter needed a rule against agents replacing it, and 04:64 and template:90 send test fixes to the log. It conflicts with changes 6 and 14 by choice, not by error. | template:96, :122-131; 03:7; adopter AGENTS.md:170-177 |
| R9b | confirmed_narrowed | low | Feasible for the agent's PR audit; it removes the same duplication as change 7, from the other side. Bundle audits still need the template, and the score and the routed recommendations need another home. The PR body is outside git. | 06:33-40; 05:47; template:129-130; audit:25-33, :43-46 |
| R9c | confirmed_narrowed | low | Feasible for PR audits: the operator merges anyway, and the verdict follows from the findings table. Keep it for bundle audits, which an independent auditor writes. Change 8 is the other workable choice. | audit:5-7; 02:23; 05:47 |
| R9d | confirmed_narrowed | low | Feasible: drop the grade and keep the list of autonomous decisions, which is factual and useful to the operator. No gate reads the grades. | 06:36-37; audit:20-23, :32 |
| R10b | confirmed_narrowed | low | Feasible: the failure comment already records "Last completed checkpoint". Valid only when the tree is at that checkpoint; partial edits of the next task group can change an exact count. | template:148-150; template:86 |
| R10d | confirmed_narrowed | medium | Re-running PRE-PR and the deployment evidence after review fixes is feasible and closes K05. Re-running task-group checkpoints is not safe: an exact count fails after a warranted fix (reproduced). Change 5's form, without checkpoints, is the workable one. | probe P12; setup:26; template:86 |
| R10g | confirmed_narrowed | medium | Works only if "one step ahead" means the next step's bundle, produced after the previous step merged. Produced earlier, its extracted VERSION is stale and an executable §2 stops (reproduced). | probe P12; 05:42; template:46-47 |
| R10h | confirmed_narrowed | medium | Feasible in five lines. Chapter 0 keeps 00:26 (checks defined in advance, one review, human merge), so the reconciliation's stated objection does not apply to this form. The real conflict is 00:3, which sends "anything a customer runs" to the full method. | 00:3; 00:7-14; 00:26; README:16 |
| R11b | confirmed_narrowed | low | Feasible as a labelled example. "One on Low" matches the guide's own chapter 0; "2-3" and "3-5" have no source. The adopter did tier reviews (PLAN-023: review C required on MEDIUM and HIGH, optional on LOW). No per-tier count was measured. | 00:11; 02:62; adopter decision-log.md:65 |
| R11c | confirmed | low | 06:75 and the state template can point to 07:36's definition, and 05:68-73 stays a list of raw counts. A few words; no gate is involved. | 06:75; 07:36; CURRENT-STATE.template.md:74 |
| R11d | confirmed | low | Feasible in the state template (:3) and template:94 (bump only when checks ran). It makes 03:48's "more than one step old" evaluable and removes the unconditional bump. | CURRENT-STATE.template.md:3; template:94; 03:48 |
| R11f | confirmed | not_material | A few words in one sentence, or a pointer to `templates/README.md`, which already lists every file. | README:43; templates/README.md:5-17 |

## 3. Probes (commands and results)

All in throwaway repositories under the scratch folder, with `TMPDIR` set to the scratch folder. One exception: my first run of the unmodified `tests/run-tests.sh` (31 passed) used the default `TMPDIR`, so it left its 19 directories in `/tmp`.

P1. Scope gate, shipped `templates/scope-gate.py`, branch `step` with `src/a.c` changed.
- `--allowed` holding `./src/a.c`: FAIL, exit 1. Holding `src/a.c ` (trailing space): FAIL, exit 1. Holding `src/a.c`: PASS, exit 0.
- `--allowed` holding the bytes `\xff\xfe`: Python traceback `UnicodeDecodeError`, exit 1.
- `--allowed` holding `prompts/x-PR*-audit.md` and `prompts/x-PR<n>-audit.md`, new file `prompts/x-PR12-audit.md`: FAIL, exit 1.
- `--allowed` holding `src/` and `src`: FAIL, exit 1 (no directory matching).
- `CURRENT-STATE.md` committed, not in the list: FAIL, exit 1.
- `git diff --name-only main > .git/al`, then the gate: PASS, exit 0.

P2. Linter L3, shipped `templates/lint-prompts-starter.sh`.
- `See step 2 below for details.`: ERROR L3, exit 1.
- `Never do it (see step 3's list).`: ERROR L3, exit 1.
- `Scope: see the previous prompt`: exit 0. `See v7.7.1.2 prompt.`: exit 0.
- Change 3's pattern (`grep -ciE`): matches all four lines above, including "See step 2 below".
- A single pattern without bare "see step" (`see (the )?(previous|prior|v…) (prompt|handoff|step)…`): spares "See step 2 below" and also passes "see step 3's list".
- A pattern that keeps bare "see step" followed by a second `grep -v 'see step [0-9]+ (below|above)'`: gives the result Carbon asks for on all six fixtures.

P3. Linter fail-open and baseline.
- Shipped linter with L4's pattern set to `[unclosed`, clean file: exit 0. Same with L6's pattern: exit 0.
- R4a implemented inside `scan()` (grep status kept; exit 2 above 1): valid patterns behave as before, and the guide's 31 tests pass; broken ERROR pattern: exit 2; broken WARN pattern: exit 0.
- Baseline with one `## Smoke test (for Human)`; file edited to four copies: four `EXISTING` lines, exit 0.
- R4b implemented (per-key counter against the baseline count, `declare -A`): one `EXISTING`, three `ERROR`, exit 1; the 31 tests pass.

P4. §2 forms, `VERSION` = 1.0, no `authFetch` in the file.
- Shipped form (`cat VERSION` / `# Expected: 9.9`, `grep -c` / `# Expected: 3`, then `true`): exit 0.
- `set -euo pipefail` added, wrong VERSION, no zero-count line: exit 0.
- `set -euo pipefail` added, all values correct, a display line `grep -c 'oldPattern'` with expected 0: prints `1.0` and `0`, exit 1, the build line is never reached.
- `set -euo pipefail` plus `test "$(cat VERSION)" = "9.9" || exit 1`: exit 1, no output.
- Same with correct values, a correct zero-count `test`, then a failing build function: exit 3, 0 bytes of output before it.
- `test` assertions without `set -e`, then `false`, then `echo REACHED`: prints `REACHED`, exit 0.
- `test "$(cat NOFILE)" = "1.0" || exit 1`: exit 1.

P5. PRE-PR block.
- Template with `set -euo pipefail` as the first line of the PRE-PR block: the guide's 31 tests pass (the two template cases included).
- Tail `false` then `true` without it: exit 0. With it: exit 1.
- `false | cat` under `set -e` only: exit 0. Under `set -euo pipefail`: exit 1.

P6. Scope gate patched (strip whitespace and a leading `./`; catch `UnicodeError`; print each allowed path).
- The guide's 31 tests pass.
- `./src/a.c `: PASS with the line `allowed: src/a.c`, exit 0. Non-UTF-8 list: message, exit 2.
- Untracked file `src/odd ` (name ends in a space), listed: shipped gate exit 0, patched gate exit 1.

P7. Shallow clones and a list read from the base commit.
- `git clone --depth 1 --branch step`, then the gate with `--target origin/main`: exit 2 (`Not a valid object name origin/main`). After `git fetch --depth 1 origin main:refs/remotes/origin/main`: exit 2 (no merge-base). After a full fetch: exit 0.
- Prototype for R2a: `git show "$(git merge-base HEAD origin/main)":prompts/s1-agent-prompt.md | awk` extracting a fenced block of §3 into the list: PASS, exit 0. After the agent widens that block in its own branch and edits `src/b.c`: FAIL, exit 1, reporting both the prompt file and `src/b.c`.

P8. `tests/run-tests.sh` with `TMPDIR` pointed at an empty folder: 19 directories left. With `TMPDIR=$(mktemp -d); export TMPDIR; trap 'cd /; rm -rf "$TMPDIR"' EXIT` added after line 8: 31 passed, 0 left.

P9. Mutant of the linter with the WARN loop deleted: 31 passed. A case that reads the output: unmodified linter prints 1 `WARN L6` line, the mutant prints 0.

P10. GT-4.4e count: `grep -n '>/dev/null 2>&1' tests/run-tests.sh` gives lines 19 (`gate()`), 42, 45 and 49 (`lint()`); 14 cases call `gate()`, 13 call `lint()`, 2 call `run_block`; 31 `check` calls.

P11. Two branches from one base, each editing the state file's top two lines, `VERSION`, the changelog under the title, and appending one decision-log row: merging the second after the first gives `CONFLICT (content)` in all four files. On an interrupted branch: `git status --short` is non-empty and `git checkout -b <same branch> main` gives `fatal: a branch named 'stepB' already exists`.

P12. Checkpoint `test "$(grep -c authFetch history.js)" -eq 3` passes after the task group; after one more `authFetch(` line added as a review fix it prints `CHECKPOINT A FAILED`, exit 1. A §2 assertion on the VERSION extracted before the previous step's bump: exit 1.

P13. Adopter sizes: `CURRENT-STATE.md` 69,750 B; `Docs/decisions/decision-log.md` 128,003 B; `git cat-file -s b64cd77:CURRENT-STATE.md` 7,943; `8062726`: 8,129 and 6,876. `du -sck prompts Docs`: 12,780 + 4,148 = 16,928 KiB; blob sizes 15,933,739 B in 610 files. `cat firmware/core/*.h | wc -c` 389,914; `dashboard/dashboard.js` 197,306; `firmware/core` + `dashboard/core` + `dashboard/components` 648,886 B in 45 files.

P14. Bytes inside fenced blocks of the adopter's agent prompts, by fence tag (script in the scratch folder; total, fenced, C++ bytes, tier from the prompt's `_Risk` line):

| Prompt | Tier | Total B | Fenced B | `cpp` B | `cpp` share |
| --- | --- | ---: | ---: | ---: | ---: |
| v7.7.1.0 (before adoption) | MEDIUM | 24,466 | 10,576 | 4,402 | 18 % |
| v7.7.1.1 (before adoption) | HIGH | 32,902 | 17,176 | 8,913 | 27 % |
| v7.7.1.2 | LOW | 46,260 | 9,146 | 7,989 | 17 % |
| v7.7.1.3 | MEDIUM | 92,132 | 34,276 | 31,916 | 35 % |
| v7.7.1.4 | HIGH | 244,187 | 174,835 | 170,387 | 70 % |
| v7.7.1.5 | LOW | 46,773 | 5,870 | 0 | 0 % |
| v7.7.2.1 | MEDIUM | 115,699 | 57,442 | 48,432 | 42 % |
| v7.7.2.2 | HIGH | 306,737 | 233,576 | 218,099 | 71 % |
| v7.7.2.3 | MEDIUM | 158,519 | 83,870 | 74,463 | 47 % |
| v7.7.3.1 | MEDIUM | 273,141 | 142,528 | 126,037 | 46 % |
| v7.7.3.2 | MEDIUM | 167,100 | 44,978 | 344 | 0.2 % |

In v7.7.2.2 the blocks are introduced as supplied code, for example line 233: "**Code N1** — the clock, the engine, the hourly writer, the boot restore, the migration and the v3 part of the reader:" followed by a `cpp` block from line 235 to about line 1876. I did not read the code itself. Two observations, no cause claimed: the MEDIUM prompts carry 32 to 126 KB of C++, although the guide's Medium style is "Intent and acceptance; prescribe only interface contracts" (02:59); and v7.7.3.2 is 167 KB with almost no C++, so prose is a second source of prompt size.

P15. Adopter fragments: `grep -c '^#include'` gives 0 for `data-model.h`, `deferred-management.h`, `nvs-persistence.h`, `registration.h` and `web-handler.h`; `web-handler.h` starts at `#if AGGREGATOR_ENABLED` and uses `httpd_resp_send_chunk` (5 lines) with no include. `scripts/assemble-sensor-history.sh:3`: "Concatenates firmware/core/*.h fragments → dashboard/sensor_history_multi.h". I did not try to compile a fragment alone.

P16. Adopter decision log: 147 rows starting with `| 20`, 127,173 B, mean 865 B, median 555 B, longest 9,732 B.

P17. Guide greps: `hotfix|hot-fix|urgent` 0 hits; `rollback|roll back|revert` hits at 04:117, README:79, 05:75 and CHANGELOG:27; `parallel|concurren|in flight|at a time` one hit, README:83; `session log` nine hits and no template file.

## 4. Where Carbon and the reconciliation disagree: which side the primary source supports

| ID | Carbon | Reconciliation | Primary source |
| --- | --- | --- | --- |
| RS-1.1a | "never code" contradicts code-carrying prompts | K20 refuted; loose wording | Reconciliation, on the contradiction. Carbon's description of the prescriptive round trip is accurate where that style is used (04:91, 05:46-47), and it is "allowed", not required (02:60). |
| RS-1.3 | pays twice; verification moved to prose | tier costs in either style | Split. Verification is not moved: 06:13 reviews and CI stay. The producer-side cost is real and the guide says so (04:91, README:51). The reconciliation did not measure it; P14 does, for one adopter. |
| RS-3.2b | F-8 breach, HIGH | not a breach | Reconciliation (05:19, 05:30, 05:47, 06:40). One line neither side cited: 05:3 says the producer "drifts ... for the same reasons a coding agent drifts", so the guide's own premise treats the two alike. That makes it an inconsistency of principle, not a rule breach. |
| PF-4.0 | deadlocks, HIGH | not a deadlock, medium | Reconciliation (02:37, setup:32, template:151). |
| GT-4.1b | reviews breach 2:1 | refuted by 07:36 | Reconciliation. 06:75 would be clearer with the definition next to it (R11c). |
| R2b | CI on a committed list | declined | Both. The reconciliation's three facts hold (P7). They are preconditions; change 4 itself says "A project with CI can still run the same gate there". |
| R3a | `set -euo pipefail` in §2 | declined | Reconciliation for the line alone (P4). Paired with R3c it stops but prints nothing. |
| R4a | fix inside `scan()` | declined | Reconciliation (P3: WARN pattern still exits 0). |
| R4b | count occurrences | leave | A judgment. Facts: documented key (lint:5-7), copies are printed as EXISTING, a three-line change closes it (P3). |
| R4d | window or align the doc | leave L6 on one line | No real conflict: Carbon's second option keeps L6 on one line and changes one doc cell. |
| R4e | trap | immaterial | Both true (P8). |
| R7a | stop embedding finished code | bars it (rule 5, K20) | Not settled by K20. The recommendation rests on cost, not on the contradiction. The guide gives no data for either style at High tier and prescribes a trial (04:95). |
| R9a, R9b, R9c | PR body instead of files; no agent verdict | keep the files; verdict fails on unfixed HIGH | A design choice. For the files: 03:7 and the adopter's PR-body preservation rule (AGENTS.md:170-177). For the PR body: 04:101 already puts evidence there, and §8 duplicates the log's outputs. |
| R10g | "one step ahead" | declined if before the merge | Reconciliation, if it means before the merge (P12). |
| R10h | hotfix through chapter 0 | would contradict 00:26, README:14 | Carbon, on that stated objection: chapter 0 keeps both (00:7-14, 00:26). The unresolved conflict is with 00:3. |
| R11b | 1 / 2-3 / 3-5 | no numbers | Reconciliation, that none was measured. The guide's own chapter 0 uses one review (00:11), which supports "one" as a floor for small changes only. |

## 5. Limits

- Token figures are bytes divided by 4. I ran no tokenizer.
- Adopter evidence is one project, the author's own. It shows what happened, not a controlled comparison.
- P14 counts bytes inside fences by tag. I read heading lines before fences in one prompt, not the code, so "finished code" rests on those headings ("Code N1", "Supplied test H4").
- I did not compile any adopter fragment (P15 is an include count).
- I did not verify the reconciliation's own statements where a claim only cites them (for example the bot incident behind K41, or "the adopter kept five on LOW"). The one PLAN-023 line I read says review C is required on MEDIUM and HIGH firmware steps and optional on LOW; I read only the first 700 characters of that row.
- Frequency claims (how often a closed list forces a STOP, how often a self-verdict misleads) cannot be checked from these sources.
- Recommendation verdicts say that an edit is feasible and what it would break. Whether to make it is the author's decision; where I prefer one option, the text says "opinion".
