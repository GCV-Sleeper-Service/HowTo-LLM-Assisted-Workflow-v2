# Recommendations for the guide (v2.3.1): what to change, why, and in what order

Author: Claude (Anthropic), in a Claude Code session, 2026-12-22. Companion to `2026-12-22_claude_guide-audit-summary.md`. References in brackets point to its sections. The changes below are proposals; each reason is a finding that was verified against the repositories.

## How to apply them

- Replace or delete text; add no section. Across three review rounds on 22–24 September 2026, chapters and README grew from 60,563 to 76,118 bytes, mostly through new sections and qualifications.
- Measure chapters and README with `wc -c` before and after. The target is a net decrease, held by a byte budget for them in the guide's own CI (`.github/workflows/tests.yml`).
- Where a check can do the job, put it in the template or tool.
- Every empirical claim that stays gets a period and a source, or is marked as the author's expectation.
- Do not import the source project's later fixes at their size: its producer contract is 29 KB, and its code-step agent prompts written after adoption are 46–307 KB. Take the idea, within the budgets of item 2.1.
- Do not act on the refuted findings (summary, section 4).

## Order

1. Correct the evidence. These are cheap text corrections, and they settle which of the method's costs stand. Item 5.1 depends on 1.4, and 5.3 on 1.3.
2. Stop the process from regrowing. The guide's goal is control of state and time without growth, and the one recorded adoption overran every size budget within five weeks.
3. Make the template gates enforce. Adopters copy the templates as they are. This group depends on nothing earlier and can run alongside 1 and 2.
4. Close the review and control gaps. These are local edits to 4.9, Block B and §7.
5. Remove the contradictions by keeping one side of each. These are local edits.

## 1. Correct the evidence

1.1 Results table (README.md:57-66) [1.1]. Shrinks.
- Replace the table with two sentences that give the period and process behind each figure, for example "Phases Y–VX, April–May 2026, before v2's producer-side additions".
- Add one sentence saying that tiered producer audits, compile-before-dispatch, intent-and-acceptance prompts, the producer contract, the freeze rule and `scope-gate.py` had not run on a code step at release.

1.2 Lint efficacy (README.md:50; 05:36; examples/esp32-gateway/README.md:50) [1.2]. Neutral.
- Say what the record shows: batch 1's defect classes did not recur in batch 2, after the production prompt gained an errata table, an extraction gate and new constraints. The linter, merged the same day, ran before the pause only on two fix PRs, and no batch was produced after it.
- Keep "lint a class once it recurs" as a recommendation. Mark 05:34 (compliance falls as rules multiply) as the author's view.
- Correct the example's "after the second batch ... repeated defect classes".

1.3 Checkpoints (04:39) [1.3]. Shrinks.
- Keep "checkpoints work when written as queries with expected outputs".
- Delete "reduced fix cycles from 2–6 to 0–1", or attribute it to the April 2026 process.
- Present stop-don't-fix as the author's default, adopted after those results.

1.4 Numbers attributed to records (01:29-31; README.md:65; 01:52; 02:64; 05:17) [1.4]. Shrinks.
- Delete "failed above ~800 lines" and the 60/85/92 % catch rates, or label each with its origin.
- Correct "a month" to about eight days, and "8–12 fragments" to 8 header fragments and 21 JavaScript modules.
- For "roughly ten times production effort", state its basis (the batch-2 session counts) or mark it as an estimate.

## 2. Stop the process from regrowing

2.1 Size budgets become a check [1.11]. Neutral: the prose shrinks and one check is added.
- State each budget once, in bytes or tokens and never in lines: `CURRENT-STATE.md`, the decision log, the producer contract and the agent bundle.
- Add one CI check that runs on every PR and fails when a file exceeds its budget, or a decision-log row exceeds one sentence's length. It must run outside the `prompts/**` filter, because the state file and the log live elsewhere.
- Cut the budget prose to one line each, linked to that check.
- Reason: in the one adoption the state file reached about 9 times its budget and the log about 11 times, while the line-capped contract grew 57 % without breaking its 150-line limit.

2.2 One home for recommendations [1.12]. Shrinks.
- Each recommendation becomes a tracker issue, or is declined with a one-line reason in the PR. Two templates already allow "rejected: reason".
- `CURRENT-STATE.md` lists only the open issue numbers that gate the next steps, and a line goes when its issue closes.
- Delete "no third option" in its four places (03:49, 06:62, 07:10, `CURRENT-STATE.template.md:49`).

2.3 Define the producer's input [1.13]. Neutral.
- Replace 05:58 with one sentence that names the contract's content from what already exists: the 4.2 skeleton, the 5.3 gates and the project's AGENTS.md rules, within the byte budget of 2.1. Use the same budget at 07:15.
- In 03:23, the producer reads "layers 1–2 plus the producer contract". In 03:17, layer 3 is read by planning sessions only.
- Move 5.3 item 7's precedence rule (05:48) into the contract, where the documents it ranks are read.

2.4 Decisions in the log, rules where they are stated [1.11; F33]. Shrinks.
- The log holds architecture and plan decisions, one sentence and a link each.
  - Drop "or process" and the PROC-001 row from `decision-log.template.md`.
  - In 00:14, replace "Anything you decided along the way" with "each architecture or plan decision".
- Process rules are edited in place in the document that states them (process guide, AGENTS.md or contract), within the budgets of 2.1. Git history then keeps the old wording, and the log needs no superseding rows for them.
- Reason: in the adoption, 115 rows were added in 37 days. 110 are PLAN rows that mix process rules with planning and design decisions, most of them far longer than one sentence, and the log is on the planner's required reading list.

2.5 Give bundle audits an end [1.14]. Grows by two sentences.
- Append to 5.3 item 6, for bundle audits only: one audit round at medium tier, and one round plus one re-audit of the changed parts at high tier.
- When the budget is spent, each open HIGH finding is fixed, cut from scope, or turned into a stop-checkpoint for the agent, and the bundle is dispatched. A step that cannot meet this is split.
- Code-PR audits keep "do not merge".
- Reason: 05:9 promises a cap, but the tier table limits only the number of auditors, and the only cost measure is the phase-level ratio (06:75). The adopter first used that ratio as a stop rule, then set a per-bundle session budget (PLAN-057), which it extended for three bundles.

## 3. Make the template gates enforce

3.1 Executable checks [1.5]. Neutral.
- Write each §2 expectation as a command that prints "expected <e> actual <a>" on every run and exits non-zero on a mismatch. Convert 4.3's own example (04:43-46) the same way.
- Start the PRE-PR block with `set -e`.

3.2 A scope list the agent cannot edit, run by CI [1.6; F24]. Neutral.
- The producer commits the allowed paths as a file that reaches `main` before dispatch: with the handoff in the previous step's PR (03:64), or in the phase-plan PR for a phase's first step.
- Name the audit file by step id (`templates/README.md:11`), so that no listed path needs a PR number.
- The gate reads the list from the base commit (`git show <merge-base>:<path>`), so a change on the step branch cannot widen it.
- CI runs the gate on every push, as a required status.
- Delete the instruction to write the list into `.git` (template:58).

3.3 Evidence tied to the head [1.7]. Neutral.
- Replace §7's first criterion with "the required CI checks pass on the PR head".
- For what CI cannot run: a commit that changes runtime code after the deployment repeats the deployment, and the PR body names the commit each deployment came from.
- Redraw the 2.3 flowchart so that deployment comes before "ready", and again after any runtime commit.

3.4 Starter linter and tests [1.9]. Neutral.
- Make L3 case-insensitive and drop its trailing space. Make L1 and L2 case-insensitive, or add the L7 variant rule.
- Fail the run when grep exits 2.
- Let `tests/run-tests.sh` take its script paths from the environment, and replace "keep the regression tests" with "adapt each pattern together with its test case".
- Either extend L3 to cover "see the previous prompt", or change the claim at 03:68.

## 4. Close the review and control gaps

4.1 External reviewers get what they check against [1.8]. Neutral.
- Block B's first instruction becomes "Read §3, §7 and the expected values of <prompt path> at <commit>, the diff and the PR body".
- Update the review budget in 03:25.

4.2 Bots and integrations [1.10]. Grows by one clause.
- In 4.9, keep "`main` is protected ... only the operator merges" and add "only the coding agent can push to the step branch; review integrations get no push access".
- With 3.2's CI gate on the head, a commit made after the last check is caught.

4.3 Data sent to review platforms [summary section 3, F18]. Grows by one clause.
- Extend 04:103's sentence: "..., and send code only to review platforms whose data-use and retention terms allow it."

4.4 Operator instructions [summary section 3, F17]. Grows by one clause.
- In 04:116, replace "from two places only: the task prompt and the project instruction files the prompt names" with "only from the task prompt, the project instruction files it names, and text the operator gives the agent in its session (the setup block, the review line, a decision after a stop); PR comments stay evidence".

4.5 Rollback for irreversible steps [1.15]. Grows by one line in each of two templates.
- Add one §7 criterion to the agent-prompt template for high-tier or irreversible steps: "The rollback named in §6 was run once on a non-production target before any production target was changed, and its output is in the PR body."
- Add the same as one Block B check.

## 5. Remove contradictions by keeping one side

5.1 Reviewer count [2.2; 1.4]. Shrinks.
- My proposal: let the risk tier set review depth.
  - Put per-tier values in the Reviewers column of the 2.4 table (02:58-60).
  - Delete "the reviewer count for a tier does not change ... not trimming reviewers" (02:62), and in 06:19 delete "and it does not change with the risk tier" and "but it sets it once".
  - Label the flowchart box "Reviews by tier" (02:38).
  - For Low, one review by another model family would match the minimum workflow; that value is this audit's proposal.
- The alternative: keep a fixed count, and state in README.md:16 and 00:3 that the minimum workflow is chosen per project.
- Reason: 02:62 and 06:19 fix the count while README.md:16 and chapter 0 scale it. The adopter also tiered its reviews, upward: it added a review on MEDIUM and HIGH steps (PLAN-023).

5.2 Precedence line [summary section 3, F08]. Shrinks.
- Delete line 7 of the agent-prompt template; its rule moves into the producer contract (2.3).
- The agent does not read the process guide, and preamble rule 4 covers an instruction that seems wrong.

5.3 Checkpoint failures on the agent's own edit [2.1]. Neutral.
- At 04:50, 04:64, template:88-90 (keep the failing-test sentence) and the Action line of template:147, write: "If a checkpoint fails on the agent's own edit, it posts the failure, repairs the edit once, never by editing the check, a supplied test or an expected value, and re-runs the checkpoint; a second failure, or any mismatch with the state the prompt assumed, stops."

5.4 Prompts produced as a batch [2.3]. Neutral.
- Default: produce each bundle after the previous step merges, from `main` as it then is. This is what the adopter settled on (PLAN-044, PLAN-066).
- State this once, at 05:42, and change 01:48 so that a phase is sized for its plan to fit one planning session.
- Align 02:11 ("next step's prompt") with template:98 ("next step's handoff").

5.5 Smaller alignments, one edit each [summary section 3]. Neutral or shrinks.
- `planning-assumption-audit.md:3`: the planner answers sections 2–5 and 7 with the plan, and the producer refreshes sections 1 and 6 with each bundle. Define "batch" once in 2.1, or use "bundle" throughout. (F21)
- `CURRENT-STATE.template.md`: add an address to the Target column. (F22)
- Delete §6 of the consolidated-audit template and the last sentence of its line 27. In 05:68 and 6.4 item 6, the operator records the five numbers at phase closure. (F13)
- Define "fix cycle" once in 6.5, rename "Wall-clock per step" to "Operator time per step", and say on which side of the verification-to-production ratio the reviews count. (F26)
- Delete the PR-body round-summary table (template:129-130); the assessment comments and the consolidated audit already hold the dispositions. (F36)
- 03:86: documentation fixes go in the housekeeping PR and code fixes in their own PR, as the restart checklist says. (F25)
- `examples/esp32-gateway/README.md:38`: correct the sentence about the restart housekeeping PR. (F06)
