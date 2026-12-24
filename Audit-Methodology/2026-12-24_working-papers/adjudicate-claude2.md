# Adjudication: four disputed claims of the "claude2" audit

Label: adjudicate:claude2. Guide at `450c446` (v2.3.1). Adopter at `4f7384f`. All commands were read-only (grep, sed, `git log`, `git cat-file -s`). Nothing was written to the guide, the audits, the inputs or the adopter. No second-vendor session and no PR platform was used.

File short names: `02` = `02-operating-model.md`, `03` = `03-state-and-continuity.md`, `04` = `04-writing-prompts.md`, `06` = `06-review-verify-close.md`, `07` = `07-pitfalls.md`, `T-agent` = `templates/agent-prompt.template.md`, `T-setup` = `templates/setup-and-review.template.md`, `REC` = `inputs/02-recommendations.md`.

## Result

| id | Verdict | Severity | One line |
| --- | --- | --- | --- |
| D6 | confirmed_narrowed | low | The residual is real and it travelled into the adopter. The table is not needed. Keep the list and put its scope into the list. |
| R14 | confirmed_narrowed | low | Same as D6. |
| L2 | confirmed_narrowed | low | Usable as a before/after test of reading ambiguity. Its drop rule is wrong for findings about cost. Not run. |
| L4 | confirmed_narrowed | low | Three of six measures reproduced from git alone. Three need the PR platform and were not checked. |

## D6 and R14

Claim: treat measured behaviour as a separate question and replace the ranked list by a three-question table (REC:36, REC:66).

What the guide says (checked):

1. 02:68 introduces the list without a scope: "When two sources disagree - and they will - resolve dispute in this order".
2. 02:70 then scopes it: "This list answers one question: __what is the state of the project__", "__What the system does__ is settled by measurements from a build you can name", "__What it should do__ is settled by the approved plan or requirement", and "When answers to the three questions disagree, that is a finding to write down and reconcile, not a ranking to apply."
3. 02:72 item 1 carries a scope clause: "for what is implemented, this trumps everything below". 02:73 item 2 (measurements) and 02:76 item 5 (phase plan) carry none.
4. 02:84 applies the split to the exact case of probe question 7: "level 1 wins, the fix is in the code. Whether it works on the boards is a separate question, answered by a measurement from the deployed build."
5. 02:95 gives a second order, scoped in its own sentence: "Evidence strength for questions about behavior, strongest first".
6. 07:19 restates it: "Authority matched to the question (code, measured behavior, or requirements)".

So the first half of the recommendation is already in the guide. That part of both verifiers' notes is correct.

What a replacement would touch (grep over the guide, CHANGELOG excluded):

- 02:82 "level 9 from the list above"
- 02:84 "level 1 wins"
- 03:84 "Rank the sources by the hierarchy in [Section 2.5]"
- templates/restart-checklist.md:22 "Rank conflicts by the source-of-truth hierarchy"
- two links to the anchor `#25-source-of-truth-hierarchy` (03:84, 07:19)
- No test in `tests/run-tests.sh` refers to the list.

The state question still needs an order among its document sources (state file, decision log, plan, prompt, changelog, archive, memory). 03:74 and 02:113 depend on the log standing above the plan ("the superseding line goes into the log first"). A three-row table would have to carry that list in one cell. So "replace" either keeps the list or loses an order the guide uses.

New evidence, not cited by either verifier. The adopter's planner entry file copies the list alone:

> `Docs/planner-start-here.md:32`: "When sources disagree, this order decides (HowTo §2.5): live code on `main`; measurements tied to a named build; `CURRENT-STATE.md`; the decision log; the plan of record; the prompt and the handoff of the step; the changelog; archived documents; anyone's memory, the model's included."

A grep for "not a ranking", "what the system does", "what it should do" and "separate question" in `Docs/planner-start-here.md`, `Docs/development-process-guide.md`, `AGENTS.md`, `CLAUDE.md` and `prompts/producer-contract.md` returns nothing. The line dates from `84e8569` (2026-11-15). So in the adopter's operative text the order "decides" and code stands above measurements with no qualifier. The copy also dropped item 1's clause "for what is implemented".

Not checked: whether this line caused a wrong decision in the adopter.

Decision. The finding behind D6 (C13) is real in a narrow form: the list can be read and copied without its scope, and it was. The remedy as worded is larger than the defect. The reconciliation's reading of K28 is right about the guide text. Its "no edit" is weaker than it looked, because the adopter copy shows the scope does not travel with the list.

Least fix (opinion): keep the nine-item list and its numbering. Put the scope into the lead sentence at 02:68 and into item 2 (measurements count here only as evidence of what is implemented). Add "for state questions" at 03:84 and restart-checklist:22. No reference needs rewriting.

Limit of that fix (fact): the adopter's one-line copy dropped the clause that item 1 already has. Neither a clause nor a table is shown to survive adoption. The check that matters is on the adopter copy: grep the adopter's entry file for the scope sentence.

Note: by the audit's own rule (REC:98), D6 is dropped if probe question 7 already converges on v2.3.1. 02:84 answers that question almost word for word, so convergence is the likely result. This is an inference. The probe was not run.

## L2

Claim: at least two fresh sessions from different vendors answer ten fixed questions against an answer key, on v2.3.1 first and after the fix, three runs each; a fix is dropped where sessions already agree (REC:83-98).

The description matches the source. As specified it gives 2 sessions x 10 questions x 3 runs x 2 versions = 120 answers at the minimum.

It could not be run here: no second-vendor session was available, and my own answers are not fresh sessions. What can be checked is the design against the guide text. For each question I looked for the textual answer in v2.3.1.

| Q | Textual answer in v2.3.1 | Sources |
| --- | --- | --- |
| 1 | One: stop. | T-agent:88 "If ANY check fails: STOP"; T-agent:90 and 04:64 "A failing checkpoint is never fixed by the agent" |
| 2 | Two authors, PR of the bundle not stated. | 04:13 (handoff is part of the producer's bundle); 03:64 ("written or amended *inside step N's PR*" by the coding agent); T-agent:98 |
| 3 | Two. | 02:11 (PR contains "any edits the next step's prompt needs"); T-agent:16 ("Do NOT make changes to files not listed in §3"); T-agent:98 names the handoff only |
| 4 | Two. | T-agent:7 ("<process guide> governs"); T-agent:14 ("Execute them literally"); 03:17-18 (method layer is read by planning and prompt-production sessions) |
| 5 | Two. | 06:33 ("after the last review round and before merge"); T-setup:43 (check 8: audit is "in the branch") |
| 6 | None stated; two orders. | 02:38-41 (reviews, fixes, then "Deploy + evidence in PR"); T-setup:19-21 and :36-42 (evidence in the PR body when reviewers start). A grep for retake, rerun and re-run finds nothing. |
| 7 | One: two separate questions, no winner. | 02:70; 02:84 |
| 8 | Two paths. | 00:3 ("a small change"); 02:58 (low tier, "Project default" reviewers); 02:62 (documentation-only steps may use fewer if decided in advance); 02:10 (a step has a bundle) |
| 9 | Two. | 03:49 ("There is no third option"); consolidated-audit template:45 and planning-assumption-audit:27 ("rejected") |
| 10 | Two. | 04:116 ("two places only"); T-setup:3-5 (Block A is pasted to the agent) |

Findings from this check:

1. Eight of ten questions aim at a place where two passages give different answers. The probe is well aimed at reading ambiguity.
2. Questions 1 and 7 have one textual answer today. For question 7 the drop rule works as intended: it would drop D6. For question 1 it misfires. C2 is not about ambiguity. It is about the cost of a full stop after the agent's own edit and about the KPI that mixes two causes. Sessions that all answer "stop" would mark C2 as having "no practical effect" (REC:98), which does not follow.
3. For the same reason the guide-repo check of item 3 (REC:48, "Probe question 1 gets one answer") can already pass before the fix.
4. The answer key is to be "written from the decisions in section B" (REC:85). Section B has D1 to D6. Questions 2, 4, 5, 6, 9 and 10 map to items 4, 5, 6 and 18, which have no decision in section B. Question 9 is cited by no numbered item (grep for "probe" in REC).
5. The sessions are "given only the guide". By 03:15-18 a coding agent reads the state file and the prompt bundle, not the method layer. So the probe tests the reader of the guide (operator or producer). It does not test what a coding agent does with a prompt.

Not shown anywhere: that three runs separate ambiguity in the text from run-to-run variation. The audit says the same (REC:98, "treat the result as a signal").

Decision: confirmed in a narrow form. It is a cheap before/after signal for the eight ambiguity questions. The drop rule must not be applied to findings about cost or structure (at least C2). The key needs entries beyond section B. Whether sessions actually diverge is untested.

## L4

Claim: a pilot of one phase or six steps, with measures, formulas, thresholds and a revert rule committed before step 1, taken from the repository and the PR platform only, compared with the previous six steps (REC:114-122).

Reproduced on the adopter, from git only:

- First-parent commits on main from `8062726` (adoption, PR #234) to `4f7384f`: 26, none of them a merge commit (squash merges), one PR number each.
- Titles that start with a version (`^v[0-9]+\.[0-9]+`): 9 (#246, #247, #249, #251, #256, #261, #262, #272, #319). Other: 17 (16 without #234 itself).
- `CURRENT-STATE.md` size per commit (`git cat-file -s`): 7,943 bytes before adoption, 8,129 at `8062726`, 27,277 at the first version step after adoption (`a33a5cc`), 69,750 at `4f7384f`.
- Agent prompt size at HEAD (`prompts/phase7/*agent-prompt*`): 24,466 bytes (v7.7.1.0) to 306,737 bytes (v7.7.2.2); v7.7.3.2 is 167,100.

So "non-step PRs per step PR", "bytes of state file" and "bytes of agent prompt" are computable after the fact by one script, as the claim says. The adopter has 9 version steps since adoption, so a previous-six baseline exists.

Not checked (PR platform not used): stops per step, pushes after ready-for-review, escaped defects. Because main holds squash commits only, pushes after ready-for-review cannot come from git.

Narrowing points:

1. "Step PR" needs a written rule. In the guide a research step is also a step (02:10), and the adopter numbers its docs and tooling PRs as steps (R5, R8r, R9, R13). The 9:17 split above uses the title rule only. This is the kind of formula L4 asks to commit before step 1.
2. "Stops per step by type" needs the two types of D3 (REC:33). The previous six steps have no such type, so that split cannot be computed for the baseline by the same script without classifying old stops by hand (inference).
3. A stop exists as a record only because the agent posts the comment (T-agent:140-151) or writes it in a session log. The adopter tree holds such records (`CHECKPOINT FAILED` in three session logs and two consolidated audits). REC:119 says "nothing depends on self-report". For stops that is not exact.
4. "Drill catch rate" comes from level 3, not from the repository or the PR platform, and has no baseline for the previous six steps.
5. Six steps is a small sample. The audit says so (REC:122).

Decision: confirmed in a narrow form. Feasible, and the three repository measures are reproducible today. The three PR-platform measures and the effect of any pilot are untested.

## Commands

```
grep -rn -i "level [0-9]\|hierarchy\|ranked\|trumps\|source-of-truth\|source of truth" (guide, CHANGELOG excluded)
grep -n -i "retak\|re-run\|rerun\|re-take" *.md templates/*.md (guide): no hit
git log --first-parent --format='%h %ad %s' 8062726^..HEAD (adopter): 26 lines
git log --first-parent --merges --oneline 8062726^..HEAD | wc -l: 0
git log --first-parent --format=%s 8062726^..HEAD | grep -cE '^v[0-9]+\.[0-9]+': 9
git cat-file -s <commit>:CURRENT-STATE.md, per first-parent commit
git cat-file -s HEAD:prompts/phase7/<step>-agent-prompt-gpt-codex.md
git grep -n -i "not a ranking\|what the system does\|what it should do\|separate question" -- <five adopter files>: no hit
git log -S'this order decides' -- Docs/planner-start-here.md: 84e8569 2026-11-15
```
