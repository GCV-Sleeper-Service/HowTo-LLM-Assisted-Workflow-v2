# Adopter deviations: how the source project's practice differs from the guide (v2.3.1)

Date of this check: 2026-12-24. Read-only. Nothing was changed in the guide, the audit folder or the adopter repository.

## 0. Scope, sources and limits

- GUIDE = `/home/user/HowTo-LLM-Assisted-Workflow-v2` at `450c446`. Guide lines are cited as `file:line`.
- ADOPTER = `/home/user/ESP32-GW-multi-sensor`, `main` at `4f7384f` (2026-12-21). Adoption commit `8062726` (2026-11-14, "docs: bind HowTo v2.3.1 as method of record (PLAN-012, PLAN-017; refs #228) (#234)").
- Main source: `Docs/decisions/decision-log.md` at `4f7384f` (170 lines, 128,003 bytes, 147 table rows). I read every row dated 2026-11-14 or later in full (117 rows, log lines 50 to 166).
- Also read in full at `4f7384f`: `Docs/development-process-guide.md` (399 lines), `Docs/planner-start-here.md` (134 lines), `prompts/producer-contract.md` (94 lines), `AGENTS.md` (as loaded), and sections 1 to 4 and 7 to 8 of `prompts/handoff/phase7/method-return-2026-12-08.md`.
- Not read, by the rules of this task: the private planning repository (`Planning-Workflow`), other branches, GitHub issues. Where a row points there, I say so.
- The classification in sections 1 and 2 is my judgment from the row text. One rater, no second check. 27 of the 117 rows mix classes (a row can hold a product design and a process rule); each row is counted once, under the class that carries most of its numbered items. The column "Mixed" marks them.
- "Dir" is also my judgment: `+` the row adds work, a check, a document or a control; `-` it removes or limits one; `0` neither.
- Dates are the dates written in the rows. A row can reach `main` later than its date: the rows dated 2026-11-14 other than PLAN-012 and PLAN-017 were not in the log at `8062726` (2 rows there); PLAN-049 is dated 2026-11-27 and holds decisions up to 2026-12-04, and it is not in the log at `aa77d9e` (2026-11-27).
- No causal claim is made here. This paper counts and cites; it does not show that any rule slowed or sped up delivery.

## 1. Decision-log rows since adoption: counts

Command basis: a Python script over the log (`/tmp/claude-0/s/983388445139/scratchpad/wf3/adopter/stats.py`) with my classification file (`cls.tsv` in the same folder).

### 1.1 Totals

| Measure | Value |
|---|---|
| Table rows in the log at `4f7384f` | 147 |
| Rows dated before 2026-11-14 | 30 |
| Rows dated 2026-11-14 or later | 117 (PLAN-012 to PLAN-123, which is 112 rows, plus HEAP-002a, BOARD-002, SEC-002, SEC-003, SEC-004) |
| Bytes of those 117 rows | 122,667 of the file's 128,003 |
| Rows over 1,000 bytes | 40 of 117 (longest: PLAN-049, 9,732 bytes plus the newline) |
| Rows that say "amends" or "supersedes" | 63 of 117 |
| Distinct PLAN ids named after the word "amends" | 38 |

### 1.2 By class (my judgment)

| Class | Rows | Bytes | Median row bytes | Mixed rows |
|---|---|---|---|---|
| Process rule (how prompts, checks, reviews, audits, sessions or documents are made) | 74 | 79,592 | 704 | 10 |
| Product or architecture decision | 26 | 28,494 | 784 | 12 |
| Plan or schedule decision (order, scope, tier of a named step, fleet, routing) | 17 | 14,581 | 565 | 5 |
| Total | 117 | 122,667 | | 27 |

### 1.3 The 74 process rows, by sub-class (my judgment)

| Sub-class | Rows | Ids |
|---|---|---|
| Relaxes or drops a guide rule | 6 | PLAN-027, 032, 044, 045, 066, 106 |
| Tightens or adds a gate, check, audit, document or metric beyond the guide | 27 | PLAN-017, 018, 021, 023, 024, 030, 031, 034, 035, 037, 038, 040, 043, 047, 049, 059, 060, 061, 063, 072, 073, 074, 078, 094, 101, 108, 123 |
| Clarifies or fills a gap the guide left | 6 | PLAN-020, 028, 029, 033, 042, 090 |
| Other: binds a venue, model, tool or account (the guide leaves these to the project) | 20 | PLAN-019, 022, 026, 036, 039, 041, 046, 064, 065, 070, 076, 080, 081, 084, 085, 086, 093, 102, 109, 110 |
| Other: limits a check or loop that the project itself added | 7 | PLAN-048, 052, 057, 058, 062, 071, 091 |
| Other: one-step exception to the project's own cap (PLAN-057) | 3 | PLAN-082, 088, 107 |
| Other: applies a guide rule as written | 2 | PLAN-012 (freeze, 05-keeping-the-producer-honest.md:62), PLAN-055 (scoped token, 04-writing-prompts.md:113) |
| Other | 3 | PLAN-025 (archive), PLAN-056 (one return PR), PLAN-083 (AGENTS.md trimmed) |

In the four classes the task names: relaxes 6; tightens or adds 27; clarifies or fills a gap 6 (26 if the 20 venue and tool bindings are counted here); other 35 (15 without the bindings).

Direction of the 74 process rows (my judgment): 39 add work or control, 14 remove or limit it, 21 neither.

### 1.4 By week (Monday to Sunday, by the date written in the row)

| Week starting | Product | Plan | Process | of which relax | add | fill | bind | cap | exception | adopt | other | Dir + | Dir - | Dir 0 | Row bytes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-11-09 (only 11-14) | 5 | 3 | 6 | 0 | 3 | 1 | 1 | 0 | 0 | 1 | 0 | 3 | 1 | 2 | 6,245 |
| 2026-11-16 | 0 | 0 | 24 | 4 | 10 | 4 | 5 | 0 | 0 | 0 | 1 | 12 | 4 | 8 | 31,659 |
| 2026-11-23 | 0 | 0 | 4 | 0 | 2 | 0 | 1 | 1 | 0 | 0 | 0 | 3 | 1 | 0 | 21,670 |
| 2026-11-30 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2026-12-07 | 6 | 7 | 30 | 1 | 8 | 1 | 9 | 6 | 2 | 1 | 2 | 16 | 7 | 7 | 26,906 |
| 2026-12-14 | 14 | 7 | 9 | 1 | 3 | 0 | 4 | 0 | 1 | 0 | 0 | 4 | 1 | 4 | 32,836 |
| 2026-12-21 | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 3,351 |
| Total | 26 | 17 | 74 | 6 | 27 | 6 | 20 | 7 | 3 | 2 | 3 | 39 | 14 | 21 | 122,667 |

Reading the table (observation, not cause): in the first two weeks after adoption (14 November to 22 November) 30 of 38 rows are process rules. The first code step after adoption merged on 2026-11-23 (`a33a5cc`, v7.7.1.2). From the week of 14 December the mix turns: 21 of 30 rows are product or plan decisions.

## 2. The 20 most consequential process rules (my selection and judgment)

Selection rule I used: a row is "consequential" when it changes what every later step must do, or changes a rule the guide states. Quotes are exact words of the row. "Reason" is what the row itself gives; where the row gives none, I say so.

| # | Id, date, log line | Content in one sentence | Class | Guide rule it changes | Incident or reason in the row |
|---|---|---|---|---|---|
| 1 | PLAN-012, 2026-11-14, line 50 | Meta-work freeze until v1.0 is tagged, with listed adoption items as the only exceptions. | Applies a guide rule (longer term) | 05-keeping-the-producer-honest.md:62 ("until the next code step merges") | None in the row. 18 later rows call themselves "an exception to PLAN-012" (list in section 4). |
| 2 | PLAN-017, 2026-11-14, line 51 | Binds the guide at `v2.3.1`, adds a gate run on the day of dispatch, re-produces the three May prompts with audits, sets tiers and five reviewers. | Adds | Binds 02-operating-model.md:56-62 and 05:46-47; the day-of-dispatch gate is new | "to validate the method" |
| 3 | PLAN-023, 2026-11-16, line 65 | Reviews A, B and C: a third external review, required on MEDIUM and HIGH firmware steps; one review file per step. | Adds | 06-review-verify-close.md:19 ("does not change with the risk tier"), 02-operating-model.md:62 | "HowTo §6.1: a project sets its review default once" |
| 4 | PLAN-027, 2026-11-16, line 69 | The coding agent starts the inline review round itself and follows stop and recovery rules decided in advance. | Relaxes (more agent freedom) | 06-review-verify-close.md:23 (the operator gives the line after the inline reviews) | "stop rules decided in advance (operator decisions 2026-11-15)" |
| 5 | PLAN-031, 2026-11-16, line 73 | Every gate and checkpoint of a prompt is handed over as one check file with its SHA-256; the agent runs it and types no check. | Adds | New; 04-writing-prompts.md:9-13 names three bundle files | "(R3c closure, finding 2)" |
| 6 | PLAN-037, 2026-11-18, line 79 | One auditor for MEDIUM, two for HIGH, an audit file per step, a severity scale, re-audits in new sessions, and no dispatch with a confirmed HIGH. | Adds | 05-keeping-the-producer-honest.md:47 (auditors by tier; no dispatch condition, no re-audit) | "dispatch needs no HIGH or CRITICAL finding that the operator confirms"; no incident named |
| 7 | PLAN-038, 2026-11-21, line 80 | The producer contract (at most 150 lines), supplied files with SHA-256 copied by the check file, a review file in place of the two-step prompt. | Adds | 05:58 (contract of about 150 lines, applied); 04-writing-prompts.md:12 (setup-and-review prompt, replaced) | "The planning session decided the forms" |
| 8 | PLAN-040, 2026-11-21, line 82 | Before each external audit an internal sub-agent audits the bundle and executes it, up to two rounds. | Adds | 05-keeping-the-producer-honest.md:47 (a new layer under the tier audit) | "after the R5r trial" |
| 9 | PLAN-043, 2026-11-21, line 85 | One internal audit round at every tier, LOW included; dispatch through a setup file with its SHA-256; check blocks `inline` and `body`; fix cycles counted as commits per step. | Adds | 05:47 and 02-operating-model.md:58 ("Low tier: lint only"); 05:71 ("fix-cycle PRs") | "a count per step in place of the fix-cycle PRs of HowTo §5.6, which a batch counts" |
| 10 | PLAN-044, 2026-11-22, line 86 (and PLAN-066, 2026-12-08, line 109) | Bundles are produced rolling: each bundle after the step before it merges. | Relaxes or drops (batch production) | 05:42 (one table "committed with the bundle as the batch's assumption audit"); 03-state-and-continuity.md:64 (handoff N+1 amended in step N's PR) | "each from the code then on `main`" |
| 11 | PLAN-045, 2026-11-22, line 87 | The agent may repair its own edit once when a checkpoint fails on it; the inline round waits for two reviewers; the PR body names harness, model, context window and effort. | Relaxes | 04-writing-prompts.md:64, 02-operating-model.md:47; 02:22 (3 inline) | "This is a project exception to HowTo §4, \"A failing checkpoint is never fixed by the agent\", for a failure on the agent's own edit only" |
| 12 | PLAN-048, 2026-11-25, line 90 | At most three internal audit rounds per planning session. | Limits a project-added loop | New | "a two-turn GPT Astra audit uses a whole 5-hour quota of the operator's ChatGPT plan" |
| 13 | PLAN-049, 2026-11-27, line 91 | No at-mention of a bot on a step PR; reviews run outside the build host; R8's bundle went through internal rounds up to round 9 and three GPT Astra re-audits before "no further external audit". | Adds (mixed with the design of v7.7.1.4) | New | "such a mention can start a bot task that pushes to the branch (PR #247, commit `2d247a8`)"; "after internal round 9" |
| 14 | PLAN-057, 2026-12-08, line 100 | Budget per bundle: 2 producer sessions for MEDIUM, 3 for HIGH, each with at most 3 internal rounds and 1 external round. | Limits a project-added loop | 05-keeping-the-producer-honest.md:9 names "a measure/cap on how much verification a step may cost" and gives no number | The row gives none. Its record says: "its audit loop had no exit" (`prompts/handoff/phase7/method-return-2026-12-08.md:7`) |
| 15 | PLAN-058, 2026-12-08, line 101 | At the end of the budget a confirmed HIGH is fixed or cut, the rest goes to an issue, or the step is narrowed or split. | Limits | New ("amends PLAN-037's dispatch clause") | Same record, line 7 |
| 16 | PLAN-062, 2026-12-08, line 105 | A "reality check" of the method at the closure of Phase 7 and the next phase, then at most twice in 12 months. | Limits (and defines the project's own feedback point) | 06-review-verify-close.md:54-62 (phase closure, method update) | "amends process guide §4.3 item 8" |
| 17 | PLAN-063, 2026-12-08, line 106 | A HIGH bundle starts from a one-page design with expected results, approved by the operator before the bundle is written. | Adds | New; nearest 02-operating-model.md:105 (assumption audit) | None in the row |
| 18 | PLAN-072, 2026-12-09, line 115 (with PLAN-074 and PLAN-078) | One more review round: Codex is asked once for a review of the final head, after review B. | Adds | 06-review-verify-close.md:13-17 (five reviews) | "tests one Codex review of the final head"; "an exception to PLAN-012" |
| 19 | PLAN-101, 2026-12-15, line 144 | The producer contract and the audit template take eleven clauses of R12's lessons as new rules (ten for the contract, one for the audit template). | Adds | 05-keeping-the-producer-honest.md:56 ("If the producer-facing guide gets longer after an incident, you have written the incident down") | "take R12's lessons" |
| 20 | PLAN-123, 2026-12-21, line 166 | Producer KPIs (tokens, hours, compactions, plan usage) and a short retrospective comment by the coding agent after each step. | Adds | 05-keeping-the-producer-honest.md:68-73 (five numbers per batch) | "it is input, not evidence"; "#318" |

Two side notes from the rows (facts, not judgments):

- PLAN-078 (line 121) corrects the cause that PLAN-049 (3) gave for its at-mention rule: "The push on PR #247 (commit `2d247a8`) came from GitHub's hosted Codex agent (`openai-code-agent[bot]`), which a mention with other text started, not from the Codex review in GitHub". The rule stayed and the operator "turned GitHub's partner agents off on 2026-12-11".
- The caps of PLAN-057 were set aside for single steps soon after: R10 (PLAN-082, "an exception to PLAN-057 for R10"), R11 (PLAN-088, "a fourth producer session, and a fifth"), R12 (PLAN-095 (7), PLAN-096, PLAN-097, a third and a fourth session), R14 (PLAN-107, "an exception to PLAN-057 for R14"). PLAN-105 (5) records an internal round run "without asking first" as "an overrun of PLAN-048 (1) and accepted afterwards".

## 3. Guide rules relaxed, never used, and things added on top

### 3.1 Relaxed or dropped in practice

| Guide rule | Guide line | What the project does now | Adopter source |
|---|---|---|---|
| Stop, do not fix: "A failing checkpoint is never fixed by the agent." | 04-writing-prompts.md:64; 02-operating-model.md:47 | One repair when the checkpoint fails on the agent's own edit; a second failure or any mismatch of `main` stops. | decision-log.md:87 (PLAN-045 (4)); `Docs/development-process-guide.md:240` ("with one exception (PLAN-045)") |
| Reviewer count is set once and does not change with the tier (five: three inline, two external) | 02-operating-model.md:62; 06-review-verify-close.md:19 | The set depends on tier and kind of step: two inline reviewers are waited for, then A and C, then B, then one Codex request; review C is required only on MEDIUM and HIGH firmware steps; a LOW step without code ran with inline, B and Codex only. | `Docs/development-process-guide.md:119` and its table rows 1 to 7; decision-log.md:65 (PLAN-023), :78 (PLAN-036), :87 (PLAN-045 (1)), :155 (PLAN-112) |
| "Five reviewers on every code step" | 02-operating-model.md:62 | A step goes on when Copilot posts no complete review. | decision-log.md:74 (PLAN-032: "This qualifies \"five reviewers on every code step\" of PLAN-017 for Copilot only") |
| Batch production with one assumption audit for the batch | 05-keeping-the-producer-honest.md:42 | Rolling: each bundle is produced after the step before it merges. The batch assumption audit is still written (Batch 3 in PR #253, Batch 4 in the R13 PR). | decision-log.md:86 (PLAN-044), :109 (PLAN-066) |
| The handoff of step N+1 is written or amended inside step N's PR | 03-state-and-continuity.md:64; 02-operating-model.md:11 | The rule text is still in the project's guide (`Docs/development-process-guide.md:172`), but the next bundle does not exist yet when step N merges. Check: none of the nine code-step merge commits since adoption changes a file under `prompts/` that carries another step's version (`git show --name-only` on `a33a5cc`, `aa77d9e`, `c96d16b`, `a17ea31`, `c7fc568`, `cdaac28`, `3f57bc8`, `238f4bd`, `c4c1502`). The planner page says the planning session will "correct the next prompt at its gate". | `Docs/planner-start-here.md:80` |
| Planner and prompt producer are separate sessions ("Keep every role in its own session") | 02-operating-model.md:20, :25 | One session does both. The start prompt opens "Role: architect/planner and prompt producer", while the same page lists the guide's rule. PLAN-091 speaks of "producer session 5 (planning session 35)". The same session also runs the internal audit rounds as sub-agents and rules on their findings (PLAN-040). | `Docs/planner-start-here.md:107` against `:19`; decision-log.md:134 |
| Low tier: lint only | 05-keeping-the-producer-honest.md:47; 02-operating-model.md:58 | LOW: lint, one internal audit round, and a compile of embedded code. | `Docs/development-process-guide.md:209`; decision-log.md:85 (PLAN-043) |
| Medium: "prescribe only interface contracts" | 02-operating-model.md:59 | A MEDIUM step may supply finished code of a vendor override. | decision-log.md:149 (PLAN-106) |
| Three bundle files; a session handoff in every bundle | 04-writing-prompts.md:9-13 | Six to eight kinds of file (see 3.3); the session handoff only for a firmware step; the setup-and-review prompt is replaced by a setup file, a review file and an operator page. | `prompts/producer-contract.md:53`; `Docs/development-process-guide.md:203` ("A firmware step has no two-step prompt") |
| The operator pastes the one fixed line after the inline reviews | 06-review-verify-close.md:23 | The agent starts the inline round and assesses it by itself; the operator pastes the line after each external round. | decision-log.md:69 (PLAN-027); `Docs/development-process-guide.md` §2.4 |
| Decision log: "One line per decision ... the decision in one sentence ... Nothing else." (about 3 K tokens) | 03-state-and-continuity.md:72, :16 | One physical line per row, but 40 of the 117 rows since adoption are over 1,000 bytes and the log is 128,003 bytes. Rows carry designs, check logic and review answers. The log's own header still says "One-line index of architectural decisions" (decision-log.md:3). | measured, section 1.1 |
| State file of about 2 K tokens | 03-state-and-continuity.md:15 | `CURRENT-STATE.md` is 69,750 bytes at `4f7384f`. | `wc -c` |
| "fix-cycle PRs" as a batch metric | 05-keeping-the-producer-honest.md:71 | Fix-cycle commits per step. | decision-log.md:85 (PLAN-043, answer Q4) |
| Freeze: "no new audits of audits, no methodology rewrites" | 05-keeping-the-producer-honest.md:62 | Adopted as PLAN-012; 18 later rows are declared exceptions to it and 9 more say "within PLAN-012". Besides the two adoption rows (PLAN-012, PLAN-017) the log holds 72 process rows, all dated on or after the day of the freeze. | section 4 |
| Calendar from measured cadence | 06-review-verify-close.md:§6.6 (lines 79 onward) | "No forecast date is stored"; "every planned date is indicative". Estimates are in sessions. | decision-log.md:66 (PLAN-024), :57 (PLAN-018) |

### 3.2 Guide rules with no sign of use since adoption (as far as I checked)

| Guide rule | Guide line | What I found |
|---|---|---|
| Rule budget: prose rules go down, lint rules go up; an explanation is deleted once a lint check owns the rule | 05-keeping-the-producer-honest.md:54-56 | Critical Rules in `prompts/prompt-index-and-workflow.md`: 67 rows at `8062726` and 67 at `4f7384f`. Lint rule ids in `scripts/lint-prompts.sh`: L1 to L7 at `8062726`, L1 to L11 at `aa77d9e` and at `4f7384f` (none added after R5, 2026-11-16). Numbered rules in the producer contract: 59 at `aa77d9e`, 62 at `4f7384f`. "Critical Rule retirements" is an adoption item of PLAN-017 (line 51); PLAN-079 (line 122) says the mapping of the 67 Critical Rules "is not counted and may slip past v1.0". |
| Verification-to-production ratio as a tracked number | 06-review-verify-close.md:75; 07-pitfalls.md:36 | `CURRENT-STATE.md:272` reads "Verification : production sessions \| not recorded \| not recorded \| not recorded". The step records do list producer and auditor sessions (for example `prompts/phase7/v7.7.1.4-PR249-consolidated-audit-and-lessons.md:73-74`: 6 producer sessions, 5 audit sessions), but I found no computed ratio. |
| "Fewer facts are better than more checks." | 04-writing-prompts.md:87 | The direction went the other way: the per-step check file grew from 48,523 bytes (v7.7.1.2) to 270,945 bytes (v7.7.3.2) (`wc -c prompts/phase7/v7.7.*-checks.sh`). |
| A weekly scripted sample committed next to the state file | 06-review-verify-close.md:50 | No match for "weekly" in `CURRENT-STATE.md`, `Docs/plan-of-record.md`, `Docs/development-process-guide.md` or `scripts/`. Unverified beyond that grep. |
| Phase closure with a KPI row and a method update | 06-review-verify-close.md:54-62 | Not yet due: Phase 7's closure is the step R17, which has not merged. This is "not reached", not "dropped". |
| The one-page minimum workflow | 00-minimum-workflow.md | Not used: the project runs the full method on every step, documentation steps included (LOW documentation PRs have a prompt, a check file, a review file and reviews, for example R8r). |

### 3.3 Added on top of the guide

| Addition | Adopter source | Guide has |
|---|---|---|
| A check file per step with its SHA-256; the agent "types no check" | decision-log.md:73 (PLAN-031); `prompts/producer-contract.md:77` | Checkpoints written in the prompt (04-writing-prompts.md §4.3) |
| Supplied files with SHA-256, copied by the check file; a setup file with SHA-256; a gate record with the SHA-256 of the bundle; a shipped-package check on the delivered tar | decision-log.md:80, :85, :82, :103 (PLAN-038, 043, 040, 060); `prompts/producer-contract.md:57, :94` | Nothing on hashes or packages |
| A rehearsal of the whole PR on a fresh worktree, negative tests for every gate, a reference implementation, a builder and a rehearsal script per step | `prompts/producer-contract.md:87-89`; `Docs/planner-start-here.md:77`; decision-log.md:75 (PLAN-033) | "Compile before dispatch" (05:46) only |
| A pre-dispatch gate on the day of dispatch, plus a green workflow run on `main` at most 7 days old | decision-log.md:51 (PLAN-017), :76 (PLAN-034) | Gates before dispatch, no day-of-dispatch rerun |
| Internal sub-agent audit rounds at every tier, the first one "blind" | decision-log.md:82, :85, :102 (PLAN-040, 043, 059) | Tier audit only (05:47) |
| An audit file per step, re-audits in new sessions, a header table (model, context window, effort, tokens, compaction) on every audit and review | decision-log.md:79, :89 (PLAN-037, PLAN-047 (2)) | Two-auditor reconciliation in "one short file" (05:47) |
| A sixth and a seventh review: review C (a fourth model family) and one requested Codex review after review B | decision-log.md:65, :115, :117, :121 | Five reviews (06-review-verify-close.md:13-17) |
| A review transport: a restricted user, a permanent clone, a script over SSH, a staged file of GitHub data, screened answers | decision-log.md:119, :124, :129, :152, :153 (PLAN-076, 081, 086, 109, 110) | "Script what you can" (06:21) |
| An operator page per step; a review file per step; a plan of record; a planner entry page; a private planning repository for bundles, gate records and session notes | decision-log.md:60, :65, :66, :77 (PLAN-021, 023, 024, 035) | State file, decision log, phase plan, handoff (02-operating-model.md:72-80) |
| A one-page design for each HIGH step, approved before the bundle | decision-log.md:106 (PLAN-063) | Assumption audit (02-operating-model.md:105) |
| A budget of producer sessions and rounds, an end-of-budget rule, and per-step exceptions to both | decision-log.md:100, :101, :125, :131, :150 | "a measure/cap" named, no number (05:9) |
| A per-step metric line (producer sessions, internal and external rounds, auditor sessions, allowance stops, plan usage, open deferred HIGH), a column "Actual (sessions)", producer KPIs in tokens and hours | decision-log.md:104, :87, :166 (PLAN-061, PLAN-045 (5), PLAN-123) | Five numbers per batch (05:68-73) |
| Check blocks on the PR itself: `inline`, `body`, `body final`, `reviewb` | decision-log.md:85, :88, :89 | PR description skeleton (04 §4.2 row 8) |
| "Code Review Rules" in `AGENTS.md`, one of them about the checks themselves ("Gates, P1: a check or gate ... that passes when its condition fails") | `AGENTS.md:162`; decision-log.md:116 (PLAN-073) | F-7 names the failure (05-keeping-the-producer-honest.md:29), no review rule |
| No at-mention of a bot on a step PR | decision-log.md:91 (PLAN-049 (3)) | Nothing |
| A "reality check" of the method and a retrospective comment by the coding agent | `Docs/development-process-guide.md:302`; decision-log.md:105, :166 | Phase closure "Method update" (06-review-verify-close.md:59) |

Opinion, labelled as such: most additions in 3.3 are checks on the checking chain itself (hashes of files handed over, checks of the check file, audits of the audit inputs, screens of review inputs). The guide's own rule 05:79 ("a fix that removes it is better than a check that watches for it") points the other way. I did not test whether these additions caught defects; the step records hold counts that could answer it.

## 4. Is there a place where deviations from the guide are recorded as such?

Short answer: no dedicated place. The only record is the decision log, and it rarely names the guide.

| Check | Result |
|---|---|
| Rows since adoption that contain "HowTo" | 8 of 117: PLAN-012, 017, 023, 024, 042, 043, 045, 055 (log lines 50, 51, 65, 66, 84, 85, 87, 97) |
| Rows that name a guide section or guide file | 6: PLAN-023 (§6.1 and §6.2), PLAN-024 (§3.4), PLAN-042 (§5.3 item 5), PLAN-043 (§5.6), PLAN-045 (§4), PLAN-055 (`04-writing-prompts.md`, with a quote) |
| Rows that call themselves an exception to the guide | 1: PLAN-045, "This is a project exception to HowTo §4" (line 87) |
| Rows that state a replacement of a guide item without the word exception | 1: PLAN-043, "in place of the fix-cycle PRs of HowTo §5.6" (line 85) |
| Rows that cite the guide as the licence for a change | 1: PLAN-023, "(HowTo §6.1: a project sets its review default once)" (line 65) |
| Rows with the word "deviat" | 0 in the log; 0 in `AGENTS.md`, the process guide, the planner page and the contract |
| Rows that are declared exceptions to the project's own freeze, "exception(s) to PLAN-012" | 18: PLAN-021, 022, 023, 031, 034, 056, 072, 075, 076, 077, 078, 079, 080, 081, 083, 084, 085, 086 |
| Rows that say "within PLAN-012" | 9: PLAN-038, 042, 043, 044, 045, 046, 047, 048, 049 |
| Guide section references in the four binding files | process guide: "HowTo v2 §4.3" (line 240), "HowTo §5.5" (line 301); planner page: §2.2, §2.5, §3.5, §3.4; contract: §4.3, §5.3, §4.8; `AGENTS.md:129`: §4.9 |
| Files at `4f7384f` that contain "HowTo" | 57 (`git grep -l`), most of them prompts and check files that repeat rows |

Three further facts:

- The project's guide still states the precedence without exceptions: "On a question of method the HowTo wins" (`Docs/development-process-guide.md:5`). The relaxations and additions of section 3 are therefore recorded as project rows, not as departures from the document that "wins".
- The record of the process review after R8 says what happens to feedback for the guide: "Not changed, on purpose (master plan §7): ... the HowTo, whose candidates are decided at R17" (`prompts/handoff/phase7/method-return-2026-12-08.md:38`). So candidates for guide changes exist, they are held until the Phase 7 closure, and the list is in the private planning repository, which I did not read.
- The project has three feedback points of its own: the per-step record with process metrics (PLAN-061), the coding agent's retrospective comment (PLAN-123: "what escaped, its cause, one improvement; it is input, not evidence"), and the reality check at phase closure (PLAN-062; `Docs/development-process-guide.md:302`, whose result is "\"keep\", or at most three changes, each a lint, a deletion, a clearer word or an observation"). None of the three writes to the guide.

## 5. Growth over time

Commits: `8062726` (2026-11-14, adoption); `aa77d9e` (2026-11-27 13:20 -0800, the last first-parent commit on `main` on or before 2026-12-01; the next one is `c96d16b` on 2026-12-05); `4f7384f` (2026-12-21). Command: `git show <commit>:<path> | wc -c` and `| wc -l`.

### 5.1 Bytes (lines) of the four binding files

| File | `b64cd77` (2026-05-10, before adoption) | `8062726` | `aa77d9e` | `4f7384f` |
|---|---|---|---|---|
| `AGENTS.md` | 9,245 (194) | 9,918 (202) | 11,312 (195) | 12,264 (180) |
| `Docs/development-process-guide.md` | 17,225 (343) | 21,318 (367) | 34,770 (393) | 39,428 (399) |
| `Docs/planner-start-here.md` | absent | absent | 14,110 (133) | 13,537 (134) |
| `prompts/producer-contract.md` | absent | absent | 24,501 (91) | 28,970 (94) |
| Sum of the four | 26,470 | 31,236 | 84,693 | 94,199 |
| `Docs/decisions/decision-log.md` (for reference) | 5,290 (53) | 6,876 (55) | 55,177 (94) | 128,003 (170) |

- `Docs/planner-start-here.md` first appears in `84e8569` (2026-11-15) with 6,589 bytes (104 lines). `prompts/producer-contract.md` first appears in `d7740b5` (2026-11-21) with 18,497 bytes (90 lines).
- The contract keeps its cap of 150 lines (94 lines), and each rule is one physical line: its longest line is 1,663 bytes at `aa77d9e` and 1,990 bytes at `4f7384f`; 28,970 / 94 = 308 bytes per line.
- For scale: the guide's README plus chapters 00 to 07 are 76,118 bytes (`wc -c` in GUIDE, sum of nine files). The four binding files of the adopter are 94,199 bytes.
- `AGENTS.md` grew in bytes and shrank in lines (202 to 180); PLAN-083 records the trim.

### 5.2 Process rules in force: proxies only

I could not establish a single number of "rules in force", because 63 of the 117 rows amend or supersede earlier rows in part, and the net text of each rule would have to be rebuilt clause by clause. These proxies are exact counts:

| Proxy | `8062726` | `aa77d9e` | `4f7384f` |
|---|---|---|---|
| Decision-log rows present that I class as process rules (cumulative, not net of amendments) | 2 | 33 | 74 |
| All decision-log rows dated 2026-11-14 or later present | 2 | 41 | 117 |
| Numbered rules in `prompts/producer-contract.md` (`grep -cE '^[0-9]+\. '`) | file absent | 59 | 62 |
| Numbered items of the agent setup block, process guide §2.2 | 7 | 14 | 14 |
| Distinct PLAN ids cited in the process guide | 1 | 25 | 38 |
| Distinct PLAN ids cited in the producer contract | file absent | 21 | 40 |
| Lint rule ids in `scripts/lint-prompts.sh` | L1 to L7 (7) | L1 to L11 (11) | L1 to L11 (11) |
| Critical Rules in `prompts/prompt-index-and-workflow.md` | 67 | 67 | 67 |

## 6. Findings (each with its source)

1. Since adoption the log gained 117 rows; I class 74 as process rules, 26 as product or architecture and 17 as plan or schedule; the process rows hold 79,592 of the 122,667 row bytes (section 1; classification is my judgment).
2. Of the 74 process rows, 27 add or tighten, 6 relax a guide rule, 6 fill a gap, 20 bind a venue, model or tool, 7 limit something the project itself had added, 3 are one-step exceptions to the project's own cap, 2 apply a guide rule as written, 3 are other; by direction 39 add work or control and 14 remove it (section 1.3; my judgment).
3. Deviations from the guide are not recorded as such: 8 of 117 rows name the guide, 6 name a section or file, and one row (PLAN-045, decision-log.md:87) calls itself "a project exception to HowTo §4"; the process guide still says "On a question of method the HowTo wins" (`Docs/development-process-guide.md:5`).
4. What the log does record as exceptions are exceptions to the project's own freeze: 18 rows say "exception(s) to PLAN-012" and 9 say "within PLAN-012"; the guide's freeze rule (05-keeping-the-producer-honest.md:62) was adopted on day one and 72 process rows followed it.
5. Guide rules changed in practice: stop-do-not-fix (one repair, PLAN-045); a fixed reviewer set (now by tier and kind of step, PLAN-023, 036, 112); "Low tier: lint only" (now lint, an internal round and a compile, process guide:209); batch production (now rolling, PLAN-044, 066); the next handoff inside step N's PR (0 of 9 code-step merges touch another step's prompt files); planner and producer in separate sessions (`Docs/planner-start-here.md:107`: "Role: architect/planner and prompt producer").
6. Added on top: a check file per step with SHA-256 (PLAN-031), which grew from 48,523 to 270,945 bytes over nine steps; hashed supplied files, setup file and package check; internal audit rounds at every tier; an audit file, a review file and an operator page per step; review C and a Codex round; a review transport; a private planning repository (section 3.3).
7. The audit loop is on record in the project's own words: R8 "took six producer sessions and four external audit rounds, and its audit loop had no exit" (`prompts/handoff/phase7/method-return-2026-12-08.md:7`); the caps that followed (PLAN-057, 058) were set aside for R10, R11, R12 and R14 within eight days, 2026-12-08 to 2026-12-16 (PLAN-082, 088, 095 to 097, 107).
8. The guide's rule budget shows no use: 67 Critical Rules at adoption and at `4f7384f`, no lint rule after L11 (2026-11-16), contract rules 58 in its first version (`d7740b5`, 18,497 bytes) and 62 at `4f7384f` (28,970 bytes); PLAN-101 writes the lessons of one step (R12) into the contract and the audit template, in eleven clauses, the pattern that guide line 05:56 calls a problem to fix.
9. The four binding files grew from 31,236 bytes at adoption to 84,693 at `aa77d9e` (2026-11-27) and 94,199 at `4f7384f`; that is more than the guide's own README and chapters 00 to 07 (76,118 bytes).
10. A feedback path to the guide is planned but has not run: the R8r record holds "the HowTo, whose candidates are decided at R17" (`method-return-2026-12-08.md:38`), the reality check is tied to phase closure (PLAN-062), and `CURRENT-STATE.md:272` shows the guide's early-warning ratio as "not recorded".

## 7. Not established

1. The number of process rules "in force": 63 rows amend or supersede others in part, and I did not rebuild the net rule set clause by clause. Section 5.2 gives proxies only.
2. Whether a list of deviations or of "HowTo candidates" exists in the private planning repository. The R8r record points there; I did not read it (rule of this task).
3. Whether day-to-day practice matches the written rows in each PR (for example how often the one-repair right was used, or which reviews ran on each step). I checked one practice only: the next step's prompt files in the nine code-step merges.
4. Cause and effect. Nothing here shows that the added rules slowed delivery or that they prevented defects.
5. Rater error. The classes are one reader's judgment; 27 rows are mixed, and another reader could move several rows between "adds", "binds" and "fills a gap", or between process and plan.
6. What predates adoption. I compared rows dated from 2026-11-14 with the guide; I did not compare the project's process guide of May 2026 (17,225 bytes at `b64cd77`) with the guide, so some project habits kept from before adoption may not appear as rows. GitHub issues #266 and #318 (the retrospective and the method update) were not read.

## Appendix A. All 117 rows with their class

Bytes include the newline. "Content" is my short summary, not a quote. Guide references without a file name continue the file named before them in the same cell.

| Log line | Date | ID | Bytes | Class | Process sub-class | Dir | Mixed | Guide reference | Content (my summary) |
|---|---|---|---|---|---|---|---|---|---|
| 50 | 2026-11-14 | PLAN-012 | 310 | process rule | other: applies a guide rule as written | - |  | 05-keeping-the-producer-honest.md:62 | Meta-work freeze until v1.0 (guide: until the next code step merges) |
| 51 | 2026-11-14 | PLAN-017 | 1,276 | process rule | tightens or adds | + |  | 02-operating-model.md:56-62; 05:46-47 | Binds the guide; adds the day-of-dispatch gate and the re-production of Batch 2 with audits |
| 52 | 2026-11-14 | HEAP-002a | 239 | product/architecture |  |  |  |  | BUG-082 resolved |
| 53 | 2026-11-14 | PLAN-013 | 345 | product/architecture |  |  |  |  | Phase 9 upload target |
| 54 | 2026-11-14 | PLAN-014 | 308 | plan/schedule |  |  |  |  | Phase E deferred |
| 55 | 2026-11-14 | PLAN-015 | 326 | plan/schedule |  |  |  |  | v1.0 defined |
| 56 | 2026-11-14 | PLAN-016 | 237 | product/architecture |  |  |  |  | ESPHome pinned |
| 57 | 2026-11-14 | PLAN-018 | 295 | process rule | tightens or adds | + |  | new | Quality before speed; no estimate justifies skipping a check |
| 58 | 2026-11-14 | PLAN-019 | 504 | process rule | other: binds venue, model, tool or account | 0 |  | 02-operating-model.md:22 | Who codes, who reviews; no external reviewer from the coder's vendor |
| 59 | 2026-11-14 | PLAN-020 | 439 | process rule | clarifies or fills a gap | 0 |  | new | Required CI job runs on every PR |
| 60 | 2026-11-14 | PLAN-021 | 438 | process rule | tightens or adds | + |  | 04-writing-prompts.md:9-13 | Operator page per step; plan of record into Docs |
| 61 | 2026-11-14 | BOARD-002 | 430 | plan/schedule |  |  |  |  | Fleet |
| 62 | 2026-11-14 | SEC-002 | 322 | product/architecture |  |  |  |  | History routes public |
| 63 | 2026-11-14 | SEC-003 | 776 | product/architecture |  |  | yes | 04-writing-prompts.md:103 | Secret-handling policy (also a rule for agents) |
| 64 | 2026-11-16 | PLAN-022 | 1,273 | process rule | other: binds venue, model, tool or account | + |  | 06-review-verify-close.md:21 | Review runner workflow for review B |
| 65 | 2026-11-16 | PLAN-023 | 1,651 | process rule | tightens or adds | + |  | 06-review-verify-close.md:19; 02:62 | Reviews A, B, C; review C required on MEDIUM and HIGH firmware steps |
| 66 | 2026-11-16 | PLAN-024 | 895 | process rule | tightens or adds | + |  | new | Plan of record and entry pages by role |
| 67 | 2026-11-16 | PLAN-025 | 768 | process rule | other | - |  | new | Archive of Docs |
| 68 | 2026-11-16 | PLAN-026 | 727 | process rule | other: binds venue, model, tool or account | 0 |  | 02-operating-model.md:21 | Fallback coding agent |
| 69 | 2026-11-16 | PLAN-027 | 1,045 | process rule | relaxes a guide rule | - |  | 06-review-verify-close.md:23 | Agent starts the inline round itself; stop rules and recoveries decided in advance |
| 70 | 2026-11-16 | PLAN-028 | 578 | process rule | clarifies or fills a gap | - |  | new | CI fast path for documentation PRs |
| 71 | 2026-11-16 | PLAN-029 | 793 | process rule | clarifies or fills a gap | 0 |  | 04-writing-prompts.md:116 | Instruction files: one source, under 200 lines |
| 72 | 2026-11-16 | PLAN-030 | 1,303 | process rule | tightens or adds | + |  | 02-operating-model.md:19-20 | Conditions for a planning session; gate record names model and tool |
| 73 | 2026-11-16 | PLAN-031 | 898 | process rule | tightens or adds | + | yes | 04-writing-prompts.md:9-13 | Check file with SHA-256; agent types no check; more CI checks |
| 74 | 2026-11-16 | PLAN-032 | 672 | process rule | relaxes a guide rule | - |  | 02-operating-model.md:62 | Step goes on without Copilot's review |
| 75 | 2026-11-16 | PLAN-033 | 595 | process rule | clarifies or fills a gap | 0 |  | new | Builder and rehearsal script of each step stay outside the repository |
| 76 | 2026-11-17 | PLAN-034 | 1,162 | process rule | tightens or adds | + | yes | new | Green workflow run on main at most 7 days old before dispatch; runner pin |
| 77 | 2026-11-17 | PLAN-035 | 796 | process rule | tightens or adds | + |  | 03-state-and-continuity.md:7 | Planning notes, bundles and gate records in a private planning repository |
| 78 | 2026-11-18 | PLAN-036 | 1,843 | process rule | other: binds venue, model, tool or account | 0 |  | 06-review-verify-close.md:21 | Runner settings; review C optional on steps without firmware |
| 79 | 2026-11-18 | PLAN-037 | 1,444 | process rule | tightens or adds | + |  | 05-keeping-the-producer-honest.md:47 | Auditors by tier; audit file; severity scale; dispatch needs no confirmed HIGH; re-audit |
| 80 | 2026-11-21 | PLAN-038 | 1,469 | process rule | tightens or adds | + |  | 05-keeping-the-producer-honest.md:58; 04:9-13 | Producer contract; supplied files with SHA-256; review file replaces the two-step prompt |
| 81 | 2026-11-21 | PLAN-039 | 664 | process rule | other: binds venue, model, tool or account | 0 |  | new | Gemini style guide copies four parts of AGENTS.md |
| 82 | 2026-11-21 | PLAN-040 | 957 | process rule | tightens or adds | + |  | 05-keeping-the-producer-honest.md:47 | Internal sub-agent audit rounds before each external audit |
| 83 | 2026-11-21 | PLAN-041 | 529 | process rule | other: binds venue, model, tool or account | 0 |  | 05-keeping-the-producer-honest.md:47 | Auditor model change; model lifecycle check each session |
| 84 | 2026-11-21 | PLAN-042 | 1,971 | process rule | clarifies or fills a gap | + | yes | 05-keeping-the-producer-honest.md:46; 05:72 | Compile before dispatch at every tier; escaped-defect metric defined |
| 85 | 2026-11-21 | PLAN-043 | 3,030 | process rule | tightens or adds | + | yes | 05-keeping-the-producer-honest.md:47; 05:71 | Internal round at every tier, LOW included; setup file with hash; blocks inline and body |
| 86 | 2026-11-22 | PLAN-044 | 2,582 | process rule | relaxes a guide rule | 0 | yes | 05-keeping-the-producer-honest.md:42; 03:64 | Batch 2 produced rolling, each bundle after the step before it merges |
| 87 | 2026-11-22 | PLAN-045 | 4,014 | process rule | relaxes a guide rule | 0 | yes | 04-writing-prompts.md:64; 02:22 | One repair of a checkpoint that fails on the agent's own edit; inline round waits for two reviewers |
| 88 | 2026-11-24 | PLAN-046 | 5,163 | process rule | other: binds venue, model, tool or account | + | yes | 06-review-verify-close.md:13-17 | Review B venue; body final block; R6 scope |
| 89 | 2026-11-25 | PLAN-047 | 4,921 | process rule | tightens or adds | + | yes | 05-keeping-the-producer-honest.md:47 | Auditor venues; header table on every report; reviewb block; public-data rule |
| 90 | 2026-11-25 | PLAN-048 | 1,853 | process rule | other: limits a project-added check or loop | - |  | new | At most three internal rounds per planning session |
| 91 | 2026-11-27 | PLAN-049 | 9,733 | process rule | tightens or adds | + | yes | new | No at-mention of a bot; reviews outside the build host; R8's audit rounds and design |
| 92 | 2026-12-08 | PLAN-050 | 565 | plan/schedule |  |  |  |  | WROOM retired |
| 93 | 2026-12-08 | PLAN-051 | 247 | plan/schedule |  |  |  |  | Board retirement policy |
| 94 | 2026-12-08 | PLAN-052 | 308 | process rule | other: limits a project-added check or loop | - |  | 06-review-verify-close.md:50 | No standing 24-hour wait |
| 95 | 2026-12-08 | PLAN-053 | 275 | plan/schedule |  |  |  |  | Coverage gap recorded |
| 96 | 2026-12-08 | PLAN-054 | 261 | plan/schedule |  |  |  |  | R18a scope |
| 97 | 2026-12-08 | PLAN-055 | 229 | process rule | other: applies a guide rule as written | + |  | 04-writing-prompts.md:113 | gh login is a fine-grained token for the product repository |
| 98 | 2026-12-08 | SEC-004 | 477 | product/architecture |  |  |  |  | Per-board secrets |
| 99 | 2026-12-08 | PLAN-056 | 220 | process rule | other | 0 |  | 05-keeping-the-producer-honest.md:62 | One return PR as an exception to the freeze |
| 100 | 2026-12-08 | PLAN-057 | 322 | process rule | other: limits a project-added check or loop | - |  | 05-keeping-the-producer-honest.md:9 | Budget: 2 or 3 producer sessions, 3 internal rounds and 1 external round each |
| 101 | 2026-12-08 | PLAN-058 | 415 | process rule | other: limits a project-added check or loop | - |  | new | End of budget: fix or cut a confirmed HIGH, route the rest, narrow or split |
| 102 | 2026-12-08 | PLAN-059 | 257 | process rule | tightens or adds | + |  | new | First internal round on blind inputs with independently derived expected results |
| 103 | 2026-12-08 | PLAN-060 | 262 | process rule | tightens or adds | + |  | new | Shipped-package check before dispatch |
| 104 | 2026-12-08 | PLAN-061 | 273 | process rule | tightens or adds | + |  | 05-keeping-the-producer-honest.md:68-73 | Per-step metric line with six more fields |
| 105 | 2026-12-08 | PLAN-062 | 260 | process rule | other: limits a project-added check or loop | - |  | 06-review-verify-close.md:54-62 | Reality check at phase closure, at most twice in 12 months |
| 106 | 2026-12-08 | PLAN-063 | 275 | process rule | tightens or adds | + |  | 02-operating-model.md:105 | One-page design for a HIGH bundle, approved before the bundle is written |
| 107 | 2026-12-08 | PLAN-064 | 288 | process rule | other: binds venue, model, tool or account | 0 |  | new | Planning venue |
| 108 | 2026-12-08 | PLAN-065 | 322 | process rule | other: binds venue, model, tool or account | + |  | new | Gemini audit gets two staged files, hash-checked |
| 109 | 2026-12-08 | PLAN-066 | 260 | process rule | relaxes a guide rule | 0 |  | 05-keeping-the-producer-honest.md:42; 03:64 | Batches 3 and 4 produced rolling |
| 110 | 2026-12-09 | PLAN-067 | 702 | product/architecture |  |  |  |  | R11 design option D |
| 111 | 2026-12-09 | PLAN-068 | 704 | product/architecture |  |  | yes |  | R10 design |
| 112 | 2026-12-09 | PLAN-069 | 246 | plan/schedule |  |  |  |  | .170 leaves the LAN before any Internet route |
| 113 | 2026-12-09 | PLAN-070 | 432 | process rule | other: binds venue, model, tool or account | 0 |  | new | Review B in the agy CLI, trial |
| 114 | 2026-12-09 | PLAN-071 | 358 | process rule | other: limits a project-added check or loop | - |  | new | Restart check row skipped until 2027-09 |
| 115 | 2026-12-09 | PLAN-072 | 291 | process rule | tightens or adds | + |  | 06-review-verify-close.md:13-17 | Codex review rules and one Codex review of the final head |
| 116 | 2026-12-10 | PLAN-073 | 287 | process rule | tightens or adds | + |  | new | AGENTS.md section Code Review Rules |
| 117 | 2026-12-10 | PLAN-074 | 510 | process rule | tightens or adds | + |  | 06-review-verify-close.md:13-17 | One Codex review request after review B |
| 118 | 2026-12-10 | PLAN-075 | 609 | product/architecture |  |  |  |  | Rule 40 allows a read-only streamed read in a handler |
| 119 | 2026-12-10 | PLAN-076 | 883 | process rule | other: binds venue, model, tool or account | + |  | new | Reviews A and B in the agy CLI under a restricted user |
| 120 | 2026-12-10 | PLAN-077 | 562 | plan/schedule |  |  |  |  | .184 leaves if its image is above 90 % |
| 121 | 2026-12-11 | PLAN-078 | 1,032 | process rule | tightens or adds | + |  | new | Codex request only through a block of the check file; cause of the PR #247 push corrected |
| 122 | 2026-12-11 | PLAN-079 | 776 | plan/schedule |  |  | yes | 05-keeping-the-producer-honest.md:54-58 | R15 split; mapping of the 67 Critical Rules may slip past v1.0 |
| 123 | 2026-12-11 | PLAN-080 | 1,069 | process rule | other: binds venue, model, tool or account | + |  | 05-keeping-the-producer-honest.md:47 | Gemini audit at effort Extra under its own user |
| 124 | 2026-12-11 | PLAN-081 | 968 | process rule | other: binds venue, model, tool or account | + |  | new | Transport script for reviews A and B |
| 125 | 2026-12-11 | PLAN-082 | 794 | process rule | other: one-step exception to a project cap | + |  | new | R10's gate may change fixed texts after the budget |
| 126 | 2026-12-11 | PLAN-083 | 1,119 | process rule | other | - | yes | new | AGENTS.md trimmed; R15's reviews |
| 127 | 2026-12-11 | PLAN-084 | 786 | process rule | other: binds venue, model, tool or account | 0 |  | new | Backup venue for review A |
| 128 | 2026-12-11 | PLAN-085 | 458 | process rule | other: binds venue, model, tool or account | 0 |  | new | Claude's automatic review off |
| 129 | 2026-12-11 | PLAN-086 | 856 | process rule | other: binds venue, model, tool or account | + |  | new | Staged GitHub data file for reviews A and B |
| 130 | 2026-12-12 | PLAN-087 | 4,243 | product/architecture |  |  | yes |  | R11 design filled in |
| 131 | 2026-12-12 | PLAN-088 | 481 | process rule | other: one-step exception to a project cap | + |  | new | R11 may use a fourth and a fifth producer session |
| 132 | 2026-12-12 | PLAN-089 | 2,322 | product/architecture |  |  | yes |  | R11 narrowed |
| 133 | 2026-12-12 | PLAN-090 | 398 | process rule | clarifies or fills a gap | 0 |  | 02-operating-model.md:23 | Planning session edits issues and milestones |
| 134 | 2026-12-12 | PLAN-091 | 504 | process rule | other: limits a project-added check or loop | - |  | 05-keeping-the-producer-honest.md:47 | R11's narrowed HIGH bundle gets no external audit; stopping rule |
| 135 | 2026-12-14 | PLAN-092 | 1,545 | product/architecture |  |  | yes |  | R12 design |
| 136 | 2026-12-14 | PLAN-093 | 595 | process rule | other: binds venue, model, tool or account | 0 |  | new | Review A venue by tier |
| 137 | 2026-12-14 | PLAN-094 | 681 | process rule | tightens or adds | + |  | new | Backups carry their date |
| 138 | 2026-12-14 | PLAN-095 | 1,329 | product/architecture |  |  | yes |  | R12 after its external round |
| 139 | 2026-12-14 | PLAN-096 | 792 | product/architecture |  |  | yes |  | R12 keeps Rule 40; third producer session |
| 140 | 2026-12-15 | PLAN-097 | 833 | product/architecture |  |  | yes |  | R12 amendment 1; fourth producer session |
| 141 | 2026-12-15 | PLAN-098 | 816 | plan/schedule |  |  | yes |  | Routing before R13; how planning sessions are counted |
| 142 | 2026-12-15 | PLAN-099 | 1,361 | product/architecture |  |  | yes |  | R14 split and design |
| 143 | 2026-12-15 | PLAN-100 | 1,334 | product/architecture |  |  |  |  | R17 design approved |
| 144 | 2026-12-15 | PLAN-101 | 1,108 | process rule | tightens or adds | + |  | 05-keeping-the-producer-honest.md:56 | Contract and audit template take eleven lessons of R12 |
| 145 | 2026-12-15 | PLAN-102 | 659 | process rule | other: binds venue, model, tool or account | 0 |  | new | Review A venues; no backup, review A waits |
| 146 | 2026-12-15 | PLAN-103 | 556 | product/architecture |  |  |  |  | R14 file format |
| 147 | 2026-12-15 | PLAN-104 | 1,370 | product/architecture |  |  |  |  | R14 import limits |
| 148 | 2026-12-16 | PLAN-105 | 2,742 | product/architecture |  |  | yes |  | R14 after the audit |
| 149 | 2026-12-16 | PLAN-106 | 481 | process rule | relaxes a guide rule | 0 |  | 02-operating-model.md:59 | A MEDIUM step may supply finished code of a vendor override |
| 150 | 2026-12-16 | PLAN-107 | 783 | process rule | other: one-step exception to a project cap | + |  | new | R14's gate may change fixed texts after the budget |
| 151 | 2026-12-16 | PLAN-108 | 1,017 | process rule | tightens or adds | + |  | new | Logic of the check block dev after |
| 152 | 2026-12-16 | PLAN-109 | 1,061 | process rule | other: binds venue, model, tool or account | 0 |  | new | Permission settings of the review user |
| 153 | 2026-12-16 | PLAN-110 | 420 | process rule | other: binds venue, model, tool or account | - |  | new | Transport script posts the review comment after y |
| 154 | 2026-12-17 | PLAN-111 | 1,066 | plan/schedule |  |  | yes |  | R14's close; corrected record |
| 155 | 2026-12-17 | PLAN-112 | 1,306 | plan/schedule |  |  | yes |  | R14b design and its reviews |
| 156 | 2026-12-17 | PLAN-113 | 1,029 | product/architecture |  |  | yes |  | .191 has no old engine |
| 157 | 2026-12-17 | PLAN-114 | 881 | product/architecture |  |  |  |  | Import refuses points ahead of the clock |
| 158 | 2026-12-17 | PLAN-115 | 601 | product/architecture |  |  |  |  | Tolerance 0.005 |
| 159 | 2026-12-17 | PLAN-116 | 490 | product/architecture |  |  |  |  | Known departure from Rule 40 on main |
| 160 | 2026-12-17 | PLAN-117 | 583 | product/architecture |  |  |  |  | Ping unknown, not 0 % |
| 161 | 2026-12-17 | PLAN-118 | 1,118 | plan/schedule |  |  |  |  | Work after v1.0 |
| 162 | 2026-12-18 | PLAN-119 | 2,889 | plan/schedule |  |  | yes |  | R16 scope and design |
| 163 | 2026-12-18 | PLAN-120 | 2,022 | plan/schedule |  |  |  |  | R16's boards |
| 164 | 2026-12-18 | PLAN-121 | 1,368 | plan/schedule |  |  |  |  | Independent audit of main routed |
| 165 | 2026-12-21 | PLAN-122 | 2,072 | product/architecture |  |  | yes |  | R16b design |
| 166 | 2026-12-21 | PLAN-123 | 1,279 | process rule | tightens or adds | + |  | 05-keeping-the-producer-honest.md:68-73 | Producer KPIs; agent retrospective comment |

## Appendix B. Commands used (all read-only)

- Row extraction and counts: `python3 /tmp/claude-0/s/983388445139/scratchpad/wf3/adopter/stats.py /home/user/ESP32-GW-multi-sensor/Docs/decisions/decision-log.md` with `cls.tsv` in the same folder (the classification, one line per row).
- Sizes: `git show <commit>:<path> | wc -c` and `| wc -l` for `b64cd77` (`8062726^`), `8062726`, `aa77d9e`, `4f7384f`.
- Commit nearest 2026-12-01: `git rev-list -1 --first-parent --before='2026-12-01T23:59:59-08:00' 4f7384f` gives `aa77d9e`.
- Rules and ids: `grep -cE '^[0-9]+\. '` on the contract; `grep -oE '\bL[0-9]+\b' | sort -u` on `scripts/lint-prompts.sh`; `grep -o 'PLAN-[0-9]*' | sort -u | wc -l` on the two guides; table rows under "## Critical Rules" of `prompts/prompt-index-and-workflow.md`.
- Guide references: `grep -oE 'HowTo(-LLM-Assisted-Workflow-v2| v2)? §[0-9.]+'` on the five files; `git grep -l 'HowTo' 4f7384f`.
- Next-step files: `git show --name-only --format= <merge> -- prompts/ | grep -E 'v7\.7\.[0-9]\.[0-9]' | grep -v <own version>` for the nine code-step merges: no output for any of them.
