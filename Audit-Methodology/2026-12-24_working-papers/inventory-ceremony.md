# Inventory of required artifacts and steps (ceremony) in the guide v2.3.1

Specialist label: inventory:ceremony. Guide checkout: `/home/user/HowTo-LLM-Assisted-Workflow-v2` at `450c446`. Read in full: README.md, chapters 00 to 07, all 12 files in `templates/`, `tests/run-tests.sh`, `examples/esp32-gateway/README.md`, CHANGELOG.md, `.github/workflows/tests.yml`. Nothing in the guide, audit, input or adopter folders was changed. Probes ran on copies under `/tmp/claude-0/s/983388445139/scratchpad/wf/inv-ceremony/`.

## 1. Method and limits

- Every row cites a file and line that I read. Line numbers were re-checked with `grep -n` or `sed -n`.
- Classification, one primary class per row, chosen in this order:
  - **duplicated**: the same information is required in another artifact, which the note names.
  - **gate-consumed**: a script reads it and can fail. I say who runs the script, because the guide ships no CI job for an adopter (`templates/README.md:15` says to add one; the only workflow in the repository, `.github/workflows/tests.yml`, tests the templates themselves).
  - **human-consumed**: the guide names a reader and a decision. The reader is often an AI role (coding agent, reviewer), not a person.
  - **human-consumed (weak)**: the guide names a reader or a decision only loosely. I added this class so that I do not call something write-only when the guide half-names a reader.
  - **write-only**: the guide names no reader other than the author, and no check.
- 'Opinion' and 'inference' are marked in the notes. Everything else is a quote or a direct reading of the cited lines.
- 'In minimum' says whether chapter 0 (the one-page minimum workflow) also requires the item.
- Limit: this is an inventory of what the guide text and templates require. It does not measure what the adopter project actually does.

## 2. Probes I ran

| Probe | Command (on scratch copies) | Result |
| --- | --- | --- |
| Shipped tests | `bash tests/run-tests.sh` (temp paths redirected to scratch) | `31 passed, 0 failed` |
| 1. Lint on the shipped prompt, handoff and setup templates | `bash templates/lint-prompts-starter.sh` on the three files | exit 0, no output |
| 2. Lint on a prompt with no required section | 3-line file `# step`, blank, `do the thing` | exit 0. The linter has only forbidden-text rules (`templates/lint-prompts-starter.sh:13-22`); the guide's own test uses a 3-line 'clean input' (`tests/run-tests.sh:51`). |
| 3. Scope gate when code changed and no deliverable changed | throwaway repo; `code.c` changed; state file, changelog, session log and audit in the allowed list but untouched | `PASS: every changed path is allowed.` exit 0. Matches the documented rule 'An allowed path does not have to change' (`templates/scope-gate.py:9-10`). |

Conclusion from the probes: no script shipped with the guide checks that a required deliverable (state file update, changelog entry, session log, consolidated audit, handoff, PR body sections) exists or has content. `grep` for those names in `lint-prompts-starter.sh`, `scope-gate.py` and `run-tests.sh` returns nothing. Their presence is checked only by one reviewer row (`templates/setup-and-review.template.md:43`) and one acceptance checkbox (`templates/agent-prompt.template.md:116`).

## 3. Full inventory

### A. Planning output and the three-file prompt bundle (per step)

| ID | Scope / tier | Ref | What it is and who produces it | Class | Note | In minimum |
| --- | --- | --- | --- | --- | --- | --- |
| A01 | step; L M H | `02-operating-model.md:52`; `templates/agent-prompt.template.md:6` | Risk tier per step, set by the planner, written in the prompt header. | human-consumed | Reader and decision named: the tier selects the producer audit and the prompt style (02-operating-model.md:56-60). It does not change the reviewers (02-operating-model.md:62). | no |
| A02 | step; L M H | `04-writing-prompts.md:11`; `02-operating-model.md:21` | Agent prompt file. Prompt producer writes it; the coding agent executes it. | human-consumed | Cost signal: 'Producing the bundle is the most expensive part of a step' (04-writing-prompts.md:15). Skipped in the minimum (00-minimum-workflow.md:21). | no |
| A03 | step; L M H | `templates/agent-prompt.template.md:5`; `04-writing-prompts.md:23` | Header: step id, date, prerequisite version or state on main. | duplicated | The version on main is also required in the §2 gate (agent-prompt.template.md:46-47), the handoff snapshot (session-handoff.template.md:9), the live-extract table (planning-assumption-audit.md:15) and the state file (CURRENT-STATE.template.md:10). Five places. | no |
| A04 | step; L M H | `templates/agent-prompt.template.md:7`; `05-keeping-the-producer-honest.md:48` | Doctrinal precedence line in every bundle. | human-consumed | Reader named (producer and agent, 05:48). The value is one per project, repeated in every prompt. | no |
| A05 | step; L M H | `templates/agent-prompt.template.md:11-18`; `04-writing-prompts.md:23` | Universal execution preamble, five rules, in every prompt. | human-consumed | Same text in every prompt. Rule 3 restates §3; rules 4 and 5 restate the checkpoint stop rule. A per-project constant carried per step. | no |
| A06 | step; L M H | `templates/agent-prompt.template.md:20-23`; `04-writing-prompts.md:24` | Lessons block (L): errata and lessons that apply to this step. | human-consumed | Reader: coding agent. Opinion: overlaps §5, which is also 'derived from past failures' (04-writing-prompts.md:29). | no |
| A07 | step; L M H | `templates/agent-prompt.template.md:27-39`; `04-writing-prompts.md:25` | §1 required reading: ordered file list, each with a reason; branch check. | human-consumed | Reader: coding agent. The branch check repeats Block A step 1 (setup-and-review.template.md:10-13). | partly (00:8, state file plus touched files) |
| A08 | step; L M H | `templates/agent-prompt.template.md:41-54`; `04-writing-prompts.md:26` | §2 pre-implementation verification gate: commands with expected values. | human-consumed | Read by the agent, not by a script: the template writes '# Expected:' comments (agent-prompt.template.md:47,50,53), and 04-writing-prompts.md:66 says such a comment 'cannot fail'. Its VERSION check (agent-prompt.template.md:46-47) pins the prompt to one state of main: where steps bump the version, any other merge before dispatch stops this step (inference). | partly (00:10) |
| A09 | step; L M H | `templates/agent-prompt.template.md:58-61`; `04-writing-prompts.md:27` | §3 MAY list: complete list of files the agent may modify, including tool side-effect files. | human-consumed | Reader: coding agent. No script reads the prompt's list; see A10. | no |
| A10 | step; L M H | `templates/agent-prompt.template.md:58`; `templates/scope-gate.py:46-47` | scope-allowed.txt: the coding agent copies the §3 MAY list into a file under .git. | gate-consumed | scope-gate.py reads only this file (scope-gate.py:46-47, 67-73). The gated agent writes the allow-list the gate reads. Backstop is a reviewer row (setup-and-review.template.md:37). It is also a second copy of A09. | no |
| A11 | step; L M H | `templates/agent-prompt.template.md:63-64`; `04-writing-prompts.md:27` | §3 MUST NOT list: files the agent must not modify. | duplicated | Implied by A09, which says 'complete list; nothing else' (agent-prompt.template.md:58). scope-gate.py does not read it. Opinion: redundant once the MAY list is complete. | no |
| A12 | step; L M H | `templates/agent-prompt.template.md:66-67` | §3 forbidden actions (examples given: interactive deploy, hand-edit generated files, push to main). | duplicated | The template's own examples are once-per-project rules: no interactive deploy (04-writing-prompts.md:101), no push to main (04-writing-prompts.md:114), no hand-edited generated files (02-operating-model.md:21). Also overlaps §5 (A14). | no |
| A13 | step; L M H | `templates/agent-prompt.template.md:69-71`; `04-writing-prompts.md:28` | §4 critical rules subset, numbered. | duplicated | The same list is required in the handoff table 'Critical rules that apply' (session-handoff.template.md:21-24; 03-state-and-continuity.md:60). | no |
| A14 | step; L M H | `templates/agent-prompt.template.md:73-76`; `04-writing-prompts.md:29` | §5 Do-NOT list, specific to the step. | human-consumed | Reader: coding agent. The credentials line (agent-prompt.template.md:76) is a per-project rule, also in 04-writing-prompts.md:103 and Block B row 9. | no |
| A15 | step; L M H | `templates/agent-prompt.template.md:84-90`; `04-writing-prompts.md:30` | §6 task groups, one checkpoint after each, in executable form. | gate-consumed | A shell test that exits 1 (agent-prompt.template.md:86). The agent runs it; no CI runs it. The stop depends on the agent obeying (agent-prompt.template.md:88). | partly (00:10) |
| A16 | step; L M H | `templates/agent-prompt.template.md:100-109` | PRE-PR gate block: scope-gate.py, then the project's lint, preflight and tests. | gate-consumed | Tested by tests/run-tests.sh:71-94 (ran here: 31 passed, 0 failed). Run by the agent, not shipped as a CI job. | partly (00:10, build and tests) |
| A17 | step; L M H | `templates/agent-prompt.template.md:111-117`; `04-writing-prompts.md:31` | §7 acceptance criteria as checkboxes. | human-consumed | Readers: agent, and external reviewers via Block B row 1 (setup-and-review.template.md:36). Copied ticked into the PR body (A34). | yes (00:9) |
| A18 | step; L M H | `templates/agent-prompt.template.md:119-131`; `04-writing-prompts.md:32` | §8 PR description skeleton: five section names. | duplicated | The same five names are listed in Block A step 7 (setup-and-review.template.md:20-21). Fixed text per project. | no |
| A19 | step; L M H | `templates/agent-prompt.template.md:133-136`; `04-writing-prompts.md:33` | §9 post-merge bookkeeping section: tag and close. | gate-consumed | Lint rule L1 reads only its title (lint-prompts-starter.sh:14). Content is constant. The flowchart gives tagging to the operator (02-operating-model.md:41), so the section asks nothing of the agent (inference). | no |
| A20 | step; L M H | `templates/agent-prompt.template.md:140-152`; `04-writing-prompts.md:52-60` | Checkpoint-failure comment template, embedded in every prompt. | human-consumed | Reader: operator ('Awaiting operator decision'). Constant text. Three versions differ: 7 lines in 04-writing-prompts.md:53-59, 9 lines in the template, 5 in examples/esp32-gateway/README.md:23-27. | no |
| A21 | step; L M H | `templates/setup-and-review.template.md:5-22`; `04-writing-prompts.md:12` | Setup-and-review file, Block A: seven setup steps the operator pastes before the prompt. | duplicated | Step 4 restates prompt §1-§2, step 5 restates the branch rule (04-writing-prompts.md:114), step 7 restates §8, the title restates agent-prompt.template.md:117. Step-specific content is the repo path, branch name and title. | no |
| A22 | step; L M H | `templates/setup-and-review.template.md:24-26`; `06-review-verify-close.md:23-25` | One-line assess-then-fix instruction, pasted to the agent after the inline reviews. | human-consumed | 'the same every time' (06-review-verify-close.md:23). Fixed text stored in every step's file. | partly (00:11) |
| A23 | step; L M H | `templates/setup-and-review.template.md:28-47`; `06-review-verify-close.md:29` | Block B reviewer checklist: 10 rows, each answered pass, fail or not applicable with a reason; severity scale. | human-consumed | Readers: the two external reviewers. 7 of 10 rows are fixed text; 3 are step-specific (setup-and-review.template.md:39-41). | no |
| A24 | step; L M H | `templates/setup-and-review.template.md:30` | Risk tier repeated in the Block B header. | duplicated | Third copy of the tier (agent-prompt.template.md:6; session-handoff.template.md:19). No reviewer action depends on it: the review pipeline 'does not change with the risk tier' (06-review-verify-close.md:19). | no |
| A25 | step; L M H | `04-writing-prompts.md:13`; `03-state-and-continuity.md:55`; `templates/session-handoff.template.md:1-3` | Session handoff file, one per step. | human-consumed (weak) | Reader named loosely: 'Next step reads CURRENT-STATE + handoff' (02-operating-model.md:42). The prompt's reading list names only CURRENT-STATE.md (agent-prompt.template.md:37). Two authors are named: the producer (04-writing-prompts.md:13) and the previous step's coding agent (session-handoff.template.md:3). | no |
| A26 | step; L M H | `templates/session-handoff.template.md:5-13`; `03-state-and-continuity.md:59` | Handoff: state snapshot table, five rows. | duplicated | Each row's source is VERSION, git or CURRENT-STATE.md (session-handoff.template.md:9-13). The same values are in the live-extract table (planning-assumption-audit.md:11,15) and the §2 gate. | no |
| A27 | step; L M H | `templates/session-handoff.template.md:15-17`; `03-state-and-continuity.md:57` | Handoff: what the step does and does not do. | duplicated | Opinion: restates prompt §3 and §6 (agent-prompt.template.md:56-67, 78-98) in prose. Not identical text, same information. | no |
| A28 | step; L M H | `templates/session-handoff.template.md:19`; `03-state-and-continuity.md:58` | Handoff: risk tier and why. | duplicated | Same as the prompt header 'Risk: ... - <one-line reason>' (agent-prompt.template.md:6). | no |
| A29 | step; L M H | `templates/session-handoff.template.md:26-29`; `03-state-and-continuity.md:61` | Handoff: risks and mitigations table. | human-consumed (weak) | No decision is named for it. Opinion: overlaps the assumption audit's 'simplest thing that could go wrong' (planning-assumption-audit.md:30-32). | no |
| A30 | step; L M H | `templates/session-handoff.template.md:31`; `03-state-and-continuity.md:62` | Handoff: context that carries forward to the next step. | human-consumed (weak) | Reader is 'the next session' (03-state-and-continuity.md:66). Written before the step runs, then amended by the step's agent (A44). | no |
| A31 | step; L M H | `templates/session-handoff.template.md:33-35` | Handoff: open questions for the operator, answered before dispatch. | human-consumed | Reader and decision named in the heading (operator, dispatch). Not in the chapter's own list of six sections (03-state-and-continuity.md:57-62). | no |

### B. Producer-side checks before dispatch (per step or per batch)

| ID | Scope / tier | Ref | What it is and who produces it | Class | Note | In minimum |
| --- | --- | --- | --- | --- | --- | --- |
| B01 | batch; L M H | `templates/planning-assumption-audit.md:1-17`; `05-keeping-the-producer-honest.md:42` | Assumption audit file with the live-extract table (value, where used, command, output, date). | write-only | 'Prompts may use only values from this table' (planning-assumption-audit.md:17), but no shipped check compares a prompt to it and the audit template has no row for it. Only its author uses it (author-only, not unread). Line 1 says per batch, line 3 says 'with every prompt bundle'. | no |
| B02 | batch; L M H | `templates/planning-assumption-audit.md:19-23`; `02-operating-model.md:92` | Assumption audit §2: unverified assumptions, each labelled in the prompt. | human-consumed (weak) | The label reaches the agent through the prompt. No decision is named. | no |
| B03 | batch; L M H | `templates/planning-assumption-audit.md:25-28`; `02-operating-model.md:108` | Assumption audit §3: unimplemented items from the previous batch's audit. | duplicated | Same information as CURRENT-STATE 'Unimplemented recommendations' (CURRENT-STATE.template.md:47-53), consolidated audit §7 (consolidated-audit.template.md:43-46) and closure item 7 (06-review-verify-close.md:62). | no |
| B04 | batch; L M H | `templates/planning-assumption-audit.md:30-32`; `02-operating-model.md:109` | Assumption audit §4: simplest thing that could go wrong and the checkpoint that catches it. | write-only | No reader other than its author and no check named. 'the answers are committed with the plan' (02-operating-model.md:105). | no |
| B05 | batch; L M H | `templates/planning-assumption-audit.md:34-36`; `02-operating-model.md:110` | Assumption audit §5: what degrades after three weeks unattended. | write-only | No reader other than its author and no check named. The wording (memory, storage, logs, quotas) fits long-running services and devices, not every project (opinion). | no |
| B06 | batch; H (if code embedded) | `templates/planning-assumption-audit.md:38-41`; `05-keeping-the-producer-honest.md:46` | Assumption audit §6: checkbox that embedded code was compiled on a scratch branch. | human-consumed (weak) | Self-attested record of a real mechanical check (B10). Nothing reads the checkbox. | no |
| B07 | batch; L M H | `templates/planning-assumption-audit.md:43-51`; `02-operating-model.md:111` | Assumption audit §7: platform capability table, six columns. | human-consumed | Decision named: an unverified capability 'turns its step into a research step with a decision gate' (planning-assumption-audit.md:45). | no |
| B08 | step; L M H | `05-keeping-the-producer-honest.md:45,47`; `templates/lint-prompts-starter.sh:13-22` | Lint run over the prompt files. | gate-consumed | Five ERROR patterns and one WARN. All are forbidden-text checks. It passes a prompt with no sections at all (probe 2; tests/run-tests.sh:51). | no (00:22) |
| B09 | step; M H | `05-keeping-the-producer-honest.md:47`; `02-operating-model.md:59-60`; `templates/consolidated-audit.template.md:3` | Producer audit of the bundle: one independent auditor at Medium; two from different families, reconciled in one short file, at High. | human-consumed | Verdict FAIL means 'do not merge/dispatch' (consolidated-audit.template.md:7). One extra session at Medium, two plus a reconciliation at High. | no |
| B10 | step; H (if code embedded) | `05-keeping-the-producer-honest.md:46`; `04-writing-prompts.md:91`; `02-operating-model.md:60` | Compile-before-dispatch of embedded code on a scratch branch. | gate-consumed | Mechanical, run by the producer. Needed only because the High tier allows finished code in the prompt. | no |
| B11 | step; L M H | `01-before-you-start.md:60` | Operator reads and approves every produced prompt. | human-consumed | A human gate with no record. The bundle to approve has 22 named blocks: 11 prompt skeleton rows, 3 setup-and-review blocks, 8 handoff headings. | no |
| B12 | step; L M H | `04-writing-prompts.md:105-107` | Self-containedness test before handing over the prompt. | human-consumed (weak) | A mental test; no artifact and no named owner. | no |

### C. Execution and pull request (per step)

| ID | Scope / tier | Ref | What it is and who produces it | Class | Note | In minimum |
| --- | --- | --- | --- | --- | --- | --- |
| C01 | step; L M H | `templates/setup-and-review.template.md:14-16` | Empty bootstrap commit, draft PR, PR URL posted before any work. | human-consumed (weak) | No reader is named for the URL post. Opinion: the operator needs it to trigger reviewers. | partly (00:7, one PR) |
| C02 | step; L M H | `templates/agent-prompt.template.md:122-123` | PR body: pre-implementation verification, verbatim §2 output. | human-consumed | Reader: external reviewers, Block B row 3 (setup-and-review.template.md:38). | no |
| C03 | step; L M H | `templates/agent-prompt.template.md:124-125` | PR body: per-item verification table (item, file, verify command, observed). | duplicated | The session log must also hold 'validation commands and outputs' (agent-prompt.template.md:96). Read by reviewers (Block B rows 1 and 3). | partly (00:12) |
| C04 | step; L M H | `templates/agent-prompt.template.md:126-127` | PR body: §7 acceptance criteria, ticked. | human-consumed | Reader: external reviewers, Block B row 1. A copy of A17 with ticks. | yes (00:12) |
| C05 | step; L M H | `templates/agent-prompt.template.md:128`; `templates/setup-and-review.template.md:21` | PR body: files modified, with the scope-gate output pasted. | duplicated | The PR diff already lists changed files. The pasted PASS line is a claim; Block B row 2 asks the reviewer to compare it with the diff (setup-and-review.template.md:37). | no |
| C06 | step; L M H | `templates/agent-prompt.template.md:129-130` | PR body: round summary table (round, reviewer, findings, action). | duplicated | Same information as the agent's assessment comment (06-review-verify-close.md:27) and consolidated audit §2 and §3 (consolidated-audit.template.md:9-18). Three places. | no |
| C07 | cond; runtime steps | `templates/agent-prompt.template.md:115`; `04-writing-prompts.md:101`; `06-review-verify-close.md:48` | Deployment evidence posted verbatim in the PR body. | human-consumed | Reader: Block B row 7 (setup-and-review.template.md:42). The §8 skeleton has no heading for it (agent-prompt.template.md:121-130). | yes (00:12) |
| C08 | step; L M H | `06-review-verify-close.md:27`; `templates/setup-and-review.template.md:26` | Agent's assessment comment per review round: warranted, not warranted, not actionable, with reasons. | human-consumed | 'part of the audit trail' (06-review-verify-close.md:27). Then copied into C06 and D03. | yes (00:11) |
| C09 | step; L M H | `templates/agent-prompt.template.md:94`; `03-state-and-continuity.md:31` | CURRENT-STATE.md update: Last verified, what just shipped, what's next, open issues, unimplemented recommendations. | human-consumed | 'Read first on every session by every agent' (03-state-and-continuity.md:15). No shipped gate checks that it changed (probe 3). 01-before-you-start.md:64 and 02-operating-model.md:23 give the state file to the operator; the template gives the update to the coding agent. Every PR edits this one file; README.md:83 says one state file needs rethinking with several teams. | yes (00:13) |
| C10 | step; L M H | `templates/agent-prompt.template.md:95`; `02-operating-model.md:11` | Changelog entry. | human-consumed (weak) | Named only as source-of-truth level 7 (02-operating-model.md:78). No session's reading list names it. Overlaps 'What just shipped' in the state file (CURRENT-STATE.template.md:15-19). | yes (00:13) |
| C11 | step; L M H | `templates/agent-prompt.template.md:96`; `02-operating-model.md:11` | Session log: context, changes, validation commands and outputs, stops and recoveries. | duplicated | Outputs duplicate the PR body (agent-prompt.template.md:122-125). Its only reader is 'Investigation only' (03-state-and-continuity.md:19); loading it in execution 'is a defect' (03-state-and-continuity.md:27). No template is shipped. | no (00:13 asks for a three-line note) |
| C12 | cond; when step N changes N+1's assumptions | `templates/agent-prompt.template.md:98`; `03-state-and-continuity.md:64` | Edit of the next step's handoff inside this step's PR. | human-consumed (weak) | Requires step N+1's handoff to exist before step N finishes, and its path to be in step N's MAY list. Ties each step to its successor (inference). | no |
| C13 | cond; when an architectural choice is made | `03-state-and-continuity.md:72`; `templates/decision-log.template.md:3` | Decision-log line: date, id, one sentence, link. | human-consumed | Reader: planning and prompt-production sessions (03-state-and-continuity.md:16). | yes (00:14) |
| C14 | cond; on checkpoint failure | `templates/agent-prompt.template.md:140-152` | Checkpoint-failure comment posted by the agent. | human-consumed | Reader: operator, the only role allowed to override (02-operating-model.md:23). | partly (00:10) |

### D. Consolidated audit of the PR (per non-trivial step)

| ID | Scope / tier | Ref | What it is and who produces it | Class | Note | In minimum |
| --- | --- | --- | --- | --- | --- | --- |
| D01 | step; non-trivial steps | `06-review-verify-close.md:33`; `templates/agent-prompt.template.md:97`; `templates/consolidated-audit.template.md:3` | Consolidated audit file for the PR, written by the coding agent. | human-consumed | 06-review-verify-close.md:33 limits it to non-trivial steps; the prompt template (agent-prompt.template.md:97,116) and Block B row 8 (setup-and-review.template.md:43) require it without condition. Skipped in the minimum (00-minimum-workflow.md:23). Timing: reviewers check it is in the branch, and it is 'completed after the last review round' (agent-prompt.template.md:116), so it is written at least twice and its final version is committed after the last review. | no |
| D02 | step; non-trivial steps | `templates/consolidated-audit.template.md:5-7` | Audit §1: verdict PASS, CONDITIONAL PASS or FAIL. | human-consumed (weak) | Written by the coding agent about its own PR (06-review-verify-close.md:33). The guide does not say the operator reads it before merging. | no |
| D03 | step; non-trivial steps | `templates/consolidated-audit.template.md:9-18`; `06-review-verify-close.md:35` | Audit §2 findings by severity and §3 reviewer assessment table. | duplicated | Third copy of the review findings and their disposition (see C06, C08). | no |
| D04 | step; non-trivial steps | `templates/consolidated-audit.template.md:20-23`; `06-review-verify-close.md:36` | Audit §4: agent's autonomous decisions, classified helpful, harmful or neutral. | human-consumed (weak) | The agent grades its own decisions. For the producer the guide rejects a self-report as 'input, not evidence' (05-keeping-the-producer-honest.md:47). | no |
| D05 | step; non-trivial steps | `templates/consolidated-audit.template.md:25-33`; `06-review-verify-close.md:37` | Audit §5: prompt-quality score, four numbers and a one-line judgment. | human-consumed | 'Track them per phase' (06-review-verify-close.md:40). Feeds the KPI row at closure. | no |
| D06 | step; non-trivial steps | `templates/consolidated-audit.template.md:35-41`; `05-keeping-the-producer-honest.md:68-73` | Audit §6: five process numbers 'for this batch' (producer sessions, audit sessions, fix-cycle PRs, two escape counts). | human-consumed (weak) | Decision named: keep or revert a leaner process (05-keeping-the-producer-honest.md:75). A per-batch figure asked for in every per-PR audit. The coding agent writes the audit (06-review-verify-close.md:33) and does not see producer or audit sessions; the guide names no source for the numbers (inference). 'Fix-cycle PRs' repeats 'Fix cycles' in §5. | no |
| D07 | step; non-trivial steps | `templates/consolidated-audit.template.md:43-46`; `06-review-verify-close.md:38` | Audit §7: recommendations routed. | duplicated | The same routing is required in the state-file update (agent-prompt.template.md:94; 03-state-and-continuity.md:49) and again at closure (06-review-verify-close.md:62). | no |

### E. Review and merge (per step)

| ID | Scope / tier | Ref | What it is and who produces it | Class | Note | In minimum |
| --- | --- | --- | --- | --- | --- | --- |
| E01 | step; L M H (code steps) | `06-review-verify-close.md:15`; `02-operating-model.md:22` | Three inline AI reviews on the PR platform. | human-consumed | Readers: coding agent (06-review-verify-close.md:23-27) and operator (01-before-you-start.md:61). Same count at every tier (02-operating-model.md:62). | one review (00:11) |
| E02 | step; L M H (code steps) | `06-review-verify-close.md:16-17` | Two external whole-PR reviews on other platforms, the second a structured multi-turn review. | human-consumed | Operator triggers and collects by hand: '30-60 minutes per step' (06-review-verify-close.md:21). Skipped in the minimum (00-minimum-workflow.md:23). | no |
| E03 | step; L M H | `02-operating-model.md:41`; `templates/agent-prompt.template.md:133-136` | Operator merges, tags, closes issues. | human-consumed | The human decision the method exists to protect. Tag only 'when it changes shipped behavior' (02-operating-model.md:10). | yes (00:13) |
| E04 | step; L M H | `06-review-verify-close.md:72,77` | Timestamps for wall-clock per step, captured 'when they happen'. | human-consumed (weak) | Feeds a KPI (06-review-verify-close.md:72). No template has a field for them (consolidated-audit.template.md:25-41 has none) and no role is named to record them. The KPI table wants 'Operator hours per step' per phase (CURRENT-STATE.template.md:73). | no |

### F. Per phase and periodic

| ID | Scope / tier | Ref | What it is and who produces it | Class | Note | In minimum |
| --- | --- | --- | --- | --- | --- | --- |
| F01 | phase | `02-operating-model.md:19`; `02-operating-model.md:76` | Phase plan with a risk tier per step. Architect with the operator. | human-consumed | Reader: prompt producer (03-state-and-continuity.md:23). No template shipped. | no (00:20) |
| F02 | phase | `02-operating-model.md:105-111` | Assumption audit: five questions answered in writing, committed with the plan. | human-consumed (weak) | The template has seven sections and says it is committed with every bundle (planning-assumption-audit.md:3). Chapter 2 names the planner (02-operating-model.md:19), the template names the producer. | no |
| F03 | phase | `06-review-verify-close.md:79-89` | Calendar from measured cadence, with stated uncertainty and a fallback calendar. | human-consumed (weak) | Five-step procedure. No reader named. | no |
| F04 | phase | `01-before-you-start.md:48` | Prompt bundles for the phase, sized so that producing them fits one planning session. | human-consumed | 6-12 steps per phase (02-operating-model.md:9) times three files is 18-36 bundle files per phase (arithmetic from the guide's numbers). | no |
| F05 | phase | `06-review-verify-close.md:56` | Closure item 1: issue sweep, every phase issue classified. | human-consumed (weak) | No reader named. | no (00:24) |
| F06 | phase | `06-review-verify-close.md:57` | Closure item 2: plan-versus-delivery comparison and review-findings summary. | duplicated | Summarises the 'preventable review findings' already recorded per step (consolidated-audit.template.md:31). | no (00:24) |
| F07 | phase | `06-review-verify-close.md:58-59` | Closure items 3 and 4: new lessons, critical rules, lint rules; method update (pitfalls list, prompt template). | human-consumed | Feeds the L, §4 and §5 blocks of later prompts. Adds lessons and critical rules each phase; 05-keeping-the-producer-honest.md:56 expects the number of prose rules to go down. | no (00:24) |
| F08 | phase | `06-review-verify-close.md:60` | Closure item 5: state file re-verified. | duplicated | Every step already bumps 'Last verified' (agent-prompt.template.md:94) under the freshness rule (03-state-and-continuity.md:48). | no (00:24) |
| F09 | phase | `06-review-verify-close.md:61`; `06-review-verify-close.md:68-75` | Closure item 6: KPI row (six KPIs) and the models and tools used. | human-consumed | 'checked at every phase closure' (07-pitfalls.md:34). Five overlapping metric lists exist: 06:68-75 (6), consolidated-audit §5 (4) and §6 (5), CURRENT-STATE.template.md:69-74 (4), 07-pitfalls.md:36-38 (3). | no (00:24) |
| F10 | phase | `06-review-verify-close.md:62` | Closure item 7: every recommendation routed. | duplicated | Third statement of the routing rule (03-state-and-continuity.md:49; consolidated-audit.template.md:43-46). | no (00:24) |
| F11 | periodic | `06-review-verify-close.md:50` | Weekly scripted health sample committed next to the state file. | write-only | No reader and no check named. Applies to long-running systems only. | no |

## 4. Counts

### 4.1 Rows by class

| Class | Per step (scope step, cond, batch) | Per phase and periodic | All |
| --- | --- | --- | --- |
| duplicated | 17 | 3 | 20 |
| write-only | 3 | 1 | 4 |
| gate-consumed | 6 | 0 | 6 |
| human-consumed | 29 | 4 | 33 |
| human-consumed (weak) | 13 | 3 | 16 |
| Total | 68 | 11 | 79 |

Gate-consumed per-step rows: 6 of 68 (A10, A15, A16, A19, B08, B10). The other 62 depend on a reader or on nobody. Qualifications on the 6:
- A10 (scope-allowed.txt): the list is written by the agent that the gate checks. Adding a path to that file makes the gate pass (`tests/run-tests.sh:30-31`).
- A15 (checkpoints) and A16 (PRE-PR block): run by the coding agent in its own session. Stopping depends on the agent obeying the prompt.
- A19 (§9): the linter reads only the section title.
- B08 (lint): forbidden-text patterns only. Five ERROR rules and one WARN rule in the starter (`templates/lint-prompts-starter.sh:13-22`). README.md:66 and `templates/lint-rules-starter.md:17` list seven source-project rules; L7 is not in the starter script.
- B10 (compile before dispatch): only at High tier with embedded code.

Of the in-PR deliverables and PR-hosted texts (C02 to C11, D01 to D07), none is read by a shipped script.

### 4.2 Documents written or updated for one step

Counting rule: one count per file or PR-hosted text that someone must write or update for a single code step. Reviewer outputs are counted separately.

| Document | Low | Medium | High | Ref |
| --- | --- | --- | --- | --- |
| Agent prompt | 1 | 1 | 1 | `04-writing-prompts.md:11` |
| Setup-and-review prompt | 1 | 1 | 1 | `04-writing-prompts.md:12` |
| Session handoff | 1 | 1 | 1 | `04-writing-prompts.md:13` |
| Assumption audit with live-extract table | 1 (a) | 1 (a) | 1 (a) | `templates/planning-assumption-audit.md:1-3` |
| Producer audit of the bundle | 0 | 1 | 1 (b) | `05-keeping-the-producer-honest.md:47` |
| scope-allowed.txt | 1 | 1 | 1 | `templates/agent-prompt.template.md:58` |
| PR body (five sections) | 1 | 1 | 1 | `templates/agent-prompt.template.md:121-130` |
| CURRENT-STATE.md update | 1 | 1 | 1 | `templates/agent-prompt.template.md:94` |
| Changelog entry | 1 | 1 | 1 | `templates/agent-prompt.template.md:95` |
| Session log | 1 | 1 | 1 | `templates/agent-prompt.template.md:96` |
| Consolidated audit of the PR | 1 (c) | 1 (c) | 1 (c) | `templates/agent-prompt.template.md:97`; `06-review-verify-close.md:33` |
| Agent assessment comment (one per review round) | 1+ | 1+ | 1+ | `06-review-verify-close.md:27` |
| **Total** | **11** (9 to 11) | **12** (10 to 12) | **12** (10 to 14) | |

- (a) `templates/planning-assumption-audit.md:3` says 'with every prompt bundle'; its title (line 1) and its path in `templates/README.md:12` say per batch. If per batch, subtract 1 and share it across the batch.
- (b) Two auditor sessions, 'reconciled in one short file' (`05-keeping-the-producer-honest.md:47`). The guide does not say whether each auditor's own output is also kept. If it is, add 2.
- (c) `06-review-verify-close.md:33` requires it for 'any non-trivial step'; the prompt template and Block B row 8 list it without condition. If a Low step is trivial, subtract 1.
- Plus, when their condition holds: edit of the next step's handoff (C12), decision-log line (C13), checkpoint-failure comment (C14), deployment evidence (C07). At High tier for risky changes: a rollback path with evidence that it was exercised once (`04-writing-prompts.md:117`).
- Plus reviewer outputs on a code step, same at every tier: 5 (3 inline, 2 external) (`02-operating-model.md:62`; `06-review-verify-close.md:13-17`).
- The minimum workflow (chapter 0) for comparison: done definition and acceptance criteria, PR body evidence, state file update, changelog entry, a three-line note, a decision-log line when a decision was made, one review and the agent's assessment (`00-minimum-workflow.md:7-14`). That is 5 to 6 documents and 1 review.

### 4.3 Named blocks to fill for one Low-tier step

| Document | Blocks | Counted from |
| --- | --- | --- |
| Agent prompt | 11 | skeleton rows 0, L, 1-9 (`04-writing-prompts.md:23-33`) |
| Setup-and-review | 3 | Block A (7 steps), one-line instruction, Block B (10 rows) (`templates/setup-and-review.template.md:5,24,28`) |
| Session handoff | 8 | H2 headings in `templates/session-handoff.template.md` |
| Assumption audit | 7 | H2 headings in `templates/planning-assumption-audit.md` |
| PR body | 5 | `templates/agent-prompt.template.md:122-130` |
| CURRENT-STATE update | 5 | fields named in `templates/agent-prompt.template.md:94` |
| Changelog | 1 | `templates/agent-prompt.template.md:95` |
| Session log | 4 | elements named in `templates/agent-prompt.template.md:96` |
| Consolidated audit of the PR | 7 | sections 1-7 of `templates/consolidated-audit.template.md` (section 8 only when two auditors ran) |
| Assessment comment | 1 | `06-review-verify-close.md:27` |
| **Total** | **52** | |

Medium and High add the producer audit of the bundle (the template does not say which of its 8 sections apply to a bundle; section 3 is marked 'for PRs').

### 4.4 Sessions per step, as the guide states them

| Role | Sessions per step | Ref |
| --- | --- | --- |
| All LLM sessions, one merged runtime-code step (source project, operator's estimate) | 7-8 | `01-before-you-start.md:43` |
| Operator time per step | 1.5-3 h estimate; KPI target 3 h or less | `01-before-you-start.md:43`; `06-review-verify-close.md:72` |
| Reviewers, code step, every tier | 5 (3 inline + 2 external) | `02-operating-model.md:22,62`; `06-review-verify-close.md:13-17` |
| Reviewers, documentation-only step (source project) | 3 inline | `02-operating-model.md:62` |
| Producer auditors | Low 0, Medium 1, High 2 | `02-operating-model.md:58-60`; `05-keeping-the-producer-honest.md:47` |
| Coding agent | 1 implied ('Executes one prompt on a branch') | `02-operating-model.md:21` |
| Planner and prompt producer | separate sessions; no per-step number given; a phase's prompt production is sized to one planning session | `02-operating-model.md:25`; `01-before-you-start.md:48` |
| Review orchestration by the operator | 30-60 minutes per step | `01-before-you-start.md:54`; `06-review-verify-close.md:21` |

- The guide gives no breakdown of the 7-8 by role. My derivation from the rows above: 1 coding + 5 review + 0, 1 or 2 audit = 6, 7 or 8 LLM sessions at Low, Medium, High, before any share of the planner and producer sessions. That is consistent with '7-8'.
- Operator hand-offs in one step, read from the text (my list, the guide does not count them): approve the bundle (`01-before-you-start.md:60`); paste Block A, then the prompt (`templates/setup-and-review.template.md:3,5`); paste the one-line instruction after the inline reviews (`06-review-verify-close.md:23`); trigger two external reviewers on other platforms with Block B (`06-review-verify-close.md:16`); read every review (`01-before-you-start.md:61`); merge, tag, close (`02-operating-model.md:41`).
- Ambiguity that affects the guide's own KPI: `06-review-verify-close.md:75` sets the verification-to-production target at 2:1 sessions or less and the red flag at 5:1 or more. `07-pitfalls.md:36` defines the ratio as 'sessions spent on audits and methodology divided by sessions spent on steps that merge code'. If the five code reviews count as verification, the default pipeline is 5:1 to 7:1 per step by construction. If they do not count, the name of the KPI is misleading. The guide does not say which.

## 5. What the inventory shows

Facts first, opinion marked.

1. **Few items are machine-checked.** 6 of 68 per-step rows are gate-consumed, and none of them checks a deliverable. The guide's own position is that rules should be 'enforced by a linter instead of written as prose' (`README.md:50`).
2. **Review findings are recorded three times**: the assessment comment (C08), the PR body round summary (C06) and consolidated audit sections 2 and 3 (D03).
3. **Recommendation routing is recorded four times**: the state file table (C09), consolidated audit section 7 (D07), assumption audit section 3 (B03) and closure item 7 (F10).
4. **The version on main is written in five places per step** (A03). The risk tier is written in three (A01, A24, A28). The critical rules subset in two (A13).
5. **The session log duplicates the PR body and has one named reader, 'Investigation only'** (C11). The guide ships no template for it.
6. **Per-project constants are carried in every step's files**: the five-rule preamble (A05), the precedence line (A04), the failure-comment template (A20), the §8 skeleton (A18), most of Block A (A21), 7 of 10 Block B rows (A23), the one-line review instruction (A22), §9 (A19). Opinion: these belong in one project file such as `AGENTS.md`, which the guide already requires (`templates/README.md:19`), and a per-step prompt would then hold only what is specific to the step.
7. **The live-extract table has no independent reader** (B01). The guide calls it a gate (`04-writing-prompts.md:84`), but nothing compares a prompt to it.
8. **The consolidated audit is self-written and written twice** (D01, D02, D04). The coding agent grades its own decisions, and the final version lands after the last review.
9. **Five metric lists overlap** (F09), and one of them (D06) asks the coding agent for numbers it cannot observe (inference).
10. **The handoff has two named authors and no explicit place in the agent's reading list** (A25). `03-state-and-continuity.md:18` says coding agents and reviewers read the bundle; `03-state-and-continuity.md:25` gives the review budget as 'layer 1 plus the diff plus the checklist', which leaves the handoff out.
11. **Items that tie a step to its neighbours** (relevant to the claim that the method runs as a waterfall): the prerequisite version in the header and in the §2 gate (A03, A08); the next step's handoff edited inside this step's PR (C12); one state file with one `Next action` line edited by every PR (`templates/CURRENT-STATE.template.md:4`; C09). The guide itself says 'one state file and a single "next step" need rethinking with several teams' (`README.md:83`).
12. **Items whose wording assumes a device or long-running service**: assumption audit section 5 (B05), the weekly health sample (F11), 'Deployment targets (name → address → deployed version and commit)' in the handoff (`templates/session-handoff.template.md:12`), 'full-length, smallest target' in Block B row 7 (`templates/setup-and-review.template.md:42`). README.md:75-85 says such evidence must be adapted and that these are 'adaptation notes, not results'.
13. **The guide's own cost signals**: 'Producing the bundle is __the__ most expensive part of a step' (`04-writing-prompts.md:15`); 'Three prompt files and a fixed review pipeline cost more than the change' for prototypes and scripts (`README.md:82`); with every step treated as high, 'verification effort reached roughly ten times production effort' (`02-operating-model.md:64`).

## 6. Not verified

- Whether the adopter project produces all of these per step. Out of scope for this task.
- The source-project figures (7-8 sessions, 1.5-3 h, 30-60 minutes). The guide labels them as the operator's estimates (`01-before-you-start.md:43`; `README.md:59`). I did not check them.
- Whether an adopter's own CI checks deliverable presence. The guide ships no such check; an adopter can add one.
