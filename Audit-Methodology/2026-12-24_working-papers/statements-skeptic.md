# Statement skeptic: a challenge of the 45 verdicts in `statements.md`

Date: 2026-12-24. Read-only review. Guide: `/home/user/HowTo-LLM-Assisted-Workflow-v2` at `450c446` (v2.3.1). Adopter: `/home/user/ESP32-GW-multi-sensor` at `4f7384f`. Audits: `/home/user/audit-branch/Audit-Methodology/`. First agent's report: `/home/user/audit-work/out2/statements.md`.

References: `01:47` is chapter file `01-...md`, line 47, in the guide. Adopter paths are relative to the adopter repository. K ids are clusters of `2026-12-23_reconciliation-report.md`. C ids are rows of `2026-12-24_working-papers/inventory-agent-constraints.md`.

## 1. What I read and what I ran

Read in full, with line numbers: guide `README.md` and chapters `00` to `07`; the first agent's `statements.md`; the reconciliation report (all 60 clusters); `2026-12-24_v3-direction.md`; `inventory-agent-constraints.md`. Read in part: the adopter files cited below. I did not read `/home/user/Planning-Workflow` or any other branch. I wrote nothing in the three repositories.

Commands I ran myself (all read-only: `grep`, `sed -n`, `wc`, `git log`, `git show`, `awk`):

| # | Check | Result |
| --- | --- | --- |
| 1 | `grep -n -i` for "never trust", "not trust", "untrusted", "trusted", "trust " over guide README, chapters, templates | Four hits: `README.md:22`, `README.md:26`, `00:26`, `03:42`. "Never trust" does not occur. |
| 2 | `grep -n -i` for "good enough", "enough", "proportion", "defect-free", "acceptable", "cap", "budget" over the same files | No sentence states an acceptable defect level, a size limit for a check, or a limit on audit rounds. `05:9` names "a measure/cap on how much verification a step may cost"; no later line supplies it (agrees with K24). |
| 3 | Rows "Fix cycles", "Checkpoint saves", "Defects that escaped" in the nine post-adoption `prompts/phase7/v7.7.*-PR*-consolidated-audit-and-lessons.md` | Fix cycles 3, 3, 3, 3, 1, 2, 2, 2, 3 (22 in all). Escapes into agent execution are non-zero in 7 of 9. Agrees with the first agent's check 10. The figures are typed by the coding agent. |
| 4 | The one-line descriptions of those 22 fix cycles in the same files | By the audits' own notes, 14 of 22 name only documentation, evidence, record, routing or bookkeeping corrections (v7.7.1.3: 2, v7.7.1.4: 3, v7.7.1.5: 3, v7.7.2.1: 1, v7.7.2.2: 2, v7.7.2.3: 1, v7.7.3.2: 2). My reading of agent-typed text; I did not open the fix commits. |
| 5 | `wc -lc prompts/phase7/v7.7.*-checks.sh` and `...-agent-prompt-gpt-codex.md` | Check files, in step order: 804, 1,461, 1,699, 1,384, 1,803, 2,785, 3,045, 3,459, 3,855 lines (48,523 to 270,945 bytes). Post-adoption prompts: 46,260 to 306,737 bytes. |
| 6 | `git show --numstat -M c4c1502` by area | Step v7.7.3.2: code paths +550 / -75 (agrees with the first agent), `tests/` +2,718 / -52, `prompts`, `Docs` and `CURRENT-STATE.md` +6,100 / -21. |
| 7 | `git log --first-parent 8062726^..4f7384f` | 26 merges since adoption. By title, 9 are versioned code steps, 1 is a script fix (#321), 16 are documentation or tooling. |
| 8 | `Docs/decisions/decision-log.md`, rows matching `PLAN-` | 123 PLAN rows. 61 contain "amends". 20 contain "exception to": 17 "exception to PLAN-012" (the meta-work freeze, `:50`), 2 "exception to PLAN-057" (the producer-session budget, `:100`), 1 "exception to HowTo §4" (`:87`). By the openings of the 17 rows, about 10 concern how reviews are run (PLAN-022, 023, 072, 076, 078, 080, 081, 084, 085, 086); that grouping is my reading. |
| 9 | `decision-log.md:82` (PLAN-040) | "one internal sub-agent audits the bundle with the external audit prompt and executes it: it runs the gates, writes its own implementation to the contract of the prompt and applies the edits." |
| 10 | `decision-log.md:90`, `:100`, `:125`, `:141`, `:150` | Audit rounds capped per planning session on 2026-11-25 (PLAN-048). Producer sessions capped per bundle on 2026-12-08 (PLAN-057). Exceptions logged on 2026-12-11 (PLAN-082) and 2026-12-16 (PLAN-107). PLAN-098 records "R12's four producer sessions against MEDIUM's two". |
| 11 | `git show 2941f32:Docs/llm-assisted-development-guide.md` (file added in that commit, 2026-05-06) | `:42` "If files exceed ~800 lines, agents can't reliably edit them"; `:132` "Mid-tier with tool access" and `:156` "Use mid-tier models for execution"; `:141` the 60 / 85 / 92 % sentence. All are in this one file of one commit, with no derivation. Agrees with K49 for the 800 and 60 / 85 / 92 figures (first agent's check 4). For "mid-tier", `git log -S'mid-tier' -i -- Docs prompts` gives `2941f32` as the earliest commit. |
| 12 | `Docs/writing-guide/multi-llm-prompt-optimization-analysis-2026-04-09.md:130`, `:230` (added in `cc3c4e0`) | "They strip safety constraints." The text is about prompt variants rewritten by GPT and Codex. The same file, `:31-32`, states as "Category 1: Scope violations (30% of rework)": "The agent edits files outside the allowed scope." It names no source rows for the percentage. |
| 13 | `prompts/phaseX/v7.6.5.7-PR148-consolidated-audit-and-lessons.md:211-213`, `:215-221`; `prompts/phaseX/v7.6.5.1-PR133-consolidated-audit-and-lessons.md:27` | PR #148: "The primary issue was **scope violation**"; "the initial agent performed a version bump and artifact regeneration that the prompt explicitly prohibited. This cascaded into three remediation commits." Same file: a GPT review "referenced paths that do not exist in this repository". PR #133: "Initial commit included out-of-scope file changes (fixture files, `dashboard.html`, `dashboard.h`). Reverted in commit `89c019b`." |
| 14 | `Docs/session-log-2026-12-20-v7.7.3.2.md:9`, `:11`; v7.7.3.2 audit `:81-84`, `:93-96` | "Checkpoint B reported `42 passed` ... The §7 count discrepancy stopped work after the browser gate." Amendment A1 "resolves the stale count in §7". The audit records two producer sessions (three planning sessions), two auditor runs, and "2 (MEDIUM: the browser count of §7 said 34, not 42 ...; MEDIUM: the supplied backup spec read tests/fixtures/ while the mock served FIXTURE_SET's folder ...)". |
| 15 | v7.7.2.2 audit `:27-45`, `:78-79` | Reviews found four firmware defects. Two were found by one reviewer each (Review C 3; Review B NF-4). "None was observed in device checks." Disposition of the inline round: "Firmware unchanged"; NF-4 "routed to planning under the fixed-code rule". |
| 16 | `Docs/development-process-guide.md:209-211`; `awk` over `v7.7.3.1-agent-prompt-gpt-codex.md` | The adopter labels MEDIUM steps "Intent and acceptance criteria". The MEDIUM prompt of v7.7.3.1 is 273,141 bytes, of which 142,528 are inside code fences. |
| 17 | `prompts/producer-contract.md` at `d7740b5` and at `4f7384f` | 90 lines, 18,497 bytes; now 94 lines, 28,970 bytes. Agrees with K23 and K52. |
| 18 | `git log` for `9c254ba`, `7c649af` | Batch 2 committed 2026-05-09 09:40; the linter merged 2026-05-09 14:33. Agrees with K47. |
| 19 | `git show b64cd77:CURRENT-STATE.md` line 122; `CURRENT-STATE.md:263-272` at `4f7384f`; `git grep` in `prompts/phaseV` | 0.3 / 0.5 / 1.0 for the three pre-adoption phases; the KPI table still holds only those; `v7.6.7.0-agent-prompt-gpt-codex.md:211` "If ANY check fails: STOP. Fix the issue before continuing." Agrees with K46, K48. |
| 20 | `grep` of the guide for "feedback", "report back", "contribut", "adopter" | "feedback" occurs once (`06:40`, the prompt-quality score). The guide has no text on how an adopting project reports back to the guide. |
| 21 | `decision-log.md:60` (PLAN-021); `ls Docs/operator` | On adoption day the adopter added "an operator guide in `Docs/operator/`, one page per step". 25 files today. |
| 22 | `Docs/plan-of-record.md:81` | "An estimate is a range. Its low end is the planned length of the step. Its high end adds 40 %, rounded up." |
| 23 | `prompts/handoff/phase7/phase7-batch4-assumption-audit.md` | 240 lines, 38,308 bytes; it also holds live-extract tables and a HIGH design. |
| 24 | `grep` for compaction or context exhaustion in the adopter's decision log, lessons, session logs since November, planner start page and contract | No record of a coding agent that failed because of what it read. `Docs/planner-start-here.md:73` tells the planner to split work "so that neither the main loop nor a sub-agent reaches a context compaction". |

## 2. Question (a): what "Don't trust AI outputs implicitly" means, and what the guide says about how much checking is enough

What the guide says, quoted:

- `README.md:22`: "Don't trust AI outputs implicitly!"
- `README.md:26`: "treat AI outputs as untrusted external services" and "have a check that confirms it before you build on it - a build, a test, a grep count, a measurement from the running system, a review."
- `00:26`: "nothing an AI produced is trusted until a check you defined in advance has confirmed it."
- `README.md:14` lists as mandatory: "every AI output is checked before it is used".

Finding 1. The words "never trust" are not in the guide (check 1). As worded, the rule already means "trust after a check that was defined beforehand". I agree with the first agent on this.

Finding 2. As worded, the rule is satisfied by one check of any of five kinds, including a build or a test (`README.md:26`). The sentence itself does not ask for audits, several reviewers or a check script. The heavy process comes from other statements (S05, S13, S24, S25, S36) and from applying the rule to the prompts and the checks themselves (`05:3-5` sends the reader back to the README rule before the producer chapter).

Finding 3. What the guide says about "how much is enough", complete list as far as I found:

| Ref | What it says | Does it bound anything? |
| --- | --- | --- |
| `README.md:16`, `00:3`, `00:18-24` | Start with the one-page workflow; add each further part when a named trigger occurs | It is the guide's only stepwise rule. The adopter did not start there: it bound the whole of v2.3.1 on day one (`decision-log.md:51`). |
| `README.md:52`, `02:64` | Verification is tiered by risk; "The tier is the only lever" | It sets the number of auditors before dispatch. It sets no size and no number of rounds (K24). |
| `02:95` | "Anything that affects production needs the first two" (direct measurement, source inspection) | A floor for production changes. No ceiling. |
| `04:87` | "Fewer facts are better than more checks." | A direction, not a bound. |
| `05:9` | "a measure/cap on how much verification a step may cost" | Promised; not supplied (K24; check 2). |
| `05:62-64` | Freeze meta-work "until the next code step merges" | A brake with no mechanism (K54). On the adopter it was excepted in 17 logged rows (check 8). |
| `05:75` | Keep a leaner process if escapes do not rise | A rule for comparing two processes, with K55's weaknesses. |
| `06:40` | Zero fix cycles is "also" consistent "with defects nobody has found yet" | A caution against reading the numbers as proof. |
| `06:75`, `07:36` | Verification to production: target at most 2:1 in sessions, red flag at 5:1 | The only number. It accepts twice as many verification sessions as production sessions. The adopter's row reads "not recorded" (`CURRENT-STATE.md:272`). |

Nothing in the guide states an acceptable level of defects, says that a check should be smaller or simpler than what it checks, limits the rounds of an audit, or says when verification is finished. So the guide has a trust rule with a floor (one predefined check) and no ceiling.

Finding 4 (the first agent's remedy needs one more part). The first agent proposes to add proportion to S01. Proportion is already stated in the guide (`README.md:16`, `README.md:52`, `02:64`), and the adopter had tiers in force (`development-process-guide.md:209-211`) while its check files grew from 804 to 3,855 lines over nine steps (check 5). So a sentence about proportion did not bound anything there.

Opinion: what is missing is a rule that says where checking ends. A prompt, a check script and an audit report written by an AI are themselves AI output, so "check every AI output" applied to them has no last step. The rule needs a terminal: a check counts when a tool that was not written for this step runs it (compiler, existing test suite, CI), when the running system reports it, or when a named human decides. A document written by an AI to check another AI document is not a terminal check. This is my proposal; it has not run anywhere.

## 3. Question (b): claims about what AI agents can or cannot do

Every such claim I found in the guide, with the record behind it and what the adopter's later record shows. "Record" means a commit, file or PR I looked at.

| Ref | Claim | Record behind it | Later record on the adopter | Skeptic's verdict |
| --- | --- | --- | --- | --- |
| `01:12` | "every 'cannot/do not' in the rows below cost the source project at least one day wasted" | None cited. Unverified. | Not applicable | Drop the sentence, or cite an incident per row. |
| `01:16`, `01:20`, `03:94` | Agents do not keep reliable state or remember recommendations between sessions | Narrated (`03:88`, `03:100`); I found no repository record of the memory notes. `01:16` already hedges: "Some tools offer memory files or notes". | Adopter keeps it as a rule: "treat chat memory and past conversations as hints, never as state" (`CLAUDE.md`, section 0) | Reword as a rule of the method (S03). Agree. |
| `01:17` | Agents do not verify their own assumptions unless a command forces it | Single incidents (`04:80`, `05:13`) | v7.7.1.3 audit `:45`: the agent did not adopt a model name from the operator's record that its harness contradicted | Time-bound observation. Keep the remedy (preconditions as commands). |
| `01:18` | Agents do not resist a plausible explanation | One incident, of the architect session (`02:98-99`) | None found | Keep as a risk for any author (`02:93` already says so). |
| `01:19`, `04:80` | Agents do not notice a stale fact in a prompt; it "is executed as written without checking" | `04:80` incidents, no commit cited | Counter-record: on v7.7.3.2 the mechanical checkpoint passed (42) and the agent stopped on the stale count in §7 (check 14). One case; I infer "noticed" from the session log and did not read the linked PR comment. | "Reliably do not" is too strong as of December 2026. Reword. |
| `01:21` | Asked to shorten another model's prompt, agents strip the safety constraints first | One analysis written in a Claude chat on 2026-04-09 about GPT and Codex variants (check 12) | None later | Holds for rewriting, as of April 2026. Does not support "execute literally" (S07). Agree. |
| `01:16-21`, left column | Agents reliably: turn a bounded instruction into working code, tests and docs; apply a known pattern across files; find defects from a checklist and a diff; run builds, tests and deploys; write documentation from command output; review each other | No record cited for any row | Mixed. Code: nine steps merged. Documentation: 14 of 22 fix cycles were corrections of the documents (check 4). Review: reviews found four firmware defects on one HIGH step (check 15). | The first agent did not assess these. The "matching docs" and "tedious documentation" rows are the weakest on the adopter's record. |
| `01:29`, `README.md:65` | Agents fail on files above about 800 lines | Stated, underived, in the May 2026 guide (check 11). K49: no failure near 800 recorded. | `01:31` notes a 2,300-line handler is still edited | Make conditional (S08). Agree. |
| `01:47` | Coding runs on mid-tier models; "the prompt provided to them does the reasoning for them" | None. "Mid-tier" is in the same underived file as the 800 figure (check 11). | PLAN-040: a planner sub-agent implements each prompt before dispatch (check 9). 7 of 9 audits still record prompt defects (check 3). PLAN-026 allows the planner's vendor as coder. | Drop the claim (S05, S10). |
| `01:52` | Different model families fail differently; one reviewer catches about 60 %, three 85 %, five 92 % | Estimate; underived in the May 2026 guide (check 11) | One step shows two defects each found by one reviewer only (check 15). No rate. | Drop the numbers; keep the observation, labelled (S12). |
| `02:25` | A planning session that also writes prompts drifts; a producer that reviews its own prompts approves them | Derived; no incident of a combined session cited | On the adopter the planning session is the producer session (v7.7.3.2 audit `:93`) | Keep only "nobody approves its own output" (S17). Agree. |
| `03:11` | "documentation grows faster than any context window, __especially__ when documentation is written by AI" | None cited in the guide | Supported by record: state file 69,750 bytes, decision log 128,003 bytes, prompts to 306,737 bytes, check files to 270,945 bytes (checks 5, 8; K52) | Holds. The first agent left it out. It is the one claim about AI that the adopter's record confirms most clearly, and the method has no check against it. |
| `04:62` | The stop template "is what prevents" the plausible-narrative trap | None (C08) | None | Unsupported. The exit code stops the block; the comment is a report format. |
| `04:101` | An interactive `run` "will hang the agent" | Project example, no commit cited | Adopter keeps the rule (`AGENTS.md`, "never use `esphome run`") | A tool fact, not a model limit. Belongs in the example. |
| `05:3` | The prompt-writing session "drifts from its own guide for the same reasons a coding agent drifts from a prompt" | Batch 1 and 2 defects (`05:13`; K47: 13 lint-matching lines in batch 1) | 7 of 9 post-adoption audits record prompt defects despite the gates | Drift is recorded. The fix is unproven (S33). |
| `05:34`, `07:15` | Compliance with any one rule falls as the number of rules rises | No number (K57) | Not measurable from the record | Label as the author's observation (S34). Agree. |
| `06:27` | Blind implementation of review findings damages the code "as often as it improves it" | "As often as" has no record | One record that a reviewer was wrong: a GPT review cited paths that do not exist (check 13) | Keep assess-then-fix; drop the rate (S40). Agree. |
| `06:44` | "No reviewer will catch" a heap exhaustion after three weeks, or a board-specific stack overflow | Examples, no commit cited | The reverse case is recorded: reviews found defects that device checks did not observe (check 15) | Keep the principle; the absolute "no reviewer" is opinion. |

Summary of (b). Of the claims above, two have a record that still supports them at `4f7384f` (`03:11`, and `05:3` as an observation). Three rest on one file of 2026-05-06 in which they appear with no derivation (`01:29`, `01:47` "mid-tier", `01:52`). One has a counter-record (`01:19`). The rest are single incidents or have no record. None was measured as a rate. A version 3 that states these as limits of agents will need retraction when models change; stated as "what the method does not rely on", they stay true. I agree with the first agent's wording direction 3 on this.

## 4. The 45 verdicts

"agree" means I stand behind the first verdict and its direction. "narrow" means the verdict class may stand but its scope or its evidence must change. "disagree" means I would change the verdict class.

| ID | First verdict | Mine | Verdict I stand behind | Note and evidence |
| --- | --- | --- | --- | --- |
| S01 | reword | narrow | reword | "Never trust" is absent (check 1). `README.md:26` accepts one cheap check. Proportion is already stated (`README.md:16`, `:52`) and bounded nothing on the adopter (check 5). Add where checking ends: a tool, the running system or a human (section 2, finding 4). |
| S02 | reword | agree | reword | `03:7` holds; `03:83` already counts the tracker. "One short file" failed: `CURRENT-STATE.md` is 69,750 bytes at `4f7384f`. |
| S03 | reword | agree | reword | `01:16` already hedges. I found no repository record of the memory incident (`03:88`, `03:100`). As a rule of the method it survives better tools. |
| S04 | reword | narrow | reword | Drop "literal-minded" (`04:93` contradicts it). Keep its protective core in words: an instruction that seems wrong is a stop, never a silent change (template:17; adopter `CLAUDE.md` section 0). The first agent's keep-list omits this. |
| S05 | drop | disagree | reword | Split it. Keep "the operator owns goal, bounds and acceptance checks" (`01:23`): v3's own task file rests on it. Drop "the agent supplies labor" and "the prompt does the reasoning" (`01:47`): check 9 (the planner implements each prompt first) and check 3 (7 of 9 audits record escapes). |
| S06 | reword | agree | reword | Single incidents from spring 2026, no rate. One counter-record (check 14). Keep preconditions as commands. |
| S07 | reword | agree | reword | The record is one AI-written analysis of 2026-04-09 about rewritten prompts (check 12). It supports comparing constraints after a rewrite, not literal execution. |
| S08 | make_conditional | agree | make_conditional | The May 2026 guide states about 800 with no derivation (check 11); `01:31` hedges. Never-hand-edit stays where generated files exist, with the identity check (`01:35`). |
| S09 | drop | agree | drop | Budgets are prose (`03:21`) and were overrun (K52). Check 24 found no coding agent harmed by reading. Keep only "current facts apart from history". |
| S10 | drop | agree | drop | "Mid-tier" stands in the same underived file as the 800 figure (check 11). The adopter allows the planner's vendor as coder (`decision-log.md:68`). A cost choice. |
| S11 | make_conditional | agree | make_conditional | Hours are estimates (`README.md:59`). The adopter's KPI table still holds only pre-adoption phases (check 19). Figures belong in the example. |
| S12 | drop | narrow | drop (the numbers) | Drop the percentages (underived, check 11). Keep, labelled as one observation: on v7.7.2.2 two firmware defects were each found by one reviewer only (check 15). No rate follows from it. |
| S13 | make_conditional | agree | make_conditional | `02:62` was broken in two days (`decision-log.md:65`). About 10 of the 17 logged freeze exceptions concern how reviews are run (check 8). Floor of one. |
| S14 | reword | agree | reword | Prompts reached 46 to 307 KB and check files 48 to 271 KB (check 5). The adopter added a one-page operator guide per step on adoption day (check 21). Keep approve, decide, merge. |
| S15 | reword | agree | reword | `02:9`'s counts carry no incident (K58). The adopter produced bundles rolling (`decision-log.md:86`, `:109`). One change, one PR stays. |
| S16 | reword | agree | reword | Keep the principle. By the audits' own notes, 14 of 22 fix cycles corrected only documents, evidence or bookkeeping (check 4). The in-PR documents themselves generate review rounds. |
| S17 | reword | agree | reword | On the adopter the planning session is the producer session (v7.7.3.2 audit `:93`: "producer session 1 = planning sessions 44 and 45"). Keep "nobody approves its own output". |
| S18 | reword | agree | reword | Tiers were in force (`development-process-guide.md:209-211`) while check files grew from 804 to 3,855 lines (check 5). "Only lever" is false. |
| S19 | keep | agree | keep | No cluster refutes it; K28 asks only for one clarification. Model independent. |
| S20 | keep | agree | keep | Record at `02:98-99`; the adopter repeats it (`CLAUDE.md` section 0). One command before a theory is the cheapest defence against invented explanations. |
| S21 | keep | narrow | keep, with a size check | Keep the five questions, Q5 above all (`07:30`). The adopter's batch-4 file is 240 lines and 38,308 bytes, mixed with live-extract tables and a design (check 23). "Short" needs a check, or it grows like the rest. |
| S22 | reword | agree | reword | State file 69,750 bytes; decision log 128,003 bytes with 123 PLAN rows, 61 containing "amends" (check 8). The forms grew without limit; the routing intent stays. |
| S23 | keep | agree | keep | Record: `160e90c` (PR #235). Apply K27. Its cost there: 16 files, +1,211 lines, including a 765-line agent prompt (`git show --stat`). |
| S24 | drop | agree | drop | The adopter no longer uses three files: a step has a prompt, `checks.sh`, `review.md`, `audit.md`, a consolidated audit, a session log and an operator page (`ls prompts/phase7`, `Docs/operator`). The three-file form has no record. |
| S25 | drop | agree | drop | v7.7.3.2: two producer sessions and two auditor runs, then two MEDIUM prompt defects and 3 fix cycles (audit `:81`, `:93`, `:96`). |
| S26 | reword | agree | reword | Confirmed (check 19). |
| S27 | reword | narrow | reword | The adopter has used repair-once since 2026-11-22 (`decision-log.md:87`). Add in words what the reword only implies: the agent never edits a check or its expected value (`00:10`) and never weakens a test (K17). |
| S28 | reword | narrow | reword | Evidence correction: the adopter's history records out-of-scope edits by agents (check 13: PR #148, three remediation commits; PR #133). The guide does not cite them, so C03's "unsupported" is true of the guide only. The stop has a record. Directories and a list read from `main` are still needed (K02). |
| S29 | keep | agree | keep | v7.7.3.2 stopped on a stale count (34 against 42) and on a supplied spec reading the wrong folder, after two audited producer sessions (check 14). |
| S30 | make_conditional | narrow | make_conditional | A style label bounds nothing: the adopter's MEDIUM "intent" prompt of v7.7.3.1 is 273,141 bytes with 142,528 inside code fences (check 16). Supplied code needs a size check at any tier. Also: on a HIGH step with fixed code, review findings could not be fixed in the PR (check 15). |
| S31 | keep | narrow | keep (first half) | Keep "the agent runs what a shell allows". "Verbatim in the PR body" (`04:101`) is the agent's own copy (C23) and can carry credentials (K42). Where CI can run a check, CI's run is the one that counts. |
| S32 | keep | agree | keep | Irreversibility rules. The adopter's `AGENTS.md` permissions section has no rollback, least-privilege or network line (my read of the file; K39). Bot push: `AGENTS.md` cites `2d247a8` on PR #247. |
| S33 | reword | narrow | reword | "Supply the cap as a number" was tried and did not hold: caps on 2026-11-25 and 12-08, exceptions on 12-11 and 12-16, four sessions against two on R12 (check 10). The rule must also say what happens at the cap (the adopter's PLAN-058, `:101`: fix, cut or split). |
| S34 | reword | agree | reword | The contract went from 90 lines and 18,497 bytes to 94 lines and 28,970 bytes (check 17). A line limit was met by longer lines. `05:34` has no number (K57). |
| S35 | drop | agree | drop | Batch 2 predates the linter merge by about five hours (check 18). The claim is unshown, not disproved. |
| S36 | make_conditional | agree | make_conditional | Each gate answers a batch defect (`05:13`), and all of them protect embedded facts and code. Without those, preconditions as commands are enough. K24: no exit. |
| S37 | reword | narrow | reword | The adopter froze meta-work (`decision-log.md:50`) and then logged 17 rows as exceptions to it; 16 of 26 merges since adoption are documentation or tooling (checks 7, 8). A numeric bound was excepted as well (check 10). A bound that a log row can waive did not hold. |
| S38 | reword | agree | reword | Agree. Add: the guide has no path from an adopting project back to the guide (check 20). The adopter's exceptions sit only in its own log. |
| S39 | keep | agree | keep | Record at `07:26`. Its strongest use is not embedding code at all (`04:93`): a compile removes only syntax errors, and four firmware defects were still found in compiled fixed code (check 15). |
| S40 | reword | agree | reword | A reviewer being wrong is recorded: a GPT review cited paths that do not exist in the repository (check 13). "As often as" has no record. K13's gap stays. |
| S41 | drop | disagree | reword | Drop the verdict, the self-grades and the score (K13). But every adopter number used in these audits comes from these files (check 3), and the state file's KPI table was not filled (check 19). Keep a short record of countable facts: rounds, stops with their cause, escapes. |
| S42 | keep | agree | keep | Keep. The adopter shows the reverse too: reviews found firmware defects that device checks did not observe (v7.7.2.2 audit `:79`). Neither replaces the other. `06:50`'s "most" has no record. |
| S43 | make_conditional | narrow | make_conditional | Targets predate v2 (K46), and `06:75` itself accepts 2:1. A hard "verification may not outgrow the change" has no record either: on v7.7.3.2 the kept tests are +2,718 lines for +550 of code (check 6). Bound the one-off step checks, as a finding and not as a stop. |
| S44 | keep | agree | keep | The principle is model independent. The two figures cite no record, yet the adopter made "+40 %" a rule (check 22). Figures go to the example. |
| S45 | reword | agree | reword | `README.md:85` already says one project. K46 and K34 hold. The count of 36 template lines is the inventory's; I did not recount it. |

Counts: agree 32, narrow 11, disagree 2. Verdicts I stand behind: keep 10 (S19, S20, S21, S23, S29, S31, S32, S39, S42, S44), reword 23, make_conditional 6, drop 6 (S09, S10, S12, S24, S25, S35).

## 5. Where I push back, in short

1. S05 and S41 should not be dropped whole. Each holds one part that version 3 itself relies on: the operator owns goal, bounds and acceptance checks (S05); a step leaves a record of countable facts (S41). Dropping the row drops that part with it.
2. Three proposed remedies were already tried on the adopter and did not hold there:
   - "Add proportion" (S01, S18): tiers were in force while check files grew almost fivefold (check 5).
   - "Supply the cap as a number" (S33, S37): two caps, two logged exceptions and one overrun within eight days (check 10).
   - "Intent is the default" (S30): the adopter's MEDIUM steps carry that label and prompts of 92 to 273 KB (checks 5, 16).
   In each case the prose rule existed and a later decision row set it aside. Opinion: a bound holds only if a tool reads it, or if the thing being verified is made smaller. That is the guide's own S39 applied to the method.
3. Two evidence statements of the first agent are true of the guide but not of the adopter's history: the scope list does have incidents behind it (S28, check 13), and a wrong reviewer is recorded (S40, check 13). Neither changes the verdict; both make the kept rule better founded.
4. One new bound proposed by the first agent has no record: "verification may not outgrow the change it checks" as a hard rule (S43). Kept tests are legitimately larger than the code they test. The record supports a narrower target: the step-specific check script that is written once, is larger than the change, and has defects of its own (v7.7.3.1 audit `:55`: "The clock read through a float caused a false stop"; check 14, amendment A2).
5. On the "never trust" question I agree with the first agent's reading and add one point: the rule has a floor and no terminal (section 2).

## 6. Load-bearing statements the first agent left out

At most eight, as asked. Others worth a row are listed after the table.

| Ref | Statement | Why it bears load |
| --- | --- | --- |
| `README.md:16`, `00:3`, `00:18-24` | Start from the one-page workflow and add each further part only when its named trigger occurs | The guide's only stepwise answer to "how much is enough". The adopter bound the full method on day one (`decision-log.md:51`). Keep; make it the entry rule. |
| `01:12` | "every 'cannot/do not' in the rows below cost the source project at least one day wasted" | It is the stated evidence for the whole capability table. No record is cited. Unverified. |
| `01:16-21`, left column | What agents "reliably do": bounded instruction to working code, tests and matching docs; find defects from a checklist and a diff; run builds, tests, deploys; review each other | Capability claims as much as the right column, and version 3's agent freedom rests on them. No record cited. On the adopter the documentation rows fit worst (check 4). |
| `02:95` | "Anything that affects production needs the first two" (direct measurement from a named build, and source inspection) | A sufficiency rule: it says what evidence is enough for production. Model independent. Keep. |
| `03:11` | "documentation grows faster than any context window, __especially__ when documentation is written by AI" | A claim about AI that the adopter's record confirms (checks 5, 8, 17). The method has no check against it. Keep, with a size check. |
| `04:66`, `05:29` (F-7) | A comment cannot fail; "The gate ran" is not "the gate enforced": a check counts only if its failure stops something | Defines what a check is. K01 and K09 show the guide's own templates break it. Keep; it also limits what counts as verification. |
| `04:93`, `05:64` | One extra review round on a real diff "is cheaper than an audit round on prose"; "the cheapest way left to find defects was simply to run the prompt" | The guide's own statement that running beats auditing text. Observed without record. It is the direct answer to the audit race; S37 covers only the second half. |
| `04:103` | Keep credentials, tokens and private keys out of prompts, PR bodies and posted logs | Protects against a disclosure that cannot be undone. S32 cites `04:113-118` only. Record: the adopter's SEC-003 (`decision-log.md:63`; K42). Keep. |

Also left out, lower weight: `05:30` and `05:47` (a producer's account of its own reasoning "is input, not evidence", the general form of K13); `04:107` (the self-containedness test, which pulls facts into prompts and so works against `04:87`); `06:40` (zero fix cycles is also consistent with undiscovered defects); `06:49` (evidence must exercise the criterion as written); `03:48` (freshness: verify before trusting a state file more than one step old); `02:82` (archived documents are evidence, not instructions).

## 7. Not verified, and limits

- K46 to K49 were re-checked at the points in section 1 only (checks 11, 18, 19). Other parts are the reconciliation's.
- The adopter's per-step figures (checks 3, 4, 14, 15) are typed by the coding agent in its own audit files. I did not compare them with PR histories or fix commits.
- "14 of 22 fix cycles are documents only" (check 4) and "about 10 of 17 freeze exceptions concern reviews" (check 8) are my readings of one-line descriptions and row openings.
- Check 14: that the agent "noticed" the stale count is my inference from the session log. I did not read the linked PR comment.
- Check 12: the 30 % figure for scope violations in the April analysis has no cited rows. I verified two incidents (check 13), not the share.
- Check 13 shows out-of-scope edits in April 2026 on Phase X. I did not search the nine post-adoption steps for one.
- Whether the adopter's coding model counts as "mid-tier" cannot be decided from these sources. The audits name "Codex, GPT-6" and `decision-log.md:141` names "GPT-6.2 Sol, effort Medium".
- `06:50` ("most ... weeks before"), `06:87-88` (plus or minus 40 %, factor 1.6), `03:49` (a recommendation lost for six weeks) cite no record and I found none. They may be true.
- Whether the operator read the full prompts is not recorded. Check 21 shows only that a one-page guide per step was added.
- All adopter evidence comes from one adoption in the author's own project. It shows what happened there, not a controlled comparison.
- The proposals marked "Opinion" in sections 2 and 5 have not run on any project.
