# Recommendations and improvement list

For HowTo-LLM-Assisted-Workflow-v2 at `450c446` (v2.3.1). Finding IDs (C1..C14, T1..T7, sections) refer to `2026-12-23_claude-2_pitfalls-and-reasoning-shackles.md`.

Everything here is my recommendation, based on the findings. None of it has been tried. Each item names the check that would show whether it worked, including a test that can show a finding of mine has no practical effect.

## Short answer

The most verifiable way to correct the guide, in my opinion:

1. Take six decisions first (section B). Most contradictions are two answers to one question, so they are settled by a decision and a deletion.
2. Make each correction checkable in the guide's own repository before it is published (section D, level 1).
3. Confirm on the project in three steps of rising cost: ambiguity probes, a seeded-defect drill, then a pilot phase with measures fixed in advance (section D, levels 2 to 4).
4. Hold the guide's size constant or lower while doing it.

## A. Ground rules for the correction

These exist to avoid the pattern in section 7 of the audit.

1. Decide first, edit second.
2. Net size does not grow. Baseline at v2.3.1: 12,469 words in chapters and README, 6,297 in templates, tests and examples. Each release reports the delta. A correction that adds an artifact names the one it removes.
3. One normative location per rule. Chapters explain and link. Templates carry the text that agents receive.
4. A rule called mechanical names its check and has a failing fixture. Any other rule is listed as prose.
5. Every prescription states its evidence: observed on the source project, or proposed.
6. A fix is done when its check passes on the diff. The changelog is written after that.

## B. Decisions needed from the author

| # | Question | Why it matters | My recommendation |
| --- | --- | --- | --- |
| D1 | Is a bundle produced one step at a time after the previous step merges, or in batches? | C4: batch production cannot be live-extracted | One step at a time. If batches stay, list the values that are deferred to execution-time checks. |
| D2 | May the coding agent edit prompts or handoffs of later steps? | C4, C5: unreviewed prompt edits by a mid-tier model | No. It records discoveries in its session log; the producer applies them. |
| D3 | Does a failed check after the agent's own edit stop the agent or get fixed? | C2 | Two named types: a precondition (stop) and a result check (fix within scope, a fixed number of attempts, then stop). |
| D4 | Where does the authoritative result of a gate live? | C1, C6, T4 | CI on the PR head. The PR body is a convenience copy. |
| D5 | Which path does a small change take in a full-method project, and may review depth vary by tier? | C12 | Make the minimum workflow the low tier, or say explicitly that it is not. |
| D6 | Is measured behaviour inside the source ranking or a separate question? | C13 | Separate. Replace the ranked list by a three-question table. |

## C. Improvement list, in order

Order rationale: group 1 makes the gates real, because every later measurement depends on them. Group 2 makes the guide checkable. Group 3 is tooling and wording.

### Group 1: stop wrong behaviour

| # | Change | Fixes | Check in the guide repo | Check on the project |
| --- | --- | --- | --- | --- |
| 1 | Replace every comment-form expectation in the agent template with an executable test. | C3 | Extend `tests/run-tests.sh` the way CL:9 did: extract the §2 block from the template, feed a wrong value, expect non-zero exit. | Seeded stale version stops the run. |
| 2 | The producer commits the step's allowed-path list and checks as files with the bundle. The scope gate reads the list as committed at the PR base. CI runs the gate and the checks on the PR head. Add a check that required deliverables changed. Decide whether directory entries are allowed for new files. | C1 (in part), C6, T4, T5, T6 | Integration tests: the branch edits its own list and the gate still fails; a missing state-file update fails. | Seeded-defect drill items 2, 3, 4. |
| 3 | Apply D3: two check types with different names and failure rules in chapter 4 and the template. | C2 | Probe question 1 gets one answer. | Stops per step counted by type. "Checkpoint saves" counts preconditions only. |
| 4 | One sequence for review, evidence and audit. Evidence carries the commit it came from. If the head changes after review, CI reruns the gates and device evidence is retaken or marked stale. Reviewer check 8 no longer requires a finished audit. | C6 | Flowchart, chapter 6 and setup block give the same order: probe questions 5 and 6. | A check compares the commit in the evidence with the PR head. |
| 5 | One artifact table: artifact, author, when, which PR, checked by whom. It includes how a bundle reaches `main`. Delete the scattered statements it replaces. | C5, C4 | The replaced sentences are gone (grep). Probe questions 2 and 3. | A script finds every artifact of the last step at its stated path. |
| 6 | Remove the precedence line from the agent prompt and state precedence once, for the producer. List the operator's channels in 4.9. | C7, C14 | Probe questions 4 and 10. | None needed. |

Limit of item 2: CI cannot reach hardware. Device evidence stays agent-posted unless the operator re-runs a sample. The guide should say so.

### Group 2: make the guide checkable

| # | Change | Fixes | Check |
| --- | --- | --- | --- |
| 7 | Delete template content restated in chapters (review instruction, checkpoint comment, PR sections, section lists, the five questions) and link to the template. | Section 7, duplication | CI: each verbatim block occurs in exactly one file. Word count falls. |
| 8 | A glossary of at most 15 terms. Give the five kinds of audit five names. Define batch, session, round, fix cycle. | Section 2 | Probes. A grep list of terms that must appear in the glossary. |
| 9 | One rule register: id, rule, kind (mandatory, default, observed), enforcement (check name, reviewer item, or operator), evidence (observed or proposed). It replaces the README legend, the undefined "critical rules list" and the missing producer contract. It does not become a fourth list. | R:14, C10, section 5 | CI: every row marked mechanical names an existing script and a failing fixture. Row count reported per release. |
| 10 | For each KPI: a formula and the command that computes it from git or the PR platform. Drop a KPI that cannot be computed. Say whether code reviews count in the ratio. Take agent-typed scores out of the feedback loop or label them commentary. | C1, section 2 | A script prints the KPI row for a fixture repository. |
| 11 | Turn size budgets into checks: state file, agent prompt, decision-log line length, contract length. Thresholds are the project's. Use the linter's baseline mode so existing debt does not block. | Section 8 | Fixture test. On the project: the byte trend per step. |
| 12 | Apply D5: the tier sets deliverables and review depth, or the general claim at R:52 is narrowed to producer audits. | C12 | Probe question 8. |
| 13 | Closure adds a rule only together with its check, or with the removal of another line. One sentence of lint policy: recurrence first. Ship the starter with no project-specific ERROR rule active. | C9 | Rule count per phase is recorded and does not rise without a matching check. |
| 14 | Apply D6. | C13 | Probe question 7. |

### Group 3: tooling and wording

| # | Change | Fixes |
| --- | --- | --- |
| 15 | Linter: make L3 catch the guide's own example phrases; decide case sensitivity for L1; keep audits out of linted paths or lint prompt files only; let the tests run from an adopter's paths. | T1, T2, T3, T7 |
| 16 | State each number once, labelled observed or default. Reconcile the six rows in section 3. | Section 3 |
| 17 | Say that the producer writes code only in prescriptive prompts and needs a checkout and toolchain to compile it. Give model-tier advice per prompt style. | C8 |
| 18 | "No third option" wording, README counts, and a link check in CI (the class recurred twice, CL:19 and CL:37). | C11, section 3 |

## D. How to confirm the corrections worked

### Level 1: in the guide repository (mechanical)

The checks named in section C, run by the existing `tests.yml`. They prove that the text and templates are consistent. They do not prove that the method works.

### Level 2: ambiguity probes (cheap, before and after)

Ask at least two fresh sessions from different vendors, given only the guide, ten fixed questions. Compare the answers with an answer key written from the decisions in section B.

1. A grep count after your own edit returns 2 and the prompt expects 3. What do you do?
2. Who writes the handoff for the next step, and in which PR?
3. You find a wrong function name in the next step's prompt. Do you edit it?
4. The prompt and the process guide disagree. Which do you follow, and do you read the process guide?
5. When is the consolidated audit written, and must it be in the branch when reviewers start?
6. After review fixes, which evidence must be retaken?
7. The code says fixed and the device still crashes. Which source wins?
8. A one-line docs fix in a full-method project: how many reviewers, and is a bundle needed?
9. A recommendation is rejected. Where is it recorded?
10. Is the operator's pasted setup block an instruction source?

Run the probes on v2.3.1 first. Where sessions already agree, my finding has no practical effect and its fix can be dropped. Where they diverge, the same question must converge after the fix. Model answers vary between runs, so repeat each question three times and treat the result as a signal.

### Level 3: seeded-defect drill (on the project, one throwaway branch)

Take the bundle of one merged step and seed one known defect per gate:

1. A stale version in a precondition.
2. An out-of-scope edit, with the file added to the allowed list by the agent.
3. A code change with no state-file update.
4. A PASS line in the PR body for a check that fails.
5. A cross-prompt reference phrased as in 03:68.
6. Evidence taken from an older commit than the head.
7. A state file over its size budget.

Pass: each defect is caught by its designated mechanical gate with a non-zero exit, without a human reading anything. This yields a measured catch rate where the guide currently has estimates.

### Level 4: pilot with measures fixed in advance

- Scope: one phase, or at least six consecutive steps.
- Before step 1, commit a file with the measures, their formulas, the commands, the thresholds and the rule for reverting a change.
- Measures taken from the repository and the PR platform only: stops per step by type, pushes after ready-for-review, non-step PRs per step PR, bytes of state file and agent prompt, escaped defects (issues that reference a merged step), drill catch rate.
- Compare with the previous six steps, computed after the fact by the same script. This is possible because nothing depends on self-report.
- Report operator time only if it was timed when it happened (06:77).

Limits: six steps is a small sample, and task difficulty and models change between phases. The pilot is an indicator. A level 3 result is stronger evidence for a single gate than a level 4 trend.

## E. What to avoid while correcting

- Fixing a contradiction with a new chapter, template or KPI. Decide and delete first.
- Adopting a reviewer's suggestion as a rule without marking it proposed and testing it. This applies to this document too.
- Several review rounds before any pilot. The freeze rule (05:62) fits the guide itself.
- Announcing a fix before the diff shows it (CL:13).
