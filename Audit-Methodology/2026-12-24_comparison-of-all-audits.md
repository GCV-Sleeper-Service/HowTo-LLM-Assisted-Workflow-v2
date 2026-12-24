# All reviews of the guide (v2.3.1) compared, and what the playbook adds

Date: 2026-12-24. Guide: `main` at `450c446` (v2.3.1), unchanged. Source project: `ESP32-GW-multi-sensor`, `main` at `4f7384f`. Author: Claude, in a Claude Code session, at the request of the guide's author. Companion: `2026-12-24_v3-direction.md`.

## Sources

| Name here | Files in this folder |
| --- | --- |
| Claude-1 | `2026-12-22_claude_guide-audit-summary.md`, `2026-12-22_claude_guide-recommendations.md` |
| PDF | `howto_llm_workflow_v2_adversarial_audit.pdf` |
| Astra | `Astra-01-audit.md`, `Astra-02-recommendations.md` |
| Neon | `Neon-pitfalls-and-reasoning-shackles.md`, `Neon-recommendations-and-improvement-plan.md` |
| Reconciliation | `2026-12-23_reconciliation-report.md` (clusters K01-K60), `2026-12-23_reconciled-recommendations.md` (changes 1-17) |
| Carbon | `Carbon-1-pitfalls-and-reasoning-shackles.md`, `Carbon-2-recommendations-and-improvements.md` |
| Claude-2 | `2026-12-23_claude-2_pitfalls-and-reasoning-shackles.md`, `2026-12-23_claude-2_recommendations.md` (my own audit, written without sight of the others) |
| Playbook | `Software_Agent_Boot_Playbook.md` |

## Method

The reconciliation already compared the first four audits, so it is the baseline. This round:

1. Two agents split Carbon and Claude-2 into atomic claims (133 and 92) and mapped each onto the K clusters and the 17 changes.
2. Every finding, number and recommendation that was not the same as a reconciled one (79 and 68) went to two independent verifiers: one re-read the guide text in context, one reproduced commands and measurements. A third agent decided where the two disagreed (4 claims).
3. Four agents inventoried the guide itself: serial dependencies, per-step paperwork, constraints on the coding agent, obstacles to use outside the source project.
4. One agent measured the source project before and after it adopted the guide (2026-11-14, commit `8062726`).
5. Two agents assessed the playbook independently, one for fit, one as a skeptic.

Basis labels: **[W]** found by the workflow's agents, with the report file under `2026-12-24_working-papers/`. **[M]** I re-ran or re-measured it myself. **[O]** opinion. The mapping of claims to clusters is agent work and can be off by a row in places.

## 1. Short answer

1. The six audits agree on the defects. They differ on severity and on how far the guide should change.
2. Every audit raises the fixed reviewer count (K14). Five of six raise six more clusters; four of six raise ten more, one of which (K20) is refuted (section 2).
3. Carbon holds up: of its 79 checked claims, 76 stand, 22 as written and 54 in a narrower form. Three are refuted (section 3). Its new points are few and mostly small; its weight is in the structural reading and in the measurements over time (section 5).
4. My own audit: of 68 checked claims, 67 stand, 20 as written. One is refuted, and several were narrowed. Section 4 lists where I was wrong and what I missed.
5. Later audits (Neon, PDF, Carbon, Claude-2) converge on five structural points that the reconciliation's 17 text edits leave in place by design: steps are serial by construction; most per-step paperwork is read by no check; the coding agent is described two ways; some checks read input the agent writes; project-specific text sits in the templates adopters copy.
6. The playbook is not usable as a second rulebook. Six of its ideas are worth taking, each as an edit that replaces existing text (section 8).

## 2. Where the audits agree

Number of audits (of six) that raise each cluster. The verdict is the reconciliation's.

| Audits | Cluster | Verdict |
| --- | --- | --- |
| 6 | K14 reviewer count fixed across risk tiers | confirmed |
| 5 | K01 the pre-implementation gate can exit 0 on a mismatch | confirmed |
| 5 | K02 the scope gate checks the agent against a list the agent writes | confirmed |
| 5 | K04 reviewers asked to confirm an audit their own review feeds | confirmed |
| 5 | K05 evidence not tied to the merged head | confirmed |
| 5 | K08 the starter linter misses the guide's own phrases | confirmed |
| 5 | K49 numbers without a source record | confirmed |
| 4 (Claude-1 argued against it) | K13 the coding agent grades its own work | confirmed in narrow form |
| 4 (Claude-1 argued against it) | K20 "produces prompts, never code" | refuted as a contradiction |
| 4 | K11 tests let two breaking mutants pass | confirmed |
| 4 | K19 exact counts after the agent's own edits | confirmed |
| 4 | K21 prompts produced as a batch go stale | confirmed |
| 4 | K22 step N's agent edits step N+1's prompt or handoff | confirmed |
| 4 | K46 reported results predate v2 | confirmed |
| 4 | K55 keep-or-revert numbers recorded by the agent | confirmed |
| 4 | K56 KPI definitions | confirmed |
| 4 | K59 the guide's own releases failed gates | confirmed, already fixed, not material |

The remaining 43 clusters are raised by three audits or fewer. Among those raised by three are K34 (one state file for a small team: Neon, PDF, Carbon), K52 and K53 (size budgets unchecked; the state file as a ledger), K32 (a pre-merge PR asked for the post-merge SHA), K35 (no resume path after a stop) and K23 (producer contract required, not supplied).

## 3. Where they disagree, and what the checks say

| Point | Who says what | Result of this round [W] |
| --- | --- | --- |
| "Never code" (02:20) against code-carrying prompts (K20) | PDF, Neon, Carbon, Claude-2: a contradiction. Claude-1 and the reconciliation: refuted. | Both verifiers side with the reconciliation: loose wording at 02:20, no contradiction. What remains is a cost argument: at High tier the producer writes and compiles code that the agent then applies. No data compares the two styles; the trial 04:95 asks for was never reported. |
| Self-grading as a breach of F-8 (K13) | Neon, PDF, Carbon: a breach. Claude-1, the reconciliation: F-8 is producer-scoped. | Refuted again as a breach. The fact stands: the agent writes the verdict, the grades and the batch numbers, and nothing re-runs them. |
| "Deadlocks" in the PR lifecycle | Neon, Carbon: deadlocks, high. | Refuted. Each gap fails closed or is an inconsistency. They cost operator time. |
| The 2:1 verification ratio is breached on every step | PDF, Carbon (and my U3 "by construction"). | Refuted. 07:36 does not count a step's own reviews in the numerator. The three wordings of the ratio do differ (K56). |
| Replace the source-of-truth list by a three-question table | Claude-2 (C13, S5, D6, R14), Neon in part. | Refuted as a fix. 02:70 already separates the questions, and other text refers to the list's levels. Residual: the list is copied without its scope sentence. |
| Severity | Reconciliation: no cluster high. Carbon: one critical, seven high. | The yardsticks differ [O]. The reconciliation asks whether one use of the text loses control with no other safeguard. Carbon asks whether the method meets its goal over several phases. The measurements in section 6 bear on the second question. |
| How much to change | Reconciliation: 17 text edits, 1,409 bytes fewer, and "one step at a time" stated openly (change 14). Carbon and Claude-2: change the structure. | Not a factual dispute. It is the author's first decision (see the companion file). |

## 4. Corrections to my own audit (Claude-2)

Where the verifiers narrowed or refuted my claims [W]:

- **C13, S5, D6, R14 (source-of-truth list).** The reconciliation is right. Keep the numbered list; add its scope where it is copied.
- **C8, first half.** "Never code" is loose wording, not a contradiction. The second half holds weakly: 01:47 says the prompt does the reasoning, while intent prompts have the agent design the code.
- **Section 8, contract row.** I measured the wrong files. The contract is `prompts/producer-contract.md`: 94 lines, 28,970 bytes. It is inside the 150-line limit because its lines average 308 bytes.
- **C6.** Reviewer check 8 can pass: the template has the agent draft the audit before "ready". The timing conflict between 06:33 and the example, and between flowchart and templates, stands.
- **C9.** The "three lint rules mandated up front" are one rule stated three times.
- **C1, S9.** Not a literal breach of README:26. The agent runs pre-defined checks; the gap is that nothing outside the agent re-runs them.
- **Section 7, "the chapters do not carry the caveat".** False in general: chapters 1-7 attribute statements to the source project about 52 times.
- **Section 5, linter row.** K47's timeline finding is stronger than my inference and replaces it.

What I missed and others found: K34 (two steps cannot be in flight; Neon, PDF, Carbon), K09 (the linter passes on an invalid pattern), K17 (an agent may weaken a test inside its scope), K26, K27, K36, K39 to K42.

## 5. What Carbon adds

New claims that both verifiers confirmed [W]:

- **RS-2.** One prompt skeleton serves both styles, so the closed file list of §3, written before any code exists, also binds intent steps where the agent writes the code. An unlisted file means a stop and an operator decision. The same holds during review fixes (RS-3.1b). "Forces a local hack" is a prediction, not shown.
- **RS-4.** 01:35 recommends fragments plus an assembly step as a general pattern, with no note that it answered one framework's single-header need. Two of the three failure classes Carbon ties to it follow from committed artifacts; the declaration-order error (F-6) does not.
- **PF-2, reproduced.** Two branches from the same `main`, disjoint code, templates as written: after the first merges, the second has 5 conflict hunks in 3 files and its version gate fails. The guide never claims parallel work, but README:9 names "a small team" and only README:83 mentions concurrency, for "several teams".
- **GT-1.2.** §3 of the template omits the five in-PR deliverables, and the audit's file name contains a PR number that does not exist when the prompt is written.
- **GT-4.2b, GT-4.3.** The template bumps `Last verified` in every PR with no condition. The session log is a required deliverable with no template. One audit template serves two authors and two objects.
- **Small script points.** The scope gate rejects `./path` and trailing spaces (fails closed) and exits 1 where its docstring promises 2 on non-UTF-8 input.

Carbon's figures on the source project reproduce, with three labels corrected [W, sizes re-measured in part M]: the files of 442 to 886 KB are producer audits of prompts, not agent-written consolidated audits (those are 8 to 27 KB); "16.9 MB" is disk block usage, the content is 15.9 MB in 610 files; "587 KB of source" includes a generated bundle, and hand-edited source is 649 KB.

Carbon recommendations that do not work as written [W]: `set -euo pipefail` alone in §2 (a wrong version still passes, a correct zero count aborts); the regex fix inside `scan()` (a broken WARN pattern still passes); re-running exact-count checkpoints after review fixes (a warranted fix that adds a call fails the count); a 100-line cap on the decision log (the adopter's 100 shortest rows are 38 KB); the reviewer numbers 1, 2-3, 3-5 (no source); updating the state file only at milestones (contradicts 02:11 unless the state file's content changes too).

## 6. Measurements on the source project, before and after adoption

Before: 2026-04-13 to 05-08, the stretch the guide cites. After: 2026-11-14 to 12-21. [W; I re-checked the PR count, two step sizes and the file sizes.]

| Measure | Before | After |
| --- | --- | --- |
| Versioned code steps merged | 18 in 25 days | 9 in 38 days |
| Days per code step | 1.4 | 4.1 (3.0 counted from the first step's merge) |
| Code lines added and deleted per step | 161 | 965 |
| Code lines added and deleted per calendar day | 116 | 252 |
| Agent prompt size | 24 and 33 KB (the last two steps of the stretch) | 46 to 307 KB |
| Per-step check script | none | 48 to 271 KB, growing from step to step with one exception |
| `prompts/` and `Docs/` bytes added per step | 81 KB | 1,007 KB |
| `prompts/` and `Docs/` bytes per byte of code | 28.5 | 32.6 |
| Merged PRs that are not code steps, per code step | 0.17 by PRs (documents were pushed directly then) | 1.9 |
| Setup before the first code step | not applicable | 10 PRs, 9.7 days |
| State file | 7,943 bytes | 69,750 bytes |

What this shows and does not show:

- Steps became fewer and about six times larger. Code output per calendar day did not fall; it roughly doubled. Lines of code are a weak proxy, and the work differed between the two periods.
- Paperwork per step grew about twelve times. Paperwork per byte of code was already 28 to 1 before the guide and is 33 to 1 after it. The guide did not create that ratio and did not reduce it.
- Operator time was not recorded in either period. Whether the operator's day got slower cannot be read from these numbers. That is the measure that would settle it.
- One adoption, in the author's own project. No controlled comparison.

## 7. Inventories of the guide (new this round)

One agent each; every item carries a file and line that a script checked; the classifications are that agent's judgment [W].

- **Serial dependencies:** 47 places. 25 are a choice of the source project, 14 are an essential rule in an incidental form, 7 are essential, and 1 is a stated premise of the guide (the human merge). The reproduction is in section 5 (PF-2).
- **Per-step paperwork:** 11 to 12 written documents and about 52 named blocks per code step at every tier, plus 5 reviews. The tier changes only the number of producer auditors. Of 68 per-step items, 6 are read by a script and none of the scripts checks a deliverable. Review findings are recorded three times, the version on `main` five times.
- **Constraints on the coding agent:** 33. Eight protect merge, deploy, credentials or data. Eleven answer a named observed failure. Fourteen have no incident or evidence in the guide, among them the exact file list and the never-fix checkpoint. Three protective rules (04:115 to 04:117) have no template that carries them.
- **Obstacles to broad use:** 122 cited lines, 36 of them in templates. Several template lines are fixed text, not placeholders (`cat VERSION`, `Fixes #N`, draft PR, device-evidence checks). Incident narrative is between 4.5 % and 22 % of the chapter words, depending on how widely it is counted.

## 8. The playbook

Both assessors, working apart, reached the same picture [W].

**Do not adopt it as a document.** It is 2,244 words [M] of absolute rules (14 "never", 12 "zero", 17 "every") with no source for its figures (30 to 40 %, 55/45), loaded beside the project file and the task with no precedence. It breaks several of its own rules. Followed literally it adds sessions: a second review wave, a blind second round, a fixed-point re-run, a five-gate check with a holdout set. Parts I.2, I.3 and III.2 are design advice for stateful backend systems. It does not address parallel work, batch staleness or resume.

**Six ideas worth taking, each as an edit that replaces existing text:**

| Playbook idea | What it replaces in the guide | Clusters |
| --- | --- | --- |
| Autonomy on reversible work, a human on irreversible actions (0.7) | "Execute literally" for every tier and the stop on the agent's own post-edit counts | K19, K35 |
| A gate counts only if it can fail mechanically; prose rituals are not gates (IV.3) | The agent's self-certified texts: verdict, self-grades, ticked criteria, round summary | K13, K18, K55 |
| The author never grades itself (0.6), stated for every role | The producer-only wording of F-8 | K13, K04 |
| Bounded claims (0.4): say what was checked and what was not | The PASS verdict | K13, K57 |
| The implementer cannot edit the checks (III.3, first bullet) | The prose "does not adjust the check" (00:10) | K02, K17 |
| One home per fact, and a stated boundary between prose and executable files (III.2 source 4, IV.2), with its stopping rule for review rounds | Chapter text that restates templates, and the open-ended audit loop | K29, K24, K52 |

Two more are useful once, as editing tests for the rewrite itself and not as guide content: account for every removed rule as moved or retired (III.1), and replace example lists in rules by one criterion (II.1).

## 9. Limits

- The first four audits were not re-verified; the reconciliation's verdicts are taken as given, except where Carbon or Claude-2 contradicted them.
- The inventories and the measurements are each one agent's work. I re-checked a sample, not all of it.
- `Planning-Workflow` was not read.
- Working papers of this round (maps, verification reports, inventories, measurements with their commands) are in `2026-12-24_working-papers/`.
