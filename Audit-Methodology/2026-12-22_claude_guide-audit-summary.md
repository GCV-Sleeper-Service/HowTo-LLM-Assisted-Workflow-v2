# Audit of "AI (LLM)-Assisted Software Development - A Working Method (v2)": pitfalls and reasoning shackles

Audited: `GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2` at v2.3.1 (commit `450c446`, 2026-09-24).
Evidence base: the guide's source project, `GCV-Sleeper-Service/ESP32-GW-multi-sensor`, full history to `4f7384f` (2026-12-21).
Audit date: 2026-12-22. Both repositories were read only; nothing in them was changed.
Author: Claude (Anthropic), in a Claude Code session, at the request of the guide's author. Companion file: `2026-12-22_claude_guide-recommendations.md`.
References: `03:49` means chapter file `03-...md`, line 49, at v2.3.1. `template:58` means `templates/agent-prompt.template.md`, line 58. A hash such as `b64cd77:` refers to the source project at that commit.

## Bottom line

The guide falls short of its own standard in three verified ways.

1. Evidence. The results it reports were recorded before most of v2 existed. Its two main causal claims (the linter stopped recurring defect classes; stop-don't-fix checkpoints cut fix cycles) do not match the source record.
2. Gates. The template's first gate cannot fail on the values it checks. The scope gate reads an allow-list written by the agent it checks. Nothing ties the PR's evidence to the commit that gets merged.
3. Growth. Every limit on document size is prose that nothing checks. In the one recorded adoption (the source project, from 2026-11-14), the file every session reads first grew from 8 KB to 70 KB in five weeks, and the decision log from 7 KB to 128 KB. That is the condition the guide gives as the reason v1 failed.

The reasoning shackles are mostly absolutes without an exit, and numbers attributed to records that do not hold them (section 2).

In my judgment the guide's diagnosis is sound: keep state in the repository, check output against expected results, and watch the process itself for growth. The findings concern its prescriptions and its evidence.

## How the findings were checked

- Eight independent reviewers each read the whole guide through one lens, without seeing each other's results: internal consistency, reasoning shackles, evidence behind claims, templates and tooling, fit to the stated goal, the source project after adoption, a new adopter's walkthrough, and control and security. They produced 58 findings.
- Those findings, plus 20 candidates I wrote before reading them, were merged into 39 distinct findings. Each went to three skeptics who tried to refute it:
  - text fidelity: quotes, context, qualifiers elsewhere in the guide;
  - steelman: the best case for the guide, and whether the finding matters for its stated goal;
  - reproduction: re-ran the commands, recomputed the numbers, re-tested the scripts in throwaway repositories.
- A finding is reported only if the fidelity skeptic did not refute it and at least two of the three upheld it.
  - 33 of 39 passed. 32 are reported in sections 1–3. F29 passed but is not reported, because it was judged not material (section 4).
  - The 6 that failed are listed in section 4.
  - Where a skeptic corrected a detail, the corrected form is used.
- I re-ran the key commands behind every finding in sections 1 and 2.
- Two blind fact-checkers, a consistency critic and a completeness critic then checked this document and the recommendations, and their corrections are applied. The completeness critic raised one further finding (F40), which then went through the same three skeptics; all three upheld it (1.15).
- Severity: the skeptics rated nothing "critical" or "high". They rated most findings in sections 1 and 2 "medium" (confusing or costly but recoverable). The grouping and order below are my judgment of what matters most for the guide's stated goal.

Limits:
- There is one source project and one adoption, carried out in the guide author's own project. The numbers from after adoption show what happened; they are not a controlled comparison.
- The source project's private planning repository was not inspected.
- Token figures are estimates at about 4 bytes per token.

---

## 1. Pitfalls

### A. The evidence does not support the method as presented

#### 1.1 The reported results predate most of v2 [F01; upheld by 3 of 3]

- README.md:57-66 reports fix cycles "With the method": 0–1 on refactoring phases, ≈1.0 on runtime-firmware phases. These match the source project's KPI rows for Phases Y, V and VX (0.3 / 0.5 / 1.0, `b64cd77:CURRENT-STATE.md:122`).
- Y closed on 2026-04-11 (#169), V on 2026-04-22 (#198), and VX on 2026-05-06 (`7c22ba4`, 04:55 PDT). All three closed before the project's state file, AGENTS.md and decision log (`fc0bc6f`, 19:09 on 2026-05-06), before its process guide (`2941f32`, 21:03), and before its prompt linter (#231, 2026-05-09).
- The source repository has no commits between `b64cd77` (2026-05-10 22:09 PDT) and the start of the adoption work (2026-11-13 21:27 PST). The guide was released on 2026-09-24. So at publication none of these v2 additions had run on a code step: risk-tiered producer audits, compile-before-dispatch, intent-and-acceptance prompts, the producer contract, the freeze rule, and the executable `scope-gate.py`.
- "≈1.0 on runtime-firmware phases" is Phase VX alone (4 steps, 3 PRs). Phase V, also runtime firmware, recorded 0.5.

Correction from the skeptics: the figures came from the April 2026 process, which already had a writing guide, checkpoints and a simpler PRE-PR scope check. README.md:47 and 05:15 partly disclose this; the table itself does not.

Why it matters: the table is the README's main evidence that the method works, so readers take on v2's process cost on the strength of results from an earlier process.

#### 1.2 The lint claim does not match the timeline [F02; 3 of 3]

README.md:50 and 05:36 say that "in the batches after the linter went in", linted defect classes did not come back while two unlinted ones did. The source record shows:

- Lines matching the later L1/L2/L4/L5 patterns appear 13 times in the batch-1 prompts (`4d75736`, 2026-05-07) and zero times in the batch-2 prompts (`9c254ba`, 2026-05-09 09:40 PDT).
- Before batch 2, the production prompt had gained an errata table, a "Board Info Extraction Gate" and new constraints: it went from 220 lines to 355 lines, plus a 483-line update file. The linter merged later that day (#231, 14:33 PDT).
- Before the pause the linter ran on two fix PRs (#232, #233), and no batch was produced after it.
- Of the two unlinted defects said to have come back, the declaration-order error was already in batch 2 before the linter existed. The other, a stale 1 ms delay constant, did enter after the linter, in #233.
- `examples/esp32-gateway/README.md:50` says the linter came "after the second batch of prompts repeated defect classes the first batch had already documented in prose". The counts above show batch 2 did not repeat them.

Why it matters: this is the README's second v2 lesson, and chapter 5 builds on it ("a linter that owns every rule it can express"). The record cannot show what the linter added. The one before/after change it does show came with more producer prose, and that is a single observation.

#### 1.3 The checkpoint result was recorded mostly with "stop and fix" checkpoints [F03; 3 of 3]

- 04:39 says checkpoints "reduced fix cycles from 2–6 to 0–1 on the source project" and "work only when written as queries with expected outputs and stop-don't-fix semantics".
- The pattern behind those numbers came in on 2026-04-09 with the template line "If ANY check fails: STOP. Fix the issue before continuing to the next step group" (`b64cd77:Docs/writing-guide/prompt-guide-addendum-checkpoints-and-multi-llm-2026-04-09.md:51`).
- Many Phase Y and V checkpoints read "STOP. Fix before continuing"; others read stop-and-report or a bare "STOP".
- The stop-don't-fix rule (2026-05-06) and the CHECKPOINT FAILED comment (2026-05-07) came after Phases Y, V and VX had closed. Before the pause, stop-don't-fix checkpoints ran on two steps (#225, #226), and on both the agent stopped on gates that were themselves wrong.
- "2-6 to 0-2" was first written at 19:04 on 2026-04-09, before the first Phase Y merge (21:19).

Why it matters: "checkpoints stop the agent" is one of the README's three mandatory constraints. The evidence offered for the "only" form was produced mainly by a different form, so a reader cannot weigh fewer silent fixes against more operator interruptions.

#### 1.4 Numbers attributed to records that do not hold them [F04 3 of 3; F05 2 of 3]

- "Failed above ~800 lines" (README.md:65; 01:29) is presented as observed.
  - In the source repository it first appears in AI-written texts from the Phase VY session: the AI-drafted handbook (`2941f32`), and an AI answer proposing it as a hypothetical edit budget (`b64cd77:prompts/phaseVY/answer-2.md:19`). No failure at about 800 lines is recorded.
  - The last step before the pause edited a file that grew from 2,265 to 2,339 lines, which 01:31 concedes.
  - The two split phases took about eight days (2026-04-04 to 2026-04-11), where 01:31 says "a month". The 3,955-line JavaScript file became 21 modules (#132), where README.md:65 says "8–12 fragments".
- The reviewer catch rates (60 % / 85 % / 92 %, 01:52) are attributed to "the operator's estimate from the review records". They first appear, without derivation, in the same AI-drafted handbook, and the operator's recorded answers do not contain them.
- "Roughly ten times production effort" (02:64, 05:17) is stated in no file of the source repository, although the batch-2 record (one or two producer sessions against about eleven audit reports) is of that order.

Why it matters: the 800-line figure is the README's evidence that large files break agent edits, and the percentages sit in the passage that 02:62 cites for its fixed five-reviewer count. Both entered from AI-drafted text, which the README's first rule says to check before building on it.

### B. Gates that pass when their condition fails

#### 1.5 The template's first gate cannot fail on the values it checks [F09; 3 of 3; reproduced]

- The §2 pre-implementation gate (template:43-53) states its VERSION and grep-count expectations only as `# Expected:` comments.
- Reproduced: filled with an expected version of 1.2.3 against a repository at 1.2.2, and a symbol that is absent, the block prints `1.2.2` and `0` and exits 0. Only its last line (the build gate) can change the exit code.
- The output that goes into the PR body contains no expected values. The PRE-PR block's tail behaves the same way when its placeholder is filled with several commands on separate lines.
- Compare 04:66: "`# Expected: 3` is a comment, and a comment cannot fail". The same template's CHECKPOINT A uses the executable form.

Why it matters: §2 is the guard against stale embedded facts, the producer failure the guide discusses most. This gate is failure mode F-7, "'The gate ran' mistaken for 'the gate enforced'": a check whose failure changes nothing (05:29).

#### 1.6 The scope gate checks the agent against a list the agent writes [F10; 3 of 3; reproduced]

- The template tells the coding agent to write the allowed paths into a file inside `.git` (template:58). The file never appears in the PR, and on PASS the gate prints only the base and counts.
- Reproduced: with one out-of-scope change the gate fails. After the agent adds that path to its list, the gate passes and `git status` is empty.
- No text has CI or the operator run the gate. Reviewers see the PASS line and the diff, but not the list.
- Two days after adoption the source project moved the list into producer-supplied, hash-checked check files (PLAN-031, `1a7bf84`). Its stated trigger was an agent that typed a gate by hand with wrong dates; no scope widening is recorded.

Why it matters: this is the template's only mechanical scope control, and both its input and its result come from the party it checks.

#### 1.7 Nothing makes the merged commit the one the gates and device tests ran on [F11; 3 of 3]

- In the templates' sequence the PRE-PR gate runs before the PR is marked ready. Inline reviews start on "ready", the agent then commits review fixes, and the consolidated audit is completed "after the last review round".
- No text says to re-run the checkpoints, the scope gate or the deployment after those commits, or which commit to merge.
- Nothing in the PR body's evidence names a commit:
  - the gate's PASS line names only the base;
  - the §7 and §8 evidence carries no commit;
  - 6.3 identifies device evidence by "the version the system reports".
- The state file can record a deployed build's SHA (`CURRENT-STATE.template.md:43`; 03:40), but no text requires that commit to be the head that is merged. 02:73 requires evidence "tied to the build (version and commit)".
- The 2.3 flowchart puts deployment after the reviews, while Block B has external reviewers check device evidence during them.
- CI checks such as compile and lint do run on the PR head where they are configured.
- Six days after adoption the source project added a "PRE-PR PASS at <commit>" line naming the PR head (`104b726`, 2026-11-20). It later added a final check after the last push, with the operator confirming the head (PLAN-046).

Why it matters: the README's central rule is to have a check that confirms an output before you build on it. On a step with review-fix commits, the merge decision can rest on evidence about different code, and the PR does not show it.

#### 1.8 External reviewers are not given the prompt they check against [F14; 3 of 3]

- Block B (`setup-and-review.template.md:32`) says "Read the diff and the PR body" and names no prompt. The review budget (03:25) omits the prompt too, although the layer table (03:18) lists reviewers among the readers of the prompt bundle.
- Block B items 1 and 3 need the prompt's §7 criteria and checkpoint expected values. The PR body holds only the agent's ticked copy of §7, and §2 output without expected values.

Why it matters: external review is the method's independent check. A reviewer working from the agent's own restatement cannot see a dropped criterion or a changed expected value.

#### 1.9 The starter linter passes two of the chapters' defect phrases and fails open on a broken pattern [F38; 3 of 3; reproduced]

- `templates/lint-prompts-starter.sh` exits 0 on:
  - "see the previous prompt", the phrase 03:68 says "a lint rule should catch";
  - the lowercase title "## §9 - post-merge deliverables" that 04:33 names;
  - "see v7.7.1.2 prompt" at the end of a line, because the L3 pattern requires a trailing space.
- It does catch 04:76's "see step 3's list". The source project's own May 2026 linter catches the last two phrases above.
- When an adapted pattern contains a regex error, the starter prints grep errors and still exits 0 (`|| true` in `scan()`, line 34).
- `tests/run-tests.sh` is hard-wired to the guide's own `templates/` paths. In the layout `templates/README.md` prescribes, 29 of its 31 cases fail unless edited, although adopters are told to "keep the regression tests".

Why it matters: chapter 5 makes the linter the main enforcement, and a starter that stays green on a broken pattern gives false assurance.

### C. Control gap

#### 1.10 Bots that can write to the step branch are outside the trust model [F16; 3 of 3]

- The method runs AI reviewers on the PR platform (06:15) and keeps the merge evidence in the PR body. The permission bullets in 4.9 bind only the coding agent and protect only `main` (04:113-116). No text mentions integrations that can push to a step branch or edit a PR.
- Source record, first incident: on 2026-05-10 (UTC), `openai-code-agent[bot]` pushed `2692e74` to the branch of PR #233 and wiped the PR's title and body. This was recorded at `b64cd77`, four months before the guide was written. The push was the fix the operator had asked for; the harm was the lost title and body.
- Second incident, after adoption: on 2026-11-26 (UTC) the operator's at-mention on step PR #247 led the hosted Codex agent to push a firmware change (`2d247a8`).
  - It was found when the coding agent's next push was rejected, and reverted (`3a5cb1e`).
  - A rule in AGENTS.md banning bot at-mentions followed (`c96d16b`, 2026-12-05).

Why it matters: an incident class already in the source record is missing from the permissions section. Together with 1.7, a bot commit after the last gate can reach the merge unnoticed.

### D. The condition behind v1's failure returns

#### 1.11 Size limits are unenforced prose, and the one adoption overran them [F31; 3 of 3]

The guide's protection against document growth is a set of budgets stated in prose:

| Item | Budget | Where |
| --- | --- | --- |
| `CURRENT-STATE.md` ("Read first on every session by every agent") | ~2 K tokens | 03:15 |
| Decision log | ~3 K tokens | 03:16 |
| Method | ~15 K tokens | 03:17 |
| Agent execution | 10–15 K tokens | 03:24 |
| Producer contract | "about 150 lines" | 05:58 |
| Decision log rows | "One line per decision" | 03:72 |

Two of these budgets are counted in lines. The shipped linter and tests check no size, and the early-warning dashboard (07:32-38) has no size measure.

In the 37 days after the source project adopted v2.3.1 (`8062726` → `4f7384f`):

| File | At adoption | At HEAD |
| --- | --- | --- |
| `CURRENT-STATE.md` | 8,129 bytes | 69,750 bytes, about 9 times its budget |
| Decision log | 6,876 bytes | 128,003 bytes, about 11 times its budget |
| Producer contract (created 2026-11-21) | 18,497 bytes, 90 lines | 28,970 bytes, 94 lines |

- Nearly every commit that touched the first two files grew them.
- The producer contract stayed within the project's enforced 150-line check while its size grew 57 % and it gained a single 1,990-byte line.
- Measured for this audit: the nine code-step agent prompts written after adoption are 46–307 KB. The May versions of three of the same steps were 22–28 KB, and 01:37 warns that a 30 KB prompt leaves the agent "little room".

The adopter also broke explicit text that nothing checks:

- [F33; 2 of 3] "The decision in one sentence ... Nothing else" (03:72): 115 rows were added in 37 days, 110 of them PLAN rows, and the mean row is now about 865 characters.
- [F34; 2 of 3] One housekeeping PR, then the next code step (03:86): after the adoption PR and the housekeeping PR, eight more documentation and tooling PRs merged before the first code step (#246).

Why it matters: this is the long, growing corpus the README blames for v1's failure. By the guide's own thesis, prose rules lose force, and nothing in the method raised an alarm.

#### 1.12 "No third option" fills the always-read file with finished work [F32; 3 of 3]

- Four places say every recommendation goes either to an issue or to the "unimplemented recommendations" table in `CURRENT-STATE.md`: "There is no third option" (03:49; 06:62; 07:10; `CURRENT-STATE.template.md:49`).
- No text says when a row leaves the table. Two of the guide's own templates offer a third option: "rejected: reason" (`consolidated-audit.template.md:45`) and "rejected (reason)" (`planning-assumption-audit.md:27`).
- In the source project after adoption, that section grew from 1,005 to 38,619 bytes, 55 % of the file. 46 of its 90 rows have a status starting with Implemented, Done, Fixed or Decided, under a header that says the items "have NOT been acted on".

Why it matters: the rule meant to stop forgotten recommendations (pitfall 2) turns the file every session reads first into a ledger.

#### 1.13 The producer contract is required but not supplied, and the reading budget leaves it out [F07; 2 of 3]

- A "producer-facing contract of about 150 lines" is mentioned only at 05:58 and 07:15. No template, checklist item or templates-index row provides it or says what it contains.
- The producer's reading budget (03:23, changed in v2.3 from "layers 1–2") is layers 1–3. That includes "the process guide" (~15 K tokens) and does not name the contract, against 05:58's "Everything else is reference material".
- The source project had no contract at release. It wrote one on 2026-11-21, after adoption.

Correction from the skeptics: the contract is one part of chapter 5's remedy, beside the gates, the linter and a cost cap. "The process guide" in 03:17 refers to the adopter's own process document.

Why it matters: the producer's input is what v1 got wrong, and the guide leaves each adopter to invent it.

#### 1.14 Producer-side audits have no end [F35; 3 of 3]

- The audit template blocks dispatch of every medium- or high-tier bundle on "FAIL (≥1 high finding; do not merge/dispatch)" (`consolidated-audit.template.md:3,7`), and no text says how a FAIL is cleared or limits re-audit rounds.
- 05:9 promises "a measure/cap on how much verification a step may cost". The tier table caps only the number of auditors; the only cost measure is a phase-level ratio (06:75).
- What happened in the source project:
  - The first HIGH bundle after adoption took 6 producer and 5 audit sessions.
  - The first MEDIUM firmware bundle's re-audits failed twice (3–4, then 7 HIGH findings) before the project cut the loop.
  - It then wrote "R8 took six producer sessions, and its audit loop had no exit" (`Docs/operator/R8r-method-return.md:7`).
  - It set a per-bundle session budget (PLAN-057), which later decision rows extended for three bundles (PLAN-082, PLAN-088, PLAN-107).

Correction from the skeptics: the zero-HIGH loop began in the source project's own pre-v2 audit template, and the guide's template carries the same gate. Seven of that MEDIUM bundle's nine audit sessions were first-round runs, six of them by auditors the adopter added beyond the tier's one; two were re-audits.

Why it matters: the audit arms race is the guide's own pitfall 6, and a gate without an exit invites it.

### E. Irreversible changes

#### 1.15 The rollback rule for irreversible changes is prose that no template carries [F40; 3 of 3]

- 04:117: "A risky change (data migration, boot path, anything irreversible) carries a rollback path and the evidence that it was exercised once, before the change goes to a production target." This is the guide's only rule about recovering from a risky change once it is deployed.
- No template or check carries it:
  - `grep -rniE 'roll ?back|irreversib' templates/` finds nothing;
  - the High row of the tier table (02:60), the §7 acceptance criteria (template:111-117) and Block B (`setup-and-review.template.md:34-45`) all omit it.
  The High tier's other safeguards (two reconciled auditors, compile-before-dispatch) do have template carriers.
- 04:115 calls production release "a separate, human decision with its own evidence", but no step, template or flowchart node defines that release. The only deploy node in the 2.3 flowchart comes before the merge.
- In the source project, the adoption copied 4.9 into AGENTS.md without this bullet, and it is still missing at HEAD.
- The first HIGH step after adoption (v7.7.1.4, a boot-time restore, PR #249) was deployed to the production boards on 2026-12-03. Its recovery path was documented but had never been exercised.
- One board (.170) then failed its 24-hour heap-floor check, with no firmware root cause found. It was rolled back over OTA, as planned, and retired.
- The project required an exercised rollback only for its later migration step (v7.7.2.2).

Correction from the skeptics: no harm followed in this case. The step's own check caught the failure, and the planned rollback worked.

Why it matters: irreversible changes are where losing control costs data or a device. By the guide's own thesis, a rule that lives only in prose tends to be skipped, and the one adopter left it out of its copy of 4.9 and skipped it on the first step it applied to.

---

## 2. Reasoning shackles

These are rules or framings that, when a human or an LLM session follows them as written, force a worse decision. Four patterns recur:

- Absolutes without an exit:
  - "There is no third option" (1.12);
  - "FAIL (≥1 high finding; do not merge/dispatch)", with no rule for clearing it (1.14);
  - "A failing checkpoint is never fixed by the agent" (2.1).
- A fixed cost that data may not change: the reviewer count (2.2).
- A double bind: "only values from that table" against prompts produced as a batch (2.3).
- Numbers attributed to records that do not hold them: the 800-line figure and the catch rates (1.4).

#### 2.1 "A failing checkpoint is never fixed by the agent" [F19; 3 of 3, no corrections]

- The guide puts a checkpoint after every task group (04:30), and the template's checkpoint counts what the agent just wrote (template:84-88).
- It also rules that a failing checkpoint is never fixed by the agent (04:64) and that the agent makes "no further changes" (template:88-90).
- So an ordinary slip in the agent's own edit is treated like a false assumption: a full stop and an operator decision, with no exception.
- Eight days after adoption the source project recorded "a project exception to HowTo §4" allowing one repair of the agent's own edit (PLAN-045 (4)). That rule now appears in every later agent prompt, in the lessons block that follows the execution preamble.

#### 2.2 A fixed review cost, exempt from risk tiers and from data [F20; 3 of 3]

- 02:62 says the reviewer count "for a tier does not change", that a project sets it once, and that "the optimization target there is automating the orchestration, not trimming reviewers". 06:19 repeats "it sets it once".
- Beside these, README.md:16 and the minimum workflow (00:3, 00:11, 00:23) scale review by change size and risk, from one reviewer to five.
- The rule's stated basis is that "on several occasions exactly one of the five found a defect the others missed" (02:62). It points back to 01:52, whose percentages have no record (see 1.4).
- Two days after adoption the source project made its review set depend on tier, and logged that as "an exception to PLAN-012 (HowTo §6.1: a project sets its review default once)" (PLAN-023). It tiered upward: it added a sixth review on MEDIUM and HIGH firmware steps, and LOW steps kept five.

#### 2.3 "Only values from that table" versus prompts produced as a batch [F23; 2 of 3]

- Prompts may use "only values from" the live-extract table taken at production time (05:42). §2 stops on any difference (template:43,47), and every shipped step has its own version.
- So from step 2 of a batch, a prompt either stops at §2 or carries predicted values that the table rule forbids, though the template's "Prerequisite" header implies predicted values.
- 02:11 has the next step's prompt amended in the current PR, while template:98 amends only the handoff.
- After adoption the source project switched to producing each bundle after the previous step merged (PLAN-044, PLAN-066).

---

## 3. Lower-severity findings (verified, rated low or narrow)

| ID | Finding | Location |
| --- | --- | --- |
| F08 | The agent-prompt header makes "<process guide>" govern where it conflicts with the prompt. The agent's reading budget and §1 reading list leave the process guide out, and the text does not say whether the agent should follow the unseen document or stop and flag. | template:7; 03:24; 05:48 |
| F33 | The decision log has three scopes: architectural (03:16), "anything you decided" (00:14), and "architectural or process" (template). It changes only by appended superseding rows. In the adoption it went from 32 to 147 rows in 37 days, and most new rows run far longer than the one sentence 03:72 allows. | 03:16,72,74; 00:14; `decision-log.template.md:3` |
| F34 | The freeze rule (05:62) is a declaration with no mechanism. In the adoption, method PRs preceded the first code step, including a chain in which each PR fixed the reviews of the one before (#241, #243, #244). The adopter's own freeze was broader than the guide's. | 05:60-64; 03:86 |
| F18 | By the guide's default, every code step goes to two external review platforms, and the guide says nothing about checking a platform's data-use or retention terms before sending code. The source project later restricted external review to public data (PLAN-046, PLAN-047). | 06:16; 04:103 |
| F21 | Chapter 2 gives the assumption audit to the planner, committed with the plan. Its only template is titled "Pre-batch" and is committed by the producer with every bundle. "Batch" is never defined. | 02:19,105; `planning-assumption-audit.md:1,3` |
| F22 | Three templates read target addresses from `CURRENT-STATE.md`, but the state template has no address field. | `planning-assumption-audit.md:11`; `session-handoff.template.md:12`; `lint-rules-starter.md:14` |
| F24 | Pre-dispatch lint is specified only as a CI job on PRs, and the step's own PR does not exist before dispatch. Only the next step's handoff and prompt edits are placed in the previous step's PR; where a new bundle's agent prompt is committed and linted before dispatch is not said. | 02:33-35; 03:64; `lint-rules-starter.md:3` |
| F13 | Five per-batch metrics go into a per-PR file that the coding agent writes before merge. The agent did not see the producer and audit sessions, and escapes found after merge cannot be in it. | 05:68-73; 06:33 |
| F26 | KPI definitions are loose. "Fix cycles" is defined only in a README parenthetical. The verification-to-production ratio does not say where the five reviews count. "Wall-clock per step" targets operator time. | README.md:63; 06:70-75; 07:36 |
| F30 | 05:56 calls falling prose-rule counts "the evidence that the method works". That counts the method's own conversions and does not register defect outcomes. No step retires a rule. In the source project all 67 critical rules are still in place. | 05:54-56; 06:58-59 |
| F17 | 4.9 limits the agent to "two places only" for instructions. The operator's decision after a checkpoint stop and the fixed review line sit outside both. | 04:116; template:151 |
| F25 | 3.5 puts all unapplied fixes into the documentation PR at restart; the restart checklist sends code fixes to their own PR. | 03:86; `restart-checklist.md:30-33` |
| F36 | Only producer-side checks scale with risk. The same agent writes review dispositions in three places and validation output in two. | 02:64; template:96,122-130 |
| F06 | Example 4's statement about the restart housekeeping PR is not what the repository shows. | `examples/esp32-gateway/README.md:38` |

## 4. Checked and not reported

Six findings were refuted by the skeptics or not upheld by enough of them:

- F12, "the coding agent grades its own work in the consolidated audit, against F-8": F-8 concerns the producer. The dispositions are a deliberate assess-then-fix step under the operator's judgment (02:22-23; 06:27), and the score is labelled "an indicator, not a proof" (06:40). The source example had been misread.
- F15, "a closed external checklist limits review to what the producer foresaw": the three inline reviewers have no checklist, and the guide's own example catch came from one of them.
- F27, "the README legend of statement kinds does not match the text": the legend's lists read as examples, and adaptation is signalled in many places.
- F28, "the guide breaks its own rule budget": 5.4 applies to the producer-facing contract, and this guide is written for the human architect. The growth came mostly from qualifications that reviews asked for, and from executable checks. The size figures themselves are correct.
- F37, "the minimum workflow's triggers cannot be observed": both triggers can be observed from the PR record.
- F39, "'produces prompts, never code' contradicts prompts that carry code": in context, "never code" means the producer does not implement, and 05:46 makes compiling embedded code part of producing the prompt.

One finding passed but is not reported:

- F29, "README:91's claim that the method was applied to the guide": the facts hold, but the claim is narrower than the finding read it, and the lapse was found and disclosed the same day.

## 5. Verified as correct

- A GitHub search finds 183 PRs created before 2026-09-24; the guide says "more than 180".
- At publication there were 67 critical rules and 7 lint rules (6 blocking, 1 warning).
- The single-reviewer security catch on PR #155 happened; it came from the inline Gemini reviewer.
- The version-bump script's six source-file side effects match the guide.
- `scope-gate.py` behaves as documented for committed, staged, unstaged and untracked changes, renames, deletions and merge-base, and `tests/run-tests.sh` passes 31 of 31.
- The citations in `examples/esp32-gateway/README.md` check out (counts, quotes, file lists), apart from line 38 (F06) and line 50 (see 1.2).
- After adoption, all 26 PRs in the source project updated `CURRENT-STATE.md` in the same PR, and the restart housekeeping PR ran (#235).
