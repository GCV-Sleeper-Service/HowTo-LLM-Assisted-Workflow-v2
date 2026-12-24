# Audit of HowTo-LLM-Assisted-Workflow-v2: pitfalls and reasoning shackles

Audited: `main` at `450c446` (v2.3.1, 2026-09-24), all 28 files read in full. Nothing in the guide was changed. Date of audit: 2026-12-23.

## How to read this document

References are `file:line`. `R` = README, `00`..`07` = chapters, `CL` = CHANGELOG, `EX` = examples/esp32-gateway/README.md, `T-agent`, `T-setup`, `T-handoff`, `T-audit`, `T-state`, `T-assume`, `T-lint` (lint-rules-starter.md), `T-readme` = files in `templates/`.

Each finding carries its basis:

- **[V]** verified by a command I ran (probe, test, grep, measurement).
- **[T]** both sides read in the text at the lines cited.
- **[I]** my inference from verified text. Treat as a hypothesis.

Severity: **High** = changes what an agent does, or lets a failed check pass. **Medium** = costs operator time or makes a number uncomputable. **Low** = wording.

## Short answer

1. Yes, the guide contradicts itself in ways that matter downstream. I found 14 contradictions (7 High), plus undefined terms, numbers that do not reconcile, and 7 defects in the shipped tooling.
2. One pattern explains most of them. The guide's thesis is "mechanical gates, not prose" (05:9, R:50). Its three mandatory rules (R:14) and most of its binding rules are still enforced by prose, and much of the evidence is written by the party being checked.
3. Several central v2 prescriptions are remedies proposed after a failure. The text does not report them in use (section 5).
4. What holds up: the test suite passes 31 of 31 as CL:9 claims [V]; all 58 relative links and anchors resolve [V, my own checker]; the templates pass the guide's own linter [V]; `scope-gate.py` itself failed closed in every probe [V]; estimates are labelled as estimates in several places.

## 1. Contradictions that cause problems downstream

| ID | Sev | Contradiction | Where | Consequence |
| --- | --- | --- | --- | --- |
| C1 | High | AI output is untrusted and needs a check defined in advance, yet the evidence, the audit, its verdict and the scores are written by the coding agent about its own work. The producer's self-report is banned for the same reason. | R:26 vs 04:101, 06:48, 06:33-38, T-audit:7; ban at 05:47 | An agent that skips or explains away a check can still post a passing PR body. Reviewers compare agent-posted outputs (T-setup:38). The "feedback loop" (06:40) measures the agent's narrative. [T] |
| C2 | High | A checkpoint tests the prompt's assumptions and is never fixed by the agent. The template places checkpoints after the agent's own edits, where they test the agent's work. | 04:64 vs T-agent:84-90, EX:7-16; KPI at 06:40 | One missed occurrence in the agent's own edit means a full stop for the operator, or a silent fix that breaks the rule. "Checkpoint saves" mixes prompt errors with agent errors. With intent-style prompts the expected count predicts code not yet written. [T] |
| C3 | High | "A comment cannot fail" (04:66), yet the template's pre-implementation gate and second PRE-PR check are comments. | 04:66 vs T-agent:46-53, 107-108; CL:15 says "checkpoints are executable" | The gate that guards against stale facts passes mechanically on a mismatch: exit 0 with a wrong version. [V, probe 7] |
| C4 | High | Prompts for a whole phase are produced in one session, yet every value must be extracted live at production time. | 01:48 vs 04:84, 05:42 | Values for step N+1 (version, symbols, counts) depend on step N's merge and cannot be live at production time. The repair path has the coding agent edit the next prompt and handoff (02:11, 03:64) without producer gates, against role separation (02:20-25). "Batch" is never defined. [T, I] |
| C5 | High | Artifact ownership is stated twice with different owners, and the bundle's route to `main` is not stated. | Handoff: 04:13 vs 03:64, T-handoff:3. Assumption audit: 02:19, 02:105 vs T-assume:3. Per-batch metrics in a per-PR file: 05:68 vs T-audit:1, 35 | Two sessions can each assume the other wrote the file. No text says in which PR a bundle lands [V, grep]. 03:88 reports this exact loss: eight prompt fixes "produced and never committed". |
| C6 | High | The consolidated audit must be in the branch for review, yet it is completed after the last review. Evidence is posted before review in the templates and after review fixes in the flowchart. | 06:33 vs T-setup:43, EX:42; 06:17. Flowchart 02:38-41 vs T-setup:19, 36, 42 | Reviewer check 8 cannot pass as written. Nothing requires the scope gate, checkpoints or evidence to be rerun after review fixes change the head, so evidence can describe code that is no longer the PR. [T] |
| C7 | High | The agent prompt says the process guide overrides it. The agent must execute the prompt literally, must not need any other document, and does not read the method layer. | T-agent:7 vs 04:107, T-agent:14, 03:17, 04:116 | The agent cannot detect a conflict with a document it has not read. 05:48 describes a different thing: which of two methodology documents the producer follows. [T] |
| C8 | Med | The producer "produces prompts, never code", yet prescriptive prompts contain finished code that the producer compiles. Coding is given to a mid-tier model because "the prompt does the reasoning", yet low and medium tiers use intent style where the agent designs the code. | 02:20 vs 04:91, 05:46. 01:47 vs 04:93, 02:58-59 | The model-tier advice rests on a premise that v2 removed for two of three tiers. [T] |
| C9 | Med | Lint "owns every rule it can express" and three lint rules are mandated up front. Elsewhere a lint rule is added only after a recurrence. Prose rules must fall, yet every linted rule keeps a line and closure adds rules each phase. | 05:9, 03:68, 04:76, 05:45 vs T-lint:3, 34, 00:22. 05:56 vs 05:54, 06:58-59 | No retirement step exists, so the rule count can only grow. The stated success measure (05:56) cannot be met under 05:54. [T] |
| C10 | Med | The producer reads the whole method layer (~15 K tokens) each session, yet the producer contract is ~150 lines with the rest opened on demand. | 03:17, 03:23 vs 05:58 | The contract is the central artifact of chapter 5 and has no template [V, ls]. |
| C11 | Low | "No third option" for recommendations, yet two templates offer "rejected". | 03:49, 06:62, T-state:49 vs T-audit:45, T-assume:27 | [T] |
| C12 | Med | A small change has two prescriptions: one review and no bundle, or low tier with bundle, lint and the fixed five reviewers. "Verification effort must be tiered by risk", yet the reviewer count never varies and the tier table's Reviewers column is identical in every row. | 00:3 vs 02:58, 02:62. R:52 vs 02:62. Audit in every PR (02:11) vs non-trivial only (06:33) | No rule says which path a small change in a full-method project takes. [T] |
| C13 | Med | Measured behaviour is a separate question, "not a ranking to apply", and is also rank 2 of the list. The restart protocol ranks plans against state. The worked example cites two sources that have no rank. | 02:70 vs 02:73; 03:84, restart-checklist:22; 02:84 | A session must first classify the question; the text gives two orders (02:72-80, 02:95) and one sentence against ranking. [T] |
| C14 | Low | Instructions come from "two places only", yet the method itself uses three more operator channels: setup block A, the one-line review instruction, the decision after a stop. | 04:116 vs T-setup:5-22, 26, T-agent:151 | The source project's own `AGENTS.md` now adds "its setup block" to this rule. [V] |

## 2. Undefined or overloaded terms

| Term | Problem | Where |
| --- | --- | --- |
| batch, bundle, step, session, round | "Batch" is used 11 times in the chapters and README and never defined. Metrics are per batch, audits per PR, prompts per step. [V] | 05:13, 05:42, 05:68 |
| fix cycle | "Review rounds after the first PR" in one place, "fix-cycle PRs" in another. | R:63 vs 05:71 |
| verification-to-production ratio | Three wordings. None says whether the five code reviews count. If they do, the default pipeline exceeds the 2:1 target by construction. [I] | 02:64, 06:75, 07:36 |
| Last verified "more than one step old" | A date compared with a step count. The agent template bumps the date in every PR, so the trigger cannot fire in normal flow. | 03:48, 07:38, T-agent:94 |
| audit | Five meanings: planning assumption audit, pre-batch assumption audit, producer audit before dispatch, consolidated audit of a PR, methodology audit. | 02:105, T-assume:1, 05:47, 06:33, 05:15 |
| process guide, critical rules list, session log, lessons, errata, producer contract, `AGENTS.md` | Referenced as required. No definition and no template. 01:78 says "see templates in this repo" for `AGENTS.md` and CI path filtering; neither exists. [V] | 04:28, T-agent:7, 01:78, T-readme:19 |
| auditor | A role with model-family requirements that is absent from the roles table. | 05:47 vs 02:17-23 |
| verdict FAIL | "≥1 high finding" does not say unresolved, while the same table offers "fixed here". | T-audit:7, 13 |
| statement weight | "Marked as such" for opinion, yet no sentence in the guide is marked. [V, grep] | R:14 |

## 3. Numbers that do not reconcile

| Numbers | Where |
| --- | --- |
| Failures began at ~800 lines, the split threshold is ~2,000, a 2,300-line file is still edited. The threshold sits 2.5 times above the observed failure point, against "act before agents start failing". | 01:29, 01:31, 01:34, R:65 |
| Bundle is 10-20 K tokens, yet agent execution (state file plus bundle) is budgeted at 10-15 K. Reviewers read the bundle per the table and not per the budget line. | 03:18 vs 03:24-25 |
| A 30 KB prompt "leaves little room". At about 4 bytes per token (rule of thumb, my estimate) that is 7-8 K tokens, inside the guide's own bundle budget. Sizes mix KB and tokens. | 01:37, 07:16, 03:18 |
| KPI row "Wall-clock per step" has the target "≤3 h operator time". Cadence elsewhere is 1.4 calendar days per step. | 06:72, 01:43 |
| "Seven chapters" (eight listed). "Six LLM platforms in five roles" (five vendors named; one of the five roles is the human). "7 rules" under a row labelled "defect classes" (six classes; L7 is a variant of L1). | R:11, R:34-41, R:7, R:70, R:66, T-lint:17 |
| State file records "main at SHA" inside the PR that creates the next main commit. The field cannot be correct when written. | T-state:10, T-handoff:10 |

## 4. Defects in the shipped tooling (verified by probe [V] unless marked)

| ID | Finding |
| --- | --- |
| T1 | The linter does not catch "see the previous prompt", the phrase 03:68 says a lint rule should catch. It also misses "see v7.7.1.2 prompt." at a sentence end and "see the v7.7.1.2 prompt". |
| T2 | L1 is case-sensitive: "Post-merge deliverables", as R:66 and 04:33 spell it, passes. L7 ("any spelling", T-lint:17) is not in the starter. |
| T3 | An audit that quotes a linted phrase verbatim fails lint. The audit template asks for verbatim quotes (T-audit:11) and the audit lives under `prompts/` (T-readme:11), which the linter covers (T-lint:3). |
| T4 | The scope gate reads an allowed list that the agent writes into `.git` (T-agent:58). An agent that edits an extra file and lists it gets PASS. The list is not committed, and the gate prints counts only. |
| T5 | The scope gate matches exact paths only. A directory or glob entry does not match, so every new file, including a new test, must be predicted by the producer. |
| T6 | The scope gate passes when a required deliverable (state file) was not updated. No mechanical check covers in-PR deliverables, the rule 02:11-13 calls the merge gate. |
| T7 | `tests/run-tests.sh` hard-codes `templates/` paths and the starter's placeholder patterns (lines 6-7, 55-56), while T-readme:3 and :15 tell adopters to run it on their checkout and to adapt the patterns. [T] |

## 5. Evidence status of the central prescriptions

R:7 says every rule was taken from a real project, and 05:38 is headed "The gates that work". The rules are derived from real incidents. The text does not show these in use:

| Prescription | What the text says |
| --- | --- |
| Risk tiers for producer audits | "The source project learned this by not having it" (02:64) |
| Intent-and-acceptance style, the default for low and medium tiers | "Trial the second style on one low-risk step ... let the data decide" (04:95) |
| Compile before dispatch | Not done at the time (07:26, EX:38). No later observation. |
| Process-level guardrails | "Still open when development was paused" (05:15) |
| Rule budget, 150-line contract, freeze rule, ratio KPI | Stated as rules. No observation. |
| Linter | In use; "the sample is small" (05:36). Because CI lint blocks the PR, the absence of a linted pattern in merged prompts is true by construction; the text does not say whether the linter fired. [I] |
| Five reviewers, never trimmed | "An estimate, not a measured detection rate" (01:52), yet the rule is categorical (02:62) |
| Results table | Does not say which method version produced the figures. R:47 says the v1 method "broke on the next feature phase". |

## 6. Reasoning shackles

Framings that fix how a session or an operator reasons, and keep doing so after the premise has changed.

1. **Literal executor at every tier.** The preamble (T-agent:14) and 02:21 allow two moves, obey or stop, while low and medium tiers ask the agent to design code (04:93).
2. **Stop is the only safe move.** Stop on doubt, mismatch, scope and context; only the operator overrides (02:23). Each stop spends the resource the guide calls scarcest (01:45). The only self-repair lane is a failing unit test.
3. **Source-project numbers as targets.** The KPI "Target" column (06:70-75), 6-12 steps, five reviewers, 2,000 lines, 150 lines, 2:1, ±40 %, ×1.6. R:14 calls them defaults to adapt; the tables do not mark them.
4. **Capability claims built into structure.** "Agents reliably do not" (01:14-21) reflects one project in 2026 and drives roles, model tiers and file limits. No rule re-tests the claims when models change; 06:61 only records "behavior change noticed".
5. **Ranking as verdict.** A nine-level list invites "level N wins" ("settles ... in ten seconds", 02:84), against 02:70.
6. **A cause named without a test.** "Context windows decide your file sizes" (01:27). The observation is rising fix cycles above ~800 lines, which is far below any context window, and 01:34 says the failure does not look like a context error. The remedy may be right; the cause is not shown. This is the guide's own pitfall 1. [I]
7. **Fix by addition.** Incidents and review rounds each add a table, field, gate or KPI. Closure requires additions (06:58-59). See section 7.
8. **Pattern equals rule.** "No linted defect class came back" (05:36) counts strings. 05:54 admits that a body sentence with the same defect passes.
9. **Self-certification.** See C1.
10. **Overloaded vocabulary.** "Audit" appears 86 times across the guide's markdown files, with five meanings; gate, checkpoint, check and verification overlap. The reader has to infer which is meant.

## 7. Where the problems come from

- **Patching by addition across review rounds.** Measured with `wc -w` per commit [V]: chapters and README went from 8,357 words (first full upload, 2026-09-18) to 12,469 (v2.3.1, 2026-09-24), +49 %. Templates, tests and examples went from 3,296 to 6,297, +91 %. Files went from 19 to 28. Three review rounds landed on one day (CL:3-31). Several contradictions sit exactly where a patch met older text: C3, C6, C9, C10, C13.
- **The same content kept in two or three places.** The "verbatim" review instruction differs between 06:25 and T-setup:26. The checkpoint-failure comment has three versions (04:53-59, T-agent:143-151, EX:23-27). PR sections, state-file sections, handoff sections and the five planning questions are each stated in a chapter and again in a template. This is the liability 04:78 describes, applied to the guide.
- **v1 premises kept after v2 changed them.** C8 and shackle 1.
- **One project and one operator, written in categorical language.** R:85 says so; the chapters do not carry the caveat.
- **The guide is not subject to its own method.** It has no acceptance criteria and no check besides the two scripts. Broken links were fixed in two separate releases (CL:19, CL:37) and no link check was added, against 00:22. v2.2 announced template fixes that were not in the commit (CL:13, CL:25), which is pitfall 9.

## 8. Adoption signal from the source project (sizes only)

Measured on `ESP32-GW-multi-sensor` `main` at `4f7384f` (2026-12-21) [V]. I measured sizes and did not read the content or investigate causes.

| Guide's budget | Measured |
| --- | --- |
| State file ~2 K tokens (03:15), "about 8 KB" (EX:54) | 7,943 bytes at `b64cd77`, as the guide says. 69,750 bytes now: 8.8 times larger. |
| Decision log: one line, one sentence, "nothing else" (03:72) | 170 lines, 128,003 bytes. Median line 431 characters, longest 9,732. |
| Prompts over ~20 KB are a warning sign (07:16) | The last five agent prompts are 115,699 to 306,737 bytes. Each step also has a `checks.sh` of 119,340 to 270,945 bytes. |
| Producer contract ~150 lines (05:58) | `development-process-guide.md` is 399 lines, `planner-start-here.md` 134. I did not establish which one the project treats as the contract. |
| 7 lint rules (R:66) | Rule ids L1 to L11 in `scripts/lint-prompts.sh`. |

Reading [I]: every size limit in the guide is a prose rule with no check in the templates, and on the project that follows the guide the sizes did not hold. That matches the guide's own claim at 05:34.

## 9. Limits of this audit

- I read `main` only and no branches. `Planning-Workflow` was not read.
- I did not verify the guide's historical claims about the source project (incident counts, percentages, cadence).
- The anchor check approximates GitHub's slug rules.
- Token figures derived from bytes use about 4 bytes per token, a rule of thumb.
- Whether a contradiction causes divergent agent behaviour in practice is untested. Document 2 proposes the test.
