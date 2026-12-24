# Map of the Claude-2 audit onto the reconciliation (label map:claude2)

Date: 2026-12-24. Author: Claude (Anthropic), one specialist agent in a multi-agent review. This file maps claims. It does not judge whether a claim is true.

## Inputs

- Audit mapped ("Claude-2"): `/home/user/audit-work/inputs/01-pitfalls-and-reasoning-shackles.md` and `/home/user/audit-work/inputs/02-recommendations.md`. The same two files are in the audit folder as `2026-12-23_claude-2_pitfalls-and-reasoning-shackles.md` (identical) and `2026-12-23_claude-2_recommendations.md` (differs only in the file name it cites on line 3; checked with `diff`).
- Mapped onto: `/home/user/audit-branch/Audit-Methodology/2026-12-23_reconciliation-report.md` (clusters K01-K60, section 4 "not taken", section 5 dropped claims) and `2026-12-23_reconciled-recommendations.md` (changes 1-17, "Confirmed, but no edit"). Both read in full.
- Guide lines cited by either side were read at `/home/user/HowTo-LLM-Assisted-Workflow-v2` (450c446) to place each claim in the right cluster.

## How to read the table

- One row per atomic claim: 92 rows. C, U, N, T, E, S, O are kind `finding`; A is kind `numeric`; D, R, L are kind `recommendation`. The audit has no section of claims it rejected itself, so no row has kind `self_rejected`.
- `maps_to` lists K ids and changes. For relation `new` it is empty, and the nearest cluster, if any, is named in the note as "Adjacent".
- Relation values: `same` (the reconciliation confirmed the same point or chose the same fix), `narrower` (this audit claims less), `broader` (this audit claims more; the note says what the extra part is), `contradicts` (the reconciliation refuted it, rated it lower in a way that changes the conclusion, or explicitly did not take the fix), `new` (no cluster or change covers it).
- Many rows of this audit bundle several sub-claims. Where the parts map differently, I chose the relation of the row's main point and put the rest in the note. Rows where one part was refuted or declined but the row is not marked `contradicts`: C1, C6, C13, U3, N5, O5, D5, R7, R15, R18, S9.
- Severity scales differ. The audit's High means "changes what an agent does, or lets a failed check pass". The reconciliation rated no cluster high by majority. I noted a severity difference only where it is large (C1 to C7).

## Counts

| Relation | Rows | Ids |
| --- | ---: | --- |
| same | 24 | C3, C4, C7, C10, C14, U1, N4, N6, T2, T4, T7, E1, E2, E3, E4, E5, E7, A1, D1, D2, R1, R4, R6, L1 |
| narrower | 4 | C11, U8, E6, E8 |
| broader | 33 | C1, C2, C5, C6, C9, C12, C13, U2, U3, U6, U9, N2, N5, T1, S2, S3, S8, S9, O2, O4, O5, A2, A3, D5, R5, R7, R9, R10, R11, R12, R15, R16, R18 |
| contradicts | 10 | C8, S5, A4, D3, D4, D6, R2, R3, R14, R17 |
| new | 21 | U4, U5, U7, N1, N3, T3, T5, T6, S1, S4, S6, S7, S10, O1, O3, A5, R8, R13, L2, L3, L4 |
| total | 92 | |

## Rows marked contradicts, in one place

| Id | What the reconciliation decided |
| --- | --- |
| C8 | K20 refuted the first half: in context 'never code' means the producer does not implement. The second half, 01:47 against intent style, has no cluster. |
| S5 | K28 reads 02:84 as applying the scoped list by design (v2.3), keeps only a narrow wording gap (low) and makes no edit. |
| A4 | The reconciliation's contract is a third file: 94 lines, 28,970 B, within 150 lines. I confirmed prompts/producer-contract.md has that size. The audit left the question open. |
| D3 | Not taken: one repair (Claude) and a pre/post split (Neon), since a repair may not change the expected value. Change 13 rewrites the count rule; the stop stays. |
| D4 | The CI variant was explicitly not taken (needs bundles on main, a required status, full history). Changes 4-5 keep the agent-run gate and make it name the head. |
| D6 | K28 is 'confirmed, no edit': 02:70 already scopes the list, and a fix that drops the plan's rank (Neon) was rejected. |
| R2 | CI reading a committed list was explicitly not taken; change 4 writes the list verbatim from §3 by heredoc. The deliverables check and directory entries have no cluster. |
| R3 | As D3: the pre/post split was not taken; change 13 changes what is counted and keeps one checkpoint type. |
| R14 | As D6: K28 gets no edit. |
| R17 | K20 was refuted ('only loose wording remains') and gets no edit. Model-tier advice per prompt style has no cluster. |

## Rows marked new, in one place

| Id | Claim |
| --- | --- |
| U4 | 'Last verified more than one step old' compares a date with a step count; the agent template bumps the date in every PR, so the trigger cannot fire in normal flow (03:48, 07:38, T-agent:94). |
| U5 | 'Audit' has five meanings: planning assumption audit, pre-batch assumption audit, producer audit before dispatch, consolidated audit of a PR, methodology audit (02:105, T-assume:1, 05:47, 06:33, 05:15). |
| U7 | The auditor is a role with model-family requirements (05:47) that is absent from the roles table (02:17-23). |
| N1 | Failures began at ~800 lines, split threshold ~2,000 and a 2,300-line file is still edited; the threshold is 2.5 times above the failure point, against 'act before agents start failing' (01:29, 01:31, 01:34, R:65). |
| N3 | A 30 KB prompt 'leaves little room' (01:37) but is about 7-8 K tokens at 4 bytes per token, inside the bundle budget (03:18); sizes mix KB and tokens (07:16). |
| T3 | An audit that quotes a linted phrase verbatim fails lint: the audit template asks for verbatim quotes (T-audit:11) and the audit lives under prompts/ (T-readme:11), which the linter covers (T-lint:3). |
| T5 | The scope gate matches exact paths only; a directory or glob entry does not match, so every new file, including a new test, must be predicted by the producer. |
| T6 | The scope gate passes when a required deliverable (state file) was not updated; no mechanical check covers the in-PR deliverables that 02:11-13 calls the merge gate. |
| S1 | Literal executor at every tier: the preamble (T-agent:14) and 02:21 allow obey or stop, while low and medium tiers ask the agent to design code (04:93). |
| S4 | Capability claims are built into structure: 'Agents reliably do not' (01:14-21) reflects one project in 2026 and drives roles, model tiers and file limits; no rule re-tests them when models change (06:61). |
| S6 | Cause named without test: 'Context windows decide your file sizes' (01:27); observed: rising fix cycles above ~800 lines, far below any context window; 01:34 says the failure does not look like a context error [I]. |
| S7 | Fix by addition: incidents and review rounds each add a table, field, gate or KPI; closure requires additions (06:58-59). |
| S10 | 'Audit' appears 86 times across the guide's markdown files with five meanings; gate, checkpoint, check and verification overlap. |
| O1 | Patching by addition: chapters+README grew 8,357 to 12,469 words (+49%), templates/tests/examples 3,296 to 6,297 (+91%), files 19 to 28; three review rounds in one day (CL:3-31); C3, C6, C9, C10, C13 sit at patch seams. |
| O3 | v1 premises were kept after v2 changed them: C8 and shackle 1. |
| A5 | Against 7 lint rules (R:66), the adopter's scripts/lint-prompts.sh has rule ids L1 to L11. |
| R8 | A glossary of at most 15 terms: five names for the five kinds of audit; define batch, session, round, fix cycle. |
| R13 | Closure adds a rule only together with its check or with the removal of another line; one sentence of lint policy, recurrence first; ship the starter with no project-specific ERROR rule active. |
| L2 | Level 2: ask at least two fresh sessions from different vendors ten fixed questions against an answer key, on v2.3.1 first and after the fix, three runs each; drop a fix where sessions already agree. |
| L3 | Level 3: on one throwaway branch of the project, seed one known defect per gate (seven listed); pass when each is caught by its designated mechanical gate with a non-zero exit. |
| L4 | Level 4: pilot of one phase or six steps with measures, formulas, thresholds and a revert rule committed before step 1, taken from the repository and PR platform only, compared with the previous six steps. |

## Full table

### Section 1: contradictions C1-C14

| Id | Kind | Claim | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| C1 | finding | AI output is untrusted (R:26), yet evidence, audit, verdict and scores are written by the coding agent about its own work (04:101, 06:48, 06:33-38, T-audit:7); producer self-report is banned (05:47). | K13, K06, change 8, change 6 | broader | K13 keeps only a narrow form (medium): a dismissed HIGH finding does not fail the verdict. The F-8 analogy was refuted. Audit rates High. |
| C2 | finding | A checkpoint tests the prompt's assumptions and is never fixed by the agent (04:64), yet the template places checkpoints after the agent's own edits (T-agent:84-90, EX:7-16); 'checkpoint saves' (06:40) mixes prompt and agent errors. | K19, change 13 | broader | K19 confirms brittle counts after the agent's edits (medium) and calls the stop deliberate. Extra: the contradiction framing and the checkpoint-saves mixing. Audit rates High. |
| C3 | finding | 'A comment cannot fail' (04:66), yet the template's §2 gate and second PRE-PR check are comments (T-agent:46-53, 107-108); probe: exit 0 with a wrong version. | K01, change 2, change 1 | same | Same defect, same fix direction. K01 adds that the PRE-PR tail masks a failure only with several commands. Severity: High here, medium there. |
| C4 | finding | A phase's prompts are produced in one session (01:48), yet every value must be extracted live (04:84, 05:42); the repair has the coding agent edit the next prompt and handoff (02:11, 03:64); 'batch' is undefined. | K21, K22, K30, change 14 | same | Same points and fix. K22 calls 'against role separation' opinion. Severity: High here; medium (K21, K30) and low (K22) there. |
| C5 | finding | Artifact ownership is stated twice with different owners: handoff (04:13 vs 03:64, T-handoff:3), assumption audit (02:19, 02:105 vs T-assume:3), per-batch metrics in a per-PR file (05:68 vs T-audit:1, 35); bundle's route to main unstated. | K30, K22, K55, K25, change 14, change 16 | broader | Each part has a cluster (medium or low). Extra: 'two sessions each assume the other wrote the file' and the link to 03:88. Audit rates High. |
| C6 | finding | Consolidated audit must be in the reviewed branch yet is completed after the last review (06:33 vs T-setup:43, EX:42); templates and flowchart order evidence differently (02:38-41 vs T-setup:19, 36, 42); no rerun after review fixes. | K04, K05, change 5, change 6 | broader | Core is K04 and K05 (medium). Extra: 'reviewer check 8 cannot pass as written'; K04 says a draft satisfies #8 and #1 is the problem. Audit rates High. |
| C7 | finding | The agent prompt says the process guide overrides it (T-agent:7), yet the agent executes the prompt literally, needs no other document and does not read the method layer (04:107, T-agent:14, 03:17, 04:116). | K07, change 9 | same | Same point, same fix (delete template:7). Severity differs: High here; low in K07, because preamble rule 4 covers a conflict. |
| C8 | finding | Producer 'produces prompts, never code' (02:20) yet prescriptive prompts carry compiled code (04:91, 05:46); coding goes to a mid-tier model because 'the prompt does the reasoning' (01:47), yet low/medium tiers use intent style (04:93, 02:58-59). | K20 | contradicts | K20 refuted the first half: in context 'never code' means the producer does not implement. The second half, 01:47 against intent style, has no cluster. |
| C9 | finding | Lint 'owns every rule it can express', three rules mandated up front (05:9, 03:68, 04:76, 05:45), vs rules only after recurrence (T-lint:3, 34, 00:22); prose rules must fall (05:56) yet 05:54, 06:58-59 add lines. | K57, change 11 | broader | K57 covers only 05:56 as weak evidence (low). Extra: up-front against recurrence-first lint rules, no retirement step, a rule count that can only grow. |
| C10 | finding | The producer reads the whole method layer (~15 K tokens) each session (03:17, 03:23), yet the producer contract is ~150 lines with the rest on demand (05:58); the contract has no template. | K23, change 9 | same | Same point, medium in both. Change 9 rewrites 03:23 and defines the contract from existing text; it declines a contract template. |
| C11 | finding | 'No third option' for recommendations (03:49, 06:62, T-state:49), yet two templates offer 'rejected' (T-audit:45, T-assume:27). | K53, change 10 | narrower | K53 confirms this wording conflict and adds the ledger growth in the adopter's state file (medium). The audit rates it Low, wording only. |
| C12 | finding | Small change, two prescriptions: one review, no bundle (00:3) or low tier with bundle, lint, five reviewers (02:58, 02:62); 'tiered by risk' (R:52) vs fixed count; audit in every PR (02:11) vs non-trivial only (06:33). | K14, change 12 | broader | K14 confirms the fixed count against README:16 and 00:3. Extra: no rule selects the path for a small change, and 02:11 against 06:33 on the audit. |
| C13 | finding | Measured behaviour is 'not a ranking to apply' (02:70) yet is rank 2 of the list (02:73); the restart protocol ranks plans against state (03:84, restart-checklist:22); the worked example cites two unranked sources (02:84). | K28 | broader | K28 keeps a narrow form (low, no edit): #2 and #5 are in the list by design, and 03:84 is a state question. The unranked-sources part is new. |
| C14 | finding | Instructions come from 'two places only' (04:116), yet the method uses three more operator channels: setup block A, the one-line review instruction, the decision after a stop (T-setup:5-22, 26, T-agent:151). | K44, change 15 | same | Same point, same severity (low), same adopter evidence ('its setup block'). |

### Section 2: undefined or overloaded terms (rows numbered U1-U9 in table order)

| Id | Kind | Claim | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| U1 | finding | 'Batch' is used 11 times in the chapters and README and never defined; metrics are per batch, audits per PR, prompts per step (05:13, 05:42, 05:68). | K30, K55, change 14, change 16 | same | K30 says 'batch' is undefined; K55 covers per-batch numbers in a per-PR audit. Changes 14 and 16 remove the word. The count of 11 is not in the reconciliation. |
| U2 | finding | 'Fix cycle' is 'review rounds after the first PR' in one place (R:63) and 'fix-cycle PRs' in another (05:71). | K56, change 16 | broader | K56 says the term is defined only at README:63. Extra: 05:71 as a second meaning; change 16 leaves 05:71 as it is. |
| U3 | finding | The verification-to-production ratio has three wordings (02:64, 06:75, 07:36); none says whether the five code reviews count; if they do, the default pipeline exceeds 2:1 by construction [I]. | K56, change 16 | broader | K56 confirms the open question; change 16 puts a step's reviews in the divisor. The conditional 'exceeds 2:1' matches the PDF claim that K56 refuted. |
| U4 | finding | 'Last verified more than one step old' compares a date with a step count; the agent template bumps the date in every PR, so the trigger cannot fire in normal flow (03:48, 07:38, T-agent:94). |  | new | No cluster or change. Change 17 touches Last verified only in the restart text (03:86). |
| U5 | finding | 'Audit' has five meanings: planning assumption audit, pre-batch assumption audit, producer audit before dispatch, consolidated audit of a PR, methodology audit (02:105, T-assume:1, 05:47, 06:33, 05:15). |  | new | No cluster on the overloaded term. Adjacent: K30 and change 14 retitle the 'Pre-batch assumption audit'. |
| U6 | finding | Process guide, critical rules list, session log, lessons, errata, producer contract and AGENTS.md are required without definition or template; 01:78 says 'see templates in this repo' for AGENTS.md and CI path filtering; neither exists. | K23, K07 | broader | K23 covers the contract and calls the missing AGENTS.md starter disclosed (templates/README.md:19); both templates were declined. Extra: the other five terms and CI path filtering. |
| U7 | finding | The auditor is a role with model-family requirements (05:47) that is absent from the roles table (02:17-23). |  | new | No cluster or change names the auditor role. |
| U8 | finding | Verdict FAIL is '≥1 high finding' without saying unresolved, while the same table offers 'fixed here' (T-audit:7, 13). | K24, K13, change 8 | narrower | Change 8 adds 'not fixed here' to the same line. K24 also claims no rule clears a FAIL and nothing limits re-audits. |
| U9 | finding | README:14 says the author's opinion is 'marked as such', yet no sentence in the guide is marked (grep). | K58, change 17 | broader | K58 confirms unlabelled categorical defaults (02:9, 04:101, 02:62). 'No sentence is marked' is extra; change 17's new README:14 text still says opinions are marked. |

### Section 3: numbers that do not reconcile (rows N1-N6 in table order)

| Id | Kind | Claim | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| N1 | finding | Failures began at ~800 lines, split threshold ~2,000 and a 2,300-line file is still edited; the threshold is 2.5 times above the failure point, against 'act before agents start failing' (01:29, 01:31, 01:34, R:65). |  | new | No cluster on this inconsistency. Adjacent: K49 says the 800 figure has no source record, and change 11 deletes it. |
| N2 | finding | The bundle is 10-20 K tokens (03:18), yet agent execution (state file plus bundle) is budgeted at 10-15 K (03:24); reviewers read the bundle per the table and not per the budget line (03:25). | K06, change 6 | broader | K06 confirms the review budget omits the prompt against 03:18. Extra: the bundle size exceeds the agent-execution budget; no cluster. |
| N3 | finding | A 30 KB prompt 'leaves little room' (01:37) but is about 7-8 K tokens at 4 bytes per token, inside the bundle budget (03:18); sizes mix KB and tokens (07:16). |  | new | No cluster. Adjacent: K52 and change 10 turn some token budgets into byte limits; 01:37 and 07:16 are unchanged. |
| N4 | finding | KPI row 'Wall-clock per step' has the target '≤3 h operator time' (06:72); cadence elsewhere is 1.4 calendar days per step (01:43). | K56, change 16 | same | K56 states it; change 16 renames the row 'Operator time per step'. |
| N5 | finding | 'Seven chapters' (eight listed, R:11, R:34-41); 'six LLM platforms in five roles' (five vendors named, one role is the human, R:7, R:70); '7 rules' under 'defect classes' (six classes, R:66, T-lint:17). | K51, change 11 | broader | K51 confirms six against five platforms and rejects the README:66 part (count is right). 'Seven chapters' and the roles count are not in the reconciliation. |
| N6 | finding | The state file records 'main at SHA' inside the PR that creates the next main commit, so the field cannot be correct when written (T-state:10, T-handoff:10). | K32, change 17 | same | Same point for T-state:10 (low); change 17 drops the SHA. T-handoff:10 is not cited in K32. |

### Section 4: tooling defects T1-T7

| Id | Kind | Claim | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| T1 | finding | The linter misses 'see the previous prompt' (the phrase 03:68 names), 'see v7.7.1.2 prompt.' at a sentence end and 'see the v7.7.1.2 prompt'. | K08, change 3 | broader | The first two are K08 and match change 3's new L3 pattern. 'see the v7.7.1.2 prompt' is extra: I ran that pattern and it does not match. |
| T2 | finding | L1 is case-sensitive: 'Post-merge deliverables', as R:66 and 04:33 spell it, passes; L7 ('any spelling', T-lint:17) is not in the starter. | K08, change 3 | same | Same point; change 3 makes the scan case-insensitive (grep -niE). |
| T3 | finding | An audit that quotes a linted phrase verbatim fails lint: the audit template asks for verbatim quotes (T-audit:11) and the audit lives under prompts/ (T-readme:11), which the linter covers (T-lint:3). |  | new | No cluster. Adjacent: K08 and change 3 leave L1 unanchored and accept that a hit on body text fails closed. |
| T4 | finding | The scope gate reads an allowed list the agent writes into .git (T-agent:58); an agent that lists an extra file gets PASS; the list is not committed and the gate prints counts only. | K02, change 4 | same | Same point, reproduced in both. K02 adds the stale list in a reused clone. Medium there. |
| T5 | finding | The scope gate matches exact paths only; a directory or glob entry does not match, so every new file, including a new test, must be predicted by the producer. |  | new | No cluster or change. |
| T6 | finding | The scope gate passes when a required deliverable (state file) was not updated; no mechanical check covers the in-PR deliverables that 02:11-13 calls the merge gate. |  | new | No cluster. Adjacent: change 6 edits Block B #8, the reviewers' presence check, and adds no mechanical check. |
| T7 | finding | tests/run-tests.sh hard-codes templates/ paths and the starter's placeholder patterns (lines 6-7, 55-56), while T-readme:3 and :15 tell adopters to run it on their checkout and adapt the patterns. | K11, change 1 | same | K11: in the scripts/ layout 29 of 31 cases fail, loudly. Change 1 rewords templates/README.md:15 and keeps the hard-wired paths. |

### Section 5: evidence status of the central prescriptions (rows E1-E8 in table order)

| Id | Kind | Claim | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| E1 | finding | Risk tiers for producer audits are not shown in use: 'the source project learned this by not having it' (02:64). | K46, change 11 | same | K46: no v2 addition had run at release; change 11 names tiered producer audits. K46 rests on git history, this audit on the guide's text. |
| E2 | finding | Intent-and-acceptance style, the default for low and medium tiers, is not shown in use: 'Trial the second style on one low-risk step ... let the data decide' (04:95). | K46, change 11 | same | Change 11 names intent-and-acceptance prompts among the v2 additions that had not run on a code step. |
| E3 | finding | Compile before dispatch was not done at the time (07:26, EX:38); the text gives no later observation. | K46, change 11 | same | Change 11 names compile-before-dispatch among the v2 additions that had not run. |
| E4 | finding | Process-level guardrails were 'still open when development was paused' (05:15). | K46 | same | Falls under K46's 'no v2 addition had run at release'. Change 11's list does not name the guardrails. |
| E5 | finding | Rule budget, 150-line contract, freeze rule and ratio KPI are stated as rules with no observation. | K46, change 11 | same | Change 11 names the producer contract and the freeze rule; the rule budget and ratio KPI fall under K46's general statement only. |
| E6 | finding | Linter in use, 'the sample is small' (05:36); because CI lint blocks the PR, absence of a linted pattern in merged prompts is true by construction; the text does not say whether it fired [I]. | K47, change 11 | narrower | K47 goes further: by the timeline no batch followed the linter. The by-construction argument is not in K47, and this audit has no timeline. |
| E7 | finding | Five reviewers, never trimmed, rests on 'an estimate, not a measured detection rate' (01:52), yet the rule is categorical (02:62). | K14, K49, change 12, change 11 | same | K14: the basis is a labelled estimate and one example. K49: the rates have no source record. K14 adds that README:14 calls five a default. |
| E8 | finding | The results table does not say which method version produced the figures; R:47 says the v1 method 'broke on the next feature phase'. | K46, change 11 | narrower | K46 shows from git history that the figures predate most of v2. This audit only says the table does not state its version. |

### Section 6: reasoning shackles S1-S10

| Id | Kind | Claim | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| S1 | finding | Literal executor at every tier: the preamble (T-agent:14) and 02:21 allow obey or stop, while low and medium tiers ask the agent to design code (04:93). |  | new | No cluster rules on it. Adjacent: K20 ('role inversion' is a design opinion) and Neon RS-1, of which K13 kept only the self-grading part. |
| S2 | finding | Stop is the only safe move: stop on doubt, mismatch, scope and context; only the operator overrides (02:23); each stop spends operator time (01:45); the only self-repair lane is a failing unit test. | K19, K35, change 13, change 14 | broader | K19 covers stops on brittle counts and calls the stop deliberate (README:14); K35 says a STOP costs operator time. The general framing is extra. |
| S3 | finding | Source-project numbers act as targets: the KPI Target column (06:70-75), 6-12 steps, five reviewers, 2,000 lines, 150 lines, 2:1, ±40 %, ×1.6; R:14 calls them defaults but the tables do not mark them. | K58, K14, change 17 | broader | K58 confirms unlabelled categorical defaults at 02:9, 04:101 and 02:62; change 17 rewrites README:14. The KPI targets, ±40 % and ×1.6 are extra. |
| S4 | finding | Capability claims are built into structure: 'Agents reliably do not' (01:14-21) reflects one project in 2026 and drives roles, model tiers and file limits; no rule re-tests them when models change (06:61). |  | new | No cluster or change. |
| S5 | finding | Ranking as verdict: a nine-level list invites 'level N wins' ('settles ... in ten seconds', 02:84), against 02:70. | K28 | contradicts | K28 reads 02:84 as applying the scoped list by design (v2.3), keeps only a narrow wording gap (low) and makes no edit. |
| S6 | finding | Cause named without test: 'Context windows decide your file sizes' (01:27); observed: rising fix cycles above ~800 lines, far below any context window; 01:34 says the failure does not look like a context error [I]. |  | new | No cluster on the causal claim. Adjacent: K49 says no failure near 800 lines is recorded; change 11 deletes that figure. |
| S7 | finding | Fix by addition: incidents and review rounds each add a table, field, gate or KPI; closure requires additions (06:58-59). |  | new | No cluster. Adjacent: the reconciliation's own rules 1-2 (add no section, net decrease), and Claude-1 F28 on guide growth, which was dropped. |
| S8 | finding | Pattern equals rule: 'no linted defect class came back' (05:36) counts strings; 05:54 admits that a body sentence with the same defect passes. | K47, change 11 | broader | K47 rejects 05:36 on the timeline and change 11 replaces it. The strings-not-rules argument is extra; K12 cites 05:54 as the guide's own qualification. |
| S9 | finding | Self-certification: see C1. | K13, K06 | broader | As C1: only the narrow K13 form survives; the F-8 analogy was refuted. |
| S10 | finding | 'Audit' appears 86 times across the guide's markdown files with five meanings; gate, checkpoint, check and verification overlap. |  | new | No cluster on vocabulary. Same subject as U5. |

### Section 7: where the problems come from (bullets O1-O5 in order)

| Id | Kind | Claim | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| O1 | finding | Patching by addition: chapters+README grew 8,357 to 12,469 words (+49%), templates/tests/examples 3,296 to 6,297 (+91%), files 19 to 28; three review rounds in one day (CL:3-31); C3, C6, C9, C10, C13 sit at patch seams. |  | new | No cluster on origin or word counts. Adjacent: Claude-1 F28 (the guide breaks its own rule budget) was dropped; K59 covers the release failures. |
| O2 | finding | The same content is kept in two or three places: the review instruction differs (06:25 vs T-setup:26); the checkpoint-failure comment has three versions (04:53-59, T-agent:143-151, EX:23-27); several section lists are in chapter and template. | K29, change 17 | broader | K29 and change 17 cover the checkpoint comment (04:52-60 against the template) and 04:25. Extra: 06:25 against setup:26, EX:23-27, the general duplication claim. |
| O3 | finding | v1 premises were kept after v2 changed them: C8 and shackle 1. |  | new | Root-cause claim with no cluster. It rests on C8, whose first half K20 refuted, and on S1, which has no cluster. |
| O4 | finding | One project and one operator, written in categorical language; R:85 says so, the chapters do not carry the caveat. | K58, K57 | broader | K58 and K57 confirm specific lines (02:9, 04:101, 02:62, 04:15). The claim about the chapters in general is extra. |
| O5 | finding | Guide not subject to its own method: no acceptance criteria, no check besides two scripts; broken links fixed in two releases (CL:19, CL:37), no link check added, against 00:22; v2.2 announced unshipped fixes (CL:13, CL:25). | K59 | broader | K59 confirms the v2.2 fact and calls it disclosed, fixed, not material. Extra: the link-check gap; the reconciliation declined a link check (Neon rec 13). |

### Section 8: adoption signal, sizes (rows A1-A5 in table order; kind numeric)

| Id | Kind | Claim | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| A1 | numeric | State file budget ~2 K tokens (03:15), 'about 8 KB' (EX:54): 7,943 bytes at b64cd77 and 69,750 bytes at 4f7384f, 8.8 times larger. | K52 | same | K52 has 69,750 B and 'about 9x'. Its baseline is 8,129 B at adoption (8062726), not 7,943 B at b64cd77. |
| A2 | numeric | Decision log, budget one line and one sentence (03:72): 170 lines, 128,003 bytes, median line 431 characters, longest 9,732. | K52, K33 | broader | 128,003 B matches K52. K33 counts 147 rows, mean 864 characters. Median 431, longest 9,732 and 170 lines are not in the reconciliation. |
| A3 | numeric | Prompts over ~20 KB are a warning sign (07:16): the last five agent prompts are 115,699 to 306,737 bytes; each step also has a checks.sh of 119,340 to 270,945 bytes. | K52 | broader | K52: nine code prompts of 46-307 KB, so the upper bound matches. The checks.sh sizes are not in the reconciliation. |
| A4 | numeric | Producer contract ~150 lines (05:58): development-process-guide.md is 399 lines, planner-start-here.md 134; the audit did not establish which one the project treats as the contract. | K23, K52 | contradicts | The reconciliation's contract is a third file: 94 lines, 28,970 B, within 150 lines. I confirmed prompts/producer-contract.md has that size. The audit left the question open. |
| A5 | numeric | Against 7 lint rules (R:66), the adopter's scripts/lint-prompts.sh has rule ids L1 to L11. |  | new | No cluster gives the adopter's lint-rule count. |

### Recommendations, section B: decisions D1-D6

| Id | Kind | Claim | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| D1 | recommendation | Produce a bundle one step at a time after the previous step merges, not in batches; if batches stay, list the values deferred to execution-time checks. | K21, change 14 | same | Change 14 makes the same choice at 01:48. The batch fallback is not in the reconciliation. |
| D2 | recommendation | The coding agent may not edit prompts or handoffs of later steps; it records discoveries in its session log and the producer applies them. | K22, change 14 | same | Same fix: 02:11 and template:98 lose the edit, the session log gains 'what the next step must know', the producer writes the handoff. |
| D3 | recommendation | A failed check after the agent's own edit: two named types, a precondition (stop) and a result check (fix within scope, a fixed number of attempts, then stop). | K19, change 13 | contradicts | Not taken: one repair (Claude) and a pre/post split (Neon), since a repair may not change the expected value. Change 13 rewrites the count rule; the stop stays. |
| D4 | recommendation | The authoritative result of a gate lives in CI on the PR head; the PR body is a convenience copy. | K02, K05, change 4, change 5 | contradicts | The CI variant was explicitly not taken (needs bundles on main, a required status, full history). Changes 4-5 keep the agent-run gate and make it name the head. |
| D5 | recommendation | Decide which path a small change takes in a full-method project and whether review depth varies by tier: make the minimum workflow the low tier, or say explicitly that it is not. | K14, change 12 | broader | Change 12 sets each tier's reviewer count in advance. Extra: merging the minimum workflow into the low tier (one review); per-tier numbers were declined. |
| D6 | recommendation | Treat measured behaviour as a separate question and replace the ranked list by a three-question table. | K28 | contradicts | K28 is 'confirmed, no edit': 02:70 already scopes the list, and a fix that drops the plan's rank (Neon) was rejected. |

### Recommendations, section C: improvement items R1-R18

| Id | Kind | Claim | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| R1 | recommendation | Replace every comment-form expectation in the agent template with an executable test; test it by extracting the §2 block, feeding a wrong value and expecting a non-zero exit. | K01, change 2, change 1 | same | Change 2 does this with a chk function that also prints expected and actual; change 1 adds the wrong-VERSION test case. |
| R2 | recommendation | Producer commits the allowed-path list and checks with the bundle; scope gate reads the list at the PR base; CI runs gate and checks on the PR head; add a deliverables-changed check; decide directory entries. | K02, change 4 | contradicts | CI reading a committed list was explicitly not taken; change 4 writes the list verbatim from §3 by heredoc. The deliverables check and directory entries have no cluster. |
| R3 | recommendation | Apply D3: two check types with different names and failure rules in chapter 4 and the template; 'checkpoint saves' counts preconditions only. | K19, change 13 | contradicts | As D3: the pre/post split was not taken; change 13 changes what is counted and keeps one checkpoint type. |
| R4 | recommendation | One sequence for review, evidence and audit; evidence carries its commit; if the head changes after review, CI reruns gates and device evidence is retaken or marked stale; reviewer check 8 drops the finished audit. | K04, K05, change 5, change 6 | same | Changes 5-6 do this: head named, rerun after later commits, flowchart reordered, #8 loses the audit. Difference: the agent reruns, not CI; no 'marked stale' option. |
| R5 | recommendation | One artifact table (artifact, author, when, which PR, checked by whom), including how a bundle reaches main; delete the scattered statements it replaces. | K25, K30, K22, K55, change 14, change 16 | broader | The reconciliation fixes the same ownership conflicts sentence by sentence. Extra: the table itself, and which PR carries a bundle (K25 confirms that gap; change 14 only says who lints). |
| R6 | recommendation | Remove the precedence line from the agent prompt and state precedence once, for the producer; list the operator's channels in 4.9. | K07, K44, change 9, change 15 | same | Change 9 deletes template:7 and moves precedence to the producer contract; change 15 names the operator in 04:116. |
| R7 | recommendation | Delete template content restated in chapters (review instruction, checkpoint comment, PR sections, section lists, the five questions) and link to the template; CI checks that each verbatim block occurs in one file. | K29, change 17 | broader | Change 17 does this for the checkpoint comment only. Extra: the other blocks and a CI uniqueness check; a related string-parity check (Neon rec 13) was declined. |
| R8 | recommendation | A glossary of at most 15 terms: five names for the five kinds of audit; define batch, session, round, fix cycle. |  | new | No change adds a glossary (its rule 1: add no section). Adjacent: changes 14 and 16 remove 'batch' and define fix cycles in place. |
| R9 | recommendation | One rule register (id, rule, kind, enforcement, evidence) that replaces the README legend, the undefined critical rules list and the missing producer contract. | K23, K58, change 9, change 17 | broader | Same problems, smaller fix: change 9 defines the contract from existing text, change 17 rewords README:14. The register is a new artifact; a contract template was declined. |
| R10 | recommendation | Each KPI gets a formula and a computing command; drop any KPI not computable; say whether code reviews count in the ratio; take agent-typed scores out of the feedback loop or label them commentary. | K56, K55, change 16 | broader | Change 16 defines the terms, settles the reviews question and moves process numbers to the operator. Extra: computing commands, dropping KPIs, removing the agent's prompt-quality score. |
| R11 | recommendation | Turn size budgets into checks: state file, agent prompt, decision-log line length, contract length; thresholds are the project's; use baseline mode for existing debt. | K52, K33, change 10 | broader | Change 10's --sizes mode checks state file, log row and contract, and mentions baselining old rows. Extra: an agent-prompt size check. |
| R12 | recommendation | Apply D5: the tier sets deliverables and review depth, or the general claim at R:52 is narrowed to producer audits. | K14, change 12 | broader | Change 12 sets the reviewer count per tier. Extra: tier-dependent deliverables, and the alternative of narrowing README:52. |
| R13 | recommendation | Closure adds a rule only together with its check or with the removal of another line; one sentence of lint policy, recurrence first; ship the starter with no project-specific ERROR rule active. |  | new | No change does this. Adjacent: K57 and change 11 reword 05:56; K12 (refuted) treats L4 and L5 as placeholders to replace. |
| R14 | recommendation | Apply D6: measured behaviour is separate, and a three-question table replaces the ranked list. | K28 | contradicts | As D6: K28 gets no edit. |
| R15 | recommendation | Linter: make L3 catch the guide's own example phrases; decide case sensitivity for L1; keep audits out of linted paths or lint prompt files only; let the tests run from an adopter's paths. | K08, K11, change 3, change 1 | broader | The L3 and L1 parts match change 3. Audits out of linted paths has no cluster. Tests from adopter paths was not taken (paths stay hard-wired). |
| R16 | recommendation | State each number once, labelled observed or default; reconcile the six rows in section 3. | K49, K51, K56, K32, change 11, change 16, change 17 | broader | Changes 11, 16 and 17 fix the rows that have clusters (N4, N6, part of N5). Extra: the once-and-labelled rule, and rows N1-N3. |
| R17 | recommendation | Say that the producer writes code only in prescriptive prompts and needs a checkout and toolchain to compile it; give model-tier advice per prompt style. | K20 | contradicts | K20 was refuted ('only loose wording remains') and gets no edit. Model-tier advice per prompt style has no cluster. |
| R18 | recommendation | Fix the 'no third option' wording and the README counts, and add a link check in CI (the class recurred twice, CL:19 and CL:37). | K53, K51, change 10, change 11 | broader | Change 10 removes 'no third option'; change 11 leaves the platform count to the author. The link check was declined (Neon rec 13, part a). |

### Recommendations, section D: verification levels L1-L4

| Id | Kind | Claim | Maps to | Relation | Note |
| --- | --- | --- | --- | --- | --- |
| L1 | recommendation | Level 1: the checks named in section C run in the guide repository by the existing tests.yml; they prove that text and templates are consistent, not that the method works. | change 1, change 2, change 3, change 10 | same | Matches the reconciliation's rules 3-4 (test first, failing on 450c446) and its new test cases. Those cover fewer checks than section C names. |
| L2 | recommendation | Level 2: ask at least two fresh sessions from different vendors ten fixed questions against an answer key, on v2.3.1 first and after the fix, three runs each; drop a fix where sessions already agree. |  | new | No cluster or change. The reconciliation verifies by tests and scratch copies only. |
| L3 | recommendation | Level 3: on one throwaway branch of the project, seed one known defect per gate (seven listed); pass when each is caught by its designated mechanical gate with a non-zero exit. |  | new | No change proposes a drill on the project. Adjacent: the reconciliation's own mutant and wrong-value probes in scratch repositories (rule 4, change 1). |
| L4 | recommendation | Level 4: pilot of one phase or six steps with measures, formulas, thresholds and a revert rule committed before step 1, taken from the repository and PR platform only, compared with the previous six steps. |  | new | No change proposes a pilot. Adjacent: change 16 makes the guide's keep-or-revert rule per step over the same observation period (K55). |

## Parts of the audit outside the requested split

These were not split into rows. They are listed so that nothing in the audit is silently left out.

| Part of the audit | Nearest part of the reconciliation | Difference |
| --- | --- | --- |
| Pitfalls, "Short answer" item 4: 31 of 31 tests pass; all 58 relative links and anchors resolve; the templates pass the guide's own linter; `scope-gate.py` failed closed in every probe | Report section 2 step 5 ("the guide's 31 tests pass"); the Claude-1 "verified as correct" list on `scope-gate.py` | The link count and the templates-pass-lint result are not in the reconciliation. |
| Pitfalls, section 8, "Reading [I]": every size limit is a prose rule with no check, and on the adopter the sizes did not hold | K52 | Same point. K52 adds the per-row argument for the decision log. |
| Recommendations, ground rule A2: net size does not grow (baseline 12,469 words in chapters and README) | Reconciled rule 2: net decrease, measured in bytes (76,118 B at 450c446) | Same rule, different unit. |
| Ground rule A3: one normative location per rule; templates carry the text agents receive | Reconciled rule 3 (template, chapter text and test change in one commit); change 17 on 04:50-60 | Related, not the same: the reconciliation keeps both locations in step, and removes the copy only for the checkpoint comment. |
| Ground rules A4 and A6: a mechanical rule names its check and has a failing fixture; a fix is done when its check passes | Reconciled rule 4 (write the test first, show it fails on 450c446) | Same direction. |
| Ground rule A5: every prescription states its evidence, observed or proposed | Change 11 (results text names its period and process) | The reconciliation does this for the results text only. |
| Section E: no new chapter, template or KPI; no several review rounds before a pilot | Reconciled rules 1 and 6 (add no section; one pass, no new audit round) | Same direction. The audit's own items R8 (glossary) and R9 (rule register) add artifacts, which reconciled rule 1 would not allow as written. |

## Checks I ran for this mapping

- `diff` of the two input files against the copies in the audit folder: file 01 identical; file 02 differs on line 3 only.
- Change 3's proposed L3 pattern, `see (the previous |v[0-9]+(\.[0-9]+)+ )?(prompt|step)([^[:alnum:]_]|$)` with `grep -niE`, on four lines in a scratch file: it matches "Scope: see the previous prompt", "(See v7.7.1.2 prompt.)" and "see step 3 list", and does not match "see the v7.7.1.2 prompt for scope". This is the basis of the note on T1.
- Adopter at 4f7384f, read only: `prompts/producer-contract.md` is 94 lines and 28,970 bytes, which are the figures K23 and K52 give for the contract; `Docs/development-process-guide.md` is 399 lines and `Docs/planner-start-here.md` 134 lines, the figures in A4; `CURRENT-STATE.md` is 69,750 bytes and `Docs/decisions/decision-log.md` 170 lines and 128,003 bytes (A1, A2); `scripts/lint-prompts.sh` contains ids L1 to L11 (A5). This is the basis of the note on A4.
- Word limits (claim at most 35 words, note at most 30) and the id format of `maps_to` were checked by script on all 92 rows.

## Limits

- The reconciliation's working table (639 rows) is not committed, so a cluster is known only by its one-row summary and the changes that cite it. A sub-claim counted here as "extra" or "new" may have been seen in that working table and folded into a cluster without being named. Unverifiable from the committed files.
- Relation values are my judgment (opinion) where a row is mixed. The note states the split so that a reader can re-label.
- Nothing here says whether a claim of the audit or a verdict of the reconciliation is correct.
