# Addendum to the v3 direction: four requirements checked against the adopting project

Date: 2026-12-24. Adds to `2026-12-24_v3-direction.md`. Author: Claude, in a Claude Code session, at the request of the guide's author.

## Decisions on record

The author answered the eight decisions of the v3 direction on 2026-12-24: parallel steps yes, and the recommendation on each of the other seven. They are held until the method has been checked against the adopting project and `Planning-Workflow`.

## The author's four requirements

1. Re-examine "never trust AI output". Its purpose is to stop invented facts and plausible explanations. What is good enough, without enormous verification effort? Which other statements of the guide hold?
2. The method must be lean, follow new AI capabilities, and must not become a bottleneck of audits and gates. Verification must not outgrow the code it verifies.
3. Quality and speed co-exist. Good enough, not defect-free. Parts of a system must be workable independently and in parallel.
4. The method needs a reality check from adopting projects and must be easy to change.

## What was checked this round

Six agents; reports in `2026-12-24_working-papers/` (`statements.md`, `statements-skeptic.md`, `checks-anatomy.md`, `adopter-deviations.md`, `critic-consistency.md`, `critic-reality.md`). Everything about the source project is measured on `main` at `4f7384f`. Classifications are one agent's judgment each. `Planning-Workflow` was not read. Nothing here shows cause and effect: no data says the added rules slowed delivery, or that they prevented defects.

## Findings

**On the trust rule.** The guide never says "never". It says "Don't trust AI outputs implicitly" and asks for a check "before you build on it" (README:22-26). That already is "trust after a check". What the guide lacks is any statement of how much checking is enough. Its only stepwise answer is chapter 0: start with the one page and add a part when its trigger occurs (README:16, 00:18-24). The source project bound the full method on its first day.

**On the other statements.** Of 45 load-bearing statements, the audit keeps 10, rewords 21, makes 6 conditional on the project's own measurement and drops 8. A skeptic agreed with 32 verdicts, narrowed 11 and disagreed with 2. Dropped, mostly because they describe what models could do in early 2026 or have no record behind them:

- the prompt does the reasoning and the agent supplies labour (01:23, 01:47);
- the most capable model only for planning, mid-tier for coding (01:47);
- token budgets per documentation layer (03:11-27);
- one reviewer catches 60 %, three 85 %, five 92 % (01:52);
- the three-file bundle (04:9-13);
- "a precise bundle merges on the first attempt" (04:15);
- the linter evidence (05:36);
- the agent's consolidated audit with verdict and grades (06:33-40).

Kept as they are: confirm what before why (2.6), the source order for state (2.5), the assumption audit (2.7), restart after a pause (3.5), every embedded fact is a liability (4.5), the agent runs what a shell allows (4.7), human merge and least privilege (4.9), a fix that removes a failure beats a check that watches for it (05:79), evidence from the running system (6.3), calendars from cadence (6.6).

**On verification outgrowing code.** The author's observation is confirmed, and its source is the project's own rules, not the guide.

- Nine code steps: 20,295 lines of per-step check script for 8,681 changed code lines. The script is larger than the change in nine of nine steps (median 3.6 times).
- In the largest script, 12 % of lines directly run a build, a test or a device call. 44 % assert the shape of source text. About a quarter serve the PR and review process. The scripts also act: they write the scope list and state-file lines, send deletes to boards and post a comment.
- Each script is a one-use copy. A third to a half of its lines are copied from the previous step's script. No workflow or test runs one again after its merge.
- Of 15 stops in the nine steps, 7 were a wrong check, gate value or prompt with correct code, 3 were errors in product code or agent edits, and 5 had other causes. The check file or prompt was amended after dispatch in 5 of 9 steps.
- In the one audit of a prompt small enough to read whole, all 8 high and medium findings concerned the check file and none the product code.
- The guide asks for executable checkpoints inside the prompt. It has no check file and no negative-test rule. Both came from the project (PLAN-031 of 2026-11-16, contract rules 8.1, 9.1, 9.2).

**On rule growth.** Since adoption the decision log gained 117 rows; 74 are process rules, of which 39 add work or control and 14 remove it. The four binding files grew from 31 KB to 94 KB, more than the guide's own chapters (76 KB). The freeze rule was adopted on day one and followed by 72 more process rows, 18 of them marked as exceptions to it. Caps on audit rounds were set on 2026-12-08 and set aside for four steps by 2026-12-16. The project's own record says of one step that "its audit loop had no exit".

**On parallel work.** No two code steps were ever open at once. The block was not code paths: 23 files were rewritten by every one of the nine steps, among them the version file and six files that embed the version, five generated outputs, seven test fixtures and four state documents (re-measured).

**On feedback.** One of 117 rows calls itself an exception to the guide. The project's process guide still says "On a question of method the HowTo wins". Candidates for changes to the guide are held until phase closure, which has not happened in 38 days. The guide's early-warning ratio reads "not recorded".

## How the v3 direction stands

It holds on its main lines: chapter 0 as the method, a step owns its files, one description of the agent, neutral text, two tiers, one read of a task and then run it.

It has six gaps against the four requirements:

1. Kernel statement 1 has no proportion. It would be read as "check everything", as v2 was.
2. "Acceptance checks as commands in the task" has no bound. The check-script growth would repeat under v3.
3. Kernel statement 8 limits the guide. The growth happened in the project's own rules.
4. "No high finding is open" is the clause the project names as the cause of its audit loop.
5. Path lists do not make steps independent while every step rewrites the same generated and state files.
6. Feedback waits for closure, and nothing reaches the guide.

## Proposed changes to the v3 direction

Nine changes. Each replaces text; none adds a document. Two critics attacked a first draft, found every item in need of change, and their changes are applied. **None has run on a project. Prose caps of the same kind were set aside on the source project, so the ones below are tied to a check or an event wherever that is possible.**

1. **The first rule, with proportion.** "AI output is a proposal until a check that could have failed has passed. The check is as large as the cost of being wrong. For work a revert undoes: the task's few acceptance commands, the project's build and tests, one independent review. More is written in advance only for the action that cannot be undone, and the task names that action." This narrows the rule openly. It replaces kernel statement 1.
2. **Facts.** "Facts are read from the code or the running system when they are used. A statement that a decision, a rule or a later step rests on shows the command and its output. An unverified statement is marked, and nothing that cannot be undone and no new rule is built on it. A rule is made from an incident only after its cause is confirmed." This is the cheap answer to invented explanations: one command before a theory (02:90). The project made one rule from a cause it later corrected (PLAN-049, PLAN-078).
3. **Checks.** A step has no check program of its own. Its acceptance checks are a short list of commands in the task, and the task file has a size limit that the size check enforces. Anything larger is a test in the project's test suite, added in the step's diff, where reviewers and CI see it and it keeps running. A check does not act: it writes no project file, posts nothing and changes no target. Checks test behaviour; a check on the shape of source text only shows that an old pattern is gone. The gate is tested once, in the suite.
4. **False stops.** The record of a step says for each stop whether the code or the check was wrong. A check that stops correct work is fixed; on its second false stop it is removed. Guards of actions that cannot be undone are exempt.
5. **The exit.** High means a consequence in the product: lost data, a security hole, an action that cannot be undone, a broken build. A finding about a check, a prompt or a record is never high. A step is done when the checks passed on the head and every high finding is fixed or decided by the operator. A fix is not read again. Every pass before the run counts as a read, whatever it is called.
6. **The project's own rules.** Kernel statement 8 binds the adopting project too: its instruction files share one size limit, checked. The method is a default; a project may deviate, and the deviation is one marked line where the rule is stated. This replaces "the HowTo wins".
7. **Independent parts.** No step commits a file that every step would rewrite: the version, generated outputs and state documents are produced at closure or by CI, and the version is not written into source files by hand. An interface change merges first, as its own step. A target that takes one build at a time stays serial.
8. **Feedback.** A project adopts the standard tier first and adds a part when its trigger occurs (the guide's own rule, 00:18-24). When it deviates from the method or adds to it, it sends the marked line to the guide's tracker at that time. It reports three numbers that git gives (steps merged, days per step, bytes of task text per changed code line) and one the operator types into each record: minutes spent on the step. The guide answers each deviation: adopted, offered as an option, or declined with a reason.
9. **No claims about AI capability in the method text.** Such observations go to `examples/` with the model and the date. A change that is only documents or process is a standard step without a task file: one change request, one review.

## Not established

- Whether the project's check scripts and audits prevented defects that would otherwise have shipped. Its step records hold escape counts that could test this.
- What `Planning-Workflow` contains: the tests of the check files (518 block tests reported for one step) and the list of candidates for the guide live there.
- Operator time, in any period.
- Whether any of the nine changes works. They are proposals until tried.

## Next

The reality check the author asked for: how the guide, together with `Planning-Workflow`, brought the source project to this state, and what to change. `2026-12-24_next-session-prompt.md` carries the starting facts.
