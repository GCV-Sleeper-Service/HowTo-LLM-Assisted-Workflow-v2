# Inventory: forced serial dependencies in the guide (v2.3.1, main at 450c446)

Label: inventory:serialization. Read-only work. Every probe ran in
`/tmp/claude-0/s/983388445139/scratchpad/wf/serialization/`.

## 1. Scope and method

Read in full: `README.md`, chapters `00` to `07`, `CHANGELOG.md`, every file in `templates/`,
`tests/run-tests.sh`, `examples/esp32-gateway/README.md`, `.github/workflows/tests.yml`.

An item is listed only if I looked at the cited line. Line numbers are per file (checked with
`grep -n` or `nl -ba`). Quotes are exact.

Classification test, as given in the task:

- **essential**: needed for "AI output is untrusted until a check defined in advance confirms it"
  (README.md:26, 00-minimum-workflow.md:26) or for "state lives in the repository" (README.md:53).
- **incidental**: a choice of the source project, not required by either rule.
- **essential rule / incidental form**: the rule is essential, but the way the guide implements it
  (one shared file, one line, an absolute count, a fixed number) is what creates the serial
  dependency. This third label is mine. I use it where a binary label would misstate the item.

## 2. What the guide says about parallel work

A search of the guide for `parallel`, `concurren`, `simultan`, `same time`, `team`, `rebase`,
`conflict` (CHANGELOG excluded) returns six lines. Relevant ones:

- README.md:9: "An architect-engineer, or a small team, who wants AI agents to do most of the coding".
- README.md:83, row "Large teams or regulated work": "Ownership, concurrent changes, formal
  requirements and the applicable assurance controls; one state file and a single "next step" need
  rethinking with several teams".
- templates/scope-gate.py:11-12: the base is the merge-base, "recomputed on every run, so a rebase
  needs no manual update".

Findings from that:

1. The guide does not use the word "parallel" and does not claim that steps can run in parallel.
   A claim that the guide "says it was designed for parallel work" is not supported by the text.
   What the text supports: it names "a small team" as audience (README.md:9) and gives that team no
   rule for two steps in flight at once.
2. The guide itself states that "one state file and a single "next step" need rethinking"
   (README.md:83), but only under "several teams". The reproduction in section 4 shows the same two
   mechanisms fail with two branches inside one team.
3. The scope gate is the one mechanism written with a moving `main` in mind (scope-gate.py:11-12,
   tests/run-tests.sh:40-41). Confirmed in section 4: it passes after a sibling merge.

## 3. Inventory

Columns: ID, ref, what is serialized, classification, what would remove the dependency without
losing the essential rule. "Repro" means section 4 shows it.

### A. Files that every step PR must edit

| ID | Ref | What is serialized | Class | Removal note |
| --- | --- | --- | --- | --- |
| S01 | 00-minimum-workflow.md:13 | "The state file, the changelog entry and a three-line note on what changed and what was learned are part of the same PR, not a later one." Even the one-page workflow makes every PR edit two shared files. Repro. | essential rule / incidental form | Keep "record in the same PR". Write it as a per-step file. Build the summary view from those files. |
| S02 | 02-operating-model.md:11 | A PR is done only with "state-file update, changelog entry, session log, consolidated audit, and any edits the next step's prompt needs". Two of the five are shared files, one reaches into the next step. | essential rule / incidental form | Same as S01. Session log and audit are already per-step files (templates/README.md:11). |
| S03 | 03-state-and-continuity.md:31 | "one file at the repository root, updated inside every PR that changes shipped state". One file, all PRs. | essential rule / incidental form | Split facts that change per step from facts that change rarely. Per-step facts go in per-step files. |
| S04 | templates/CURRENT-STATE.template.md:3 | `_Last verified: YYYY-MM-DD - <what was verified...>_`. One line. agent-prompt.template.md:94 makes every step "bump Last verified". Repro: conflict hunk 1. | incidental | Take the date from the last green CI run on `main`, or record verification per target. Do not hand-edit one line per PR. |
| S05 | templates/CURRENT-STATE.template.md:4 | `_Next action: <phase> step <id> - <one line>_`. A single slot. Two open steps each write a different successor. Repro: conflict hunk 1. | incidental | Replace with a list of ready steps, each naming what it depends on, or use the tracker. |
| S06 | templates/CURRENT-STATE.template.md:10-11 | "Current version: X.Y.Z (main at `<short SHA>`)" and "Active phase: <name> (<steps done>/<steps total>)". Repro: version line conflicts; the counter merges cleanly to a wrong value (4/8 after five steps). Inference, not run: a PR cannot know the SHA `main` will have after its own merge. | incidental | Do not store what `VERSION`, tags and `git log` already give. Derive at read time. |
| S07 | templates/CURRENT-STATE.template.md:15 | "What just shipped (last 3 steps)" and line 21 "What's next (next 3 steps)". Rolling windows: every step deletes a row and adds a row at the same place. Repro: conflict hunk 3. | incidental | Generate from the merged-PR list and the plan. |
| S08 | templates/agent-prompt.template.md:94 | Task group N: "`CURRENT-STATE.md`: bump Last verified; What just shipped; What's next; open issues; unimplemented recommendations". Fixes S04 to S07 into every prompt. | essential rule / incidental form | Reduce to "add your step record file". |
| S09 | 04-writing-prompts.md:30 | Skeleton section 6: "all documentation deliverables (state file, changelog, session log, handoff, audit) are task groups here"; line 31 makes them acceptance criteria. | essential rule / incidental form | Same as S08. |
| S10 | templates/setup-and-review.template.md:43 | Reviewer check 8: "Session log, consolidated audit, state file and changelog are in the branch". Review fails a PR that skips the shared-file edits. | essential rule / incidental form | Check for the per-step record instead. |
| S11 | examples/esp32-gateway/README.md:42 | Source rule: branch must contain code, state update, changelog entry, consolidated audit, "next-step handoff edits", all routed, "before the PR may be marked ready". | incidental | It is the source project's rule, quoted as an example. Same note as S01. |
| S12 | templates/decision-log.template.md:3 | "Append at the bottom." with sequential IDs (line 7 `ARCH-001`). 03-state-and-continuity.md:72: every session that makes an architectural choice appends a line. 00-minimum-workflow.md:14 puts it in the minimum workflow. Repro: conflict, and both branches allocated `ARCH-002`. | essential rule / incidental form | One file per decision, or IDs that are not a shared counter (date plus slug). |
| S13 | templates/agent-prompt.template.md:95 | "`<changelog>`: entry under <version>". Both branches insert at the same position. Repro: conflict. | incidental | Per-PR changelog fragment assembled at release, or generate from PR titles. |

### B. Gates that compare against a value another merge changes

| ID | Ref | What is serialized | Class | Removal note |
| --- | --- | --- | --- | --- |
| S14 | templates/agent-prompt.template.md:46-47 | Section 2 gate: "`cat VERSION` / `# Expected: <value from the live-extract table>`"; line 5 "Prerequisite: <version/state that must be on main>"; planning-assumption-audit.md:15 pins the value at production time. Any sibling merge that bumps VERSION fails the gate. Repro. | incidental | Gate on the symbols and files the step needs. Assign the version at merge or tag time. |
| S15 | templates/agent-prompt.template.md:49-50 | "`grep -c '<symbol>' <file>` / `# Expected: <n>`", also line 86 and 04-writing-prompts.md:44-48, 66. An absolute count on a file another step may edit. 04:48 says the form "is stable across merges"; that holds for line shifts, not for a sibling that adds a use. Probe G: count 3, expected 2. Conditional: needs both steps to touch or count the same file. | essential rule / incidental form | Assert presence, absence or a test result. Use counts only in files the step owns. |
| S16 | 02-operating-model.md:10 | A step has "a version tag when it changes shipped behavior". 03-state-and-continuity.md:64 uses the version as step id ("v8.2.1.4 next step is v8.2.1.5"). The id then sits in the PR title (agent-prompt.template.md:117), the tag (:135), the prompt filename (templates/README.md:9) and the changelog heading. Merge order is fixed at planning time; a different order means renaming. | incidental | Give steps stable ids not tied to the version. Assign the version when merging or releasing. |
| S17 | 04-writing-prompts.md:74 | "a version-bump script on the source project touched six source files and regenerated six artifacts". agent-prompt.template.md:60 lists "every file your version-bump / generator tooling touches" in every step's MAY list. Each step PR then changes the same files. | incidental | Bump once per release, or keep the version in one file read at build time. |
| S18 | templates/session-handoff.template.md:9-11 | Snapshot rows "Version on main", "Commit on main (SHA)", "Last verified", written in advance (03-state-and-continuity.md:59 "the state snapshot it was written against"). Any sibling merge makes the snapshot stale. No gate reads it; it becomes a false record. | incidental | Let the agent record the base SHA at dispatch in the section 2 output. Drop the prewritten snapshot. |
| S19 | 05-keeping-the-producer-honest.md:42 | Live-extract block: values pulled at production time; "The prompts may use __only__ values from that table"; committed "as the batch's assumption audit". Values are fixed once per batch; later steps run on a tree earlier steps changed. | essential rule / incidental timing | Extract at execution with the section 2 commands. 04-writing-prompts.md:93 ("grep-at-execution checkpoints") already describes that. |

### C. Single next action and handoff chain

| ID | Ref | What is serialized | Class | Removal note |
| --- | --- | --- | --- | --- |
| S20 | 02-operating-model.md:42 | Loop ends "M --> N[Next step reads CURRENT-STATE + handoff]"; line 48: "the state the next step reads was written inside this step's PR". One step, then the next. | incidental shape | The essential part ("nothing is reconstructed from memory") holds if a step reads `main` at dispatch. |
| S21 | 03-state-and-continuity.md:64 | "The handoff for step N+1 is written or amended *inside step N's PR* if step N discovered anything that changes it." Also line 66, session-handoff.template.md:3 ("Written inside PR #<previous step>"), agent-prompt.template.md:98, 02-operating-model.md:11. Step N+1's input is finished only when PR N is. | incidental | A step names the steps it depends on. A step with none reads `main` only. Discoveries go to the state record, not into another step's file. |
| S22 | templates/session-handoff.template.md:33 | "Open questions for the operator (answer before dispatch)" and line 31 "Context that carries forward to the next step". Dispatch waits on the operator and on the previous step. | incidental | Keep the questions; attach them to the step that raises them. |

Note on S21: 04-writing-prompts.md:11-13 says the producer makes the handoff as part of the bundle;
session-handoff.template.md:3 says it is "Written inside PR #<previous step>". Both cannot be the
first author. I record the two lines; I did not test which one the source project follows.

### D. Batch production and producer gates

| ID | Ref | What is serialized | Class | Removal note |
| --- | --- | --- | --- | --- |
| S23 | 01-before-you-start.md:48 | "Size a phase so its prompt production fits one planning session." Prompts for a phase are made in one session, in advance (05:13 speaks of "batch 1" and "batch 2"). Later prompts are written against a predicted state. Scenario S: step B's gate fails until step A merges. | incidental | Produce each prompt shortly before dispatch against live `main`. |
| S24 | templates/planning-assumption-audit.md:3 | "Committed by the prompt producer with every prompt bundle, before dispatch." Line 25: section 3 lists "Unimplemented items from the previous batch's audit". Batch N depends on batch N-1's audit. | incidental | Route leftovers to issues (the guide's own routing rule, 03:49). Then no batch-to-batch file dependency. |
| S25 | 02-operating-model.md:105 | "Before any phase plan, calendar or batch of prompts, the planning session answers five questions in writing, and the answers are committed with the plan." Once per plan, not per step. | essential | None seen. It is a check defined in advance. It does not serialize steps. |
| S26 | 02-operating-model.md:111 | "A step that rests on an uncited capability is a research step with a decision gate, not an implementation step." Research before implementation (also planning-assumption-audit.md:45, 07-pitfalls.md:20). | essential | None seen. Affects only steps with an unverified capability. |
| S27 | 02-operating-model.md:59-60 | Before dispatch: Medium "Lint + one independent auditor", High "Lint + two auditors from different families, reconciled" (05:47; consolidated-audit.template.md:3, :7 "do not merge/dispatch"). One to three extra sessions before a step can start. | essential rule / incidental count | For low and medium, lint plus CI plus review of the real diff already check the output (04:93, 05:64). Keep pre-dispatch audit for irreversible steps. |
| S28 | 05-keeping-the-producer-honest.md:46 | "the producer drops it into a scratch branch and runs the assembly step and a syntax-only compile". Embedded code is compiled against the tree at production time; a sibling or earlier merge changes that tree. | essential check / dependency from embedding code | Intent style has no embedded code to compile (04:93). |
| S29 | 01-before-you-start.md:60 | Operator duty: "read and approve every prompt that was produced by the prompt producing session". One person before every dispatch. | incidental | A review is one valid check (README.md:26). Tier it: read high-risk prompts; lint and run the rest. Opinion. |

### E. Review pipeline

| ID | Ref | What is serialized | Class | Removal note |
| --- | --- | --- | --- | --- |
| S30 | 06-review-verify-close.md:13-17 | "five reviews per step, in the following sequence": three inline, "After that: two external", the second external is one whose "findings feed the consolidated audit". A fixed order inside every step. | essential rule / incidental count and order | Independent review before merge is the check. Start all reviewers when the PR is ready. Count by risk. |
| S31 | 06-review-verify-close.md:23 | "After the inline reviews land, the coding agent gets a single line instruction" (also setup-and-review.template.md:24-26). A manual operator action per review round. | incidental | Put the instruction in the agent's standing instructions, or script it (06:21 already advises scripting). |
| S32 | 06-review-verify-close.md:33 | Consolidated audit written "after the last review round and before merge" (consolidated-audit.template.md:3; agent-prompt.template.md:116). A commit after the last review on every non-trivial step. If `main` moved meanwhile, S01 to S13 conflicts return at this point. | incidental form | The agent's assessment comment (06:27) already is the audit trail. Keep it as a PR comment. |
| S33 | 02-operating-model.md:62 | "the project runs five reviewers (three inline, two external) on every code step"; 06:21 "30-60 minutes per step" by hand. Operator time per step limits how many steps can be open. | incidental | A recommended default by the guide's own legend (README.md:14). Capacity limit, not an artifact dependency. |

### F. Operator-only decisions

| ID | Ref | What is serialized | Class | Removal note |
| --- | --- | --- | --- | --- |
| S34 | 00-minimum-workflow.md:13 | "You - the human - do the merge; the agent never does." Also 04-writing-prompts.md:114, 01-before-you-start.md:63. | stated premise (README.md:9), not derived from the two rules | None seen inside the guide's premise. Nothing requires it to be one named person. |
| S35 | 04-writing-prompts.md:50-59 | Checkpoint failure: agent posts the template "and does nothing else", "Awaiting operator decision." 02-operating-model.md:23: operator is "The only role allowed to override a checkpoint failure". | essential | None seen for a real mismatch. The false stops caused by S14 and S15 go away with those. |
| S36 | 01-before-you-start.md:58-64 | One operator: approve every prompt, read every review, run every physical test, "decide every merge", "maintain the one file". 02-operating-model.md:23: "The human (You)". No rule for two humans. | incidental | Name an owner per step. The guide's audience line allows a team (README.md:9). |
| S37 | 01-before-you-start.md:62 | "run every test on a physical hardware that an agent cannot run or emulate". | essential where hardware evidence is the check; project-specific | None seen. Applies only where such tests exist. |

### G. Shared deployment targets

| ID | Ref | What is serialized | Class | Removal note |
| --- | --- | --- | --- | --- |
| S38 | 04-writing-prompts.md:115 | "Deployment targets are named in the prompt. The agent deploys to those and nowhere else". With 06-review-verify-close.md:48 ("The agent deploys and posts the raw evidence into the PR") and agent-prompt.template.md:115, every runtime step deploys its branch build to a named target before merge. Two open steps naming the same target overwrite each other. The guide has no reservation rule (a search for lock, reserv, exclusive, queue finds no such rule). Not run: no hardware here. | essential rule / incidental resource | Evidence tied to a build (02:73) is the rule. Use per-branch environments where they exist; otherwise one line that reserves a target. |
| S39 | templates/CURRENT-STATE.template.md:43 | Table column "Deployed build (version / SHA)" per target (03-state-and-continuity.md:40). Each deploying PR edits the same cell before merge. | incidental form | Read the deployed build from the target itself at verification time. |

### H. Freshness measured in steps

| ID | Ref | What is serialized | Class | Removal note |
| --- | --- | --- | --- | --- |
| S40 | 03-state-and-continuity.md:48 | "If `Last verified` is more than one step old, the session runs verification before trusting a single number in it." Also CURRENT-STATE.template.md:41, :78; 07-pitfalls.md:38; 00-minimum-workflow.md:8 ("older than the last change, refresh it first"). "One step old" assumes one line of steps. After a sibling merge, an open branch's state file is by definition older than the last change. | essential rule / incidental unit | Measure against the head commit of `main` or a date. |

### I. Phase level

| ID | Ref | What is serialized | Class | Removal note |
| --- | --- | --- | --- | --- |
| S41 | 06-review-verify-close.md:54 | "Every phase ends with one closure step whose PR contains" seven items (lines 56-62), among them state file re-verified and a KPI row appended. The next phase's assumption audit asks about "the last phase" and "the last postmortem or phase closure" (02:107-108). Phases run one after another. | essential rule (routing, 06:62) / incidental form | Route recommendations when they arise (03:49 already requires it). Then closure is a short check, not a gate. |
| S42 | templates/CURRENT-STATE.template.md:11 | One "Active phase" slot. 02-operating-model.md:9: a phase "has one theme". No provision for two phases open. | incidental | A list of open phases, or drop the slot. |
| S43 | 03-state-and-continuity.md:86 | Restart: "Only after it merges does the next code step go out." (restart-checklist.md:37). Applies only after a long pause. | essential | None seen. Building on unverified state breaks the rule. |
| S44 | 02-operating-model.md:113 | "the superseding line goes into the log first" (03:74; decision-log.template.md:3). Order between a plan and the log. | essential | None seen. It can be the same commit. |
| S45 | 05-keeping-the-producer-honest.md:62 | Freeze rule: no meta-work "until the next code step merges"; line 64 "dispatch the lowest-risk step". Wording assumes one step in flight. | incidental wording | Not a constraint on normal work. Listed for completeness. |
| S46 | 06-review-verify-close.md:85-86 | Calendar: "Multiply remaining steps by the measured days per step". 01:43 "one merged step per 1.4 calendar days"; 01:79 "start from 1 step per 1–2 days". The arithmetic models one stream. | incidental | An assumption, not a gate. Count merged steps per week instead of days per step. |

### J. Workspace

| ID | Ref | What is serialized | Class | Removal note |
| --- | --- | --- | --- | --- |
| S47 | templates/setup-and-review.template.md:10 | Block A: "Confirm the checkout has no unrelated work (git -C <repo path> status --short is empty)"; line 7 "clone the repository once". One `<repo path>`. A second agent in the same checkout must stop (probe W). agent-prompt.template.md:58 keeps the allowed list in `.git`; one clone has one such file. | incidental | Say "one clone or worktree per step". Probe W: in linked worktrees the allowed file is per worktree. |

### Checked and found not serializing

- `templates/scope-gate.py`: base is the merge-base (lines 11-12, 59). Reproduction: after a
  sibling merge and a merge of `main` into the branch, the gate reports the branch's 6 paths only
  and passes.
- Per-step files: prompt, handoff, audit, setup-and-review paths carry the step id
  (templates/README.md:9-13). The session log and audit files of the two branches merged without
  conflict in the reproduction.
- Lint with `--baseline` (lint-prompts-starter.sh:5-7) compares per file and per line; no shared value.
- Self-containedness test (04-writing-prompts.md:107): a prompt plus "the repository and nothing
  else". This is a parallel-friendly rule. S21 works against it.

## 4. Reproduction: two concurrent step PRs with the templates as written

Location: `/tmp/claude-0/s/983388445139/scratchpad/wf/serialization/`
(`build.sh`, `step.sh`, `run1.sh`, `run2.sh`; logs `run1.log`, `run2.log`). git 2.43.0.
`run1-invalid-script-bug.log` is a first run that I discarded: my script did not create a directory.

### Setup and my assumptions

- `CURRENT-STATE.md` is a copy of `templates/CURRENT-STATE.template.md` with placeholders filled;
  line positions unchanged. `Docs/decisions/decision-log.md` is the template with two rows.
  `scripts/scope-gate.py` is the template file. `CHANGELOG.md` has the newest entry first, as the
  guide's own CHANGELOG does. `VERSION` holds `1.0.0`.
- Step A (`1.0.1`, edits `src/a.txt`) and step B (`1.0.2`, edits `src/b.txt`) branch from the same
  `main`. The code files are disjoint.
- Each step performs the deliverables of agent-prompt.template.md:94-97: state file (Last verified,
  Current version, What just shipped, What's next, plus Next action and the steps-done counter in
  the top block), changelog entry, session log file, audit file. Scenario P also appends one
  decision-log line per step.
- Assumption 1: each step bumps `VERSION`. The template does not say so in one sentence. It follows
  from agent-prompt.template.md:46-47, :60, :95, :135 and 02-operating-model.md:10.
- Assumption 2: the section 2 gate is run in the executable form of 04-writing-prompts.md:66. The
  template writes it as `cat VERSION` plus a comment.
- Assumption 3: for "main at `<short SHA>`" each branch wrote the same placeholder text. See S06.

### Scenario P: both steps dispatched at the same time (both prompts expect VERSION 1.0.0)

| Stage | Result |
| --- | --- |
| Section 2 VERSION gate at dispatch, step A | PASS |
| Section 2 VERSION gate at dispatch, step B | PASS |
| PRE-PR scope gate, step A | PASS, 7 changed paths, 7 allowed |
| PRE-PR scope gate, step B (before A merges) | PASS, 7 changed paths, 7 allowed |
| Operator merges step A | clean; `main` VERSION = 1.0.1 |
| `git merge-tree main step-B` | exit 1 |
| `git merge main` on step B | exit 1, "Automatic merge failed" |
| `git rebase main` on step B | exit 1, same four files unmerged |
| Section 2 VERSION gate of step B against new `main` | FAIL (VERSION=1.0.1, expected 1.0.0) |

Conflicts on step B (from `run1.log`):

```
CHANGELOG.md: 1 hunk(s)
CURRENT-STATE.md: 3 hunk(s)
Docs/decisions/decision-log.md: 1 hunk(s)
VERSION: 1 hunk(s)
```

Six conflict hunks in four files, with no overlap in code. The three `CURRENT-STATE.md` hunks are:
lines 3-4 (Last verified, Next action), line 10 (Current version), and the last row of "What just
shipped" together with the first entry of "What's next".

Two results that git does not flag:

- "Active phase: P (4/8)". Base was 3/8. Both branches wrote 4/8, so git merged the line without a
  conflict. After both steps are merged the file says 4/8 while five steps are done.
- Decision log: both branches allocated `ARCH-002`. The conflict shows both lines; the duplicate id
  is for the person resolving it to notice.

Without the decision-log line (`repoP2`, `run2.log`): three files conflict (`CHANGELOG.md` 1 hunk,
`CURRENT-STATE.md` 3 hunks, `VERSION` 1 hunk). This is the exact case the task named.

After resolving by hand and committing the merge on step B, the scope gate passes
("6 changed path(s), 6 allowed"): step A's files are not counted against step B.

What the templates do not cover: the section 2 gate is defined as "Run BEFORE any edit"
(agent-prompt.template.md:43). There is no instruction to re-run it after `main` moves, no
instruction for resolving a state-file conflict, and no rule for which step renumbers. The PR body
of step B keeps the "verbatim §2 output" (agent-prompt.template.md:123) showing a prerequisite
that is no longer `main`.

### Scenario S: prompts produced as a batch in planned order (step B's prompt expects 1.0.1)

```
S2 VERSION gate: FAIL (VERSION=1.0.0, expected 1.0.1)
```

Step B cannot start until step A is merged. This is the serial case stated directly.

So with the VERSION gate as written there are two outcomes and no third: either B's gate is
written against today's `main` and fails once A merges (scenario P), or it is written against the
planned state and fails until A merges (scenario S).

### Probe G: grep-count gate on a file the sibling also edits

`grep -c 'log_event' src/common.txt` is 2 on `main`. Step A adds one call and merges. Step B's
check with expected 2 then reports "CHECKPOINT FAILED (count 3, expected 2)". Conditional on the
two steps sharing that file. It shows that 04-writing-prompts.md:48 ("stable across merges") is
true for line movement only.

### Probe W: one checkout

`git rev-parse --git-path scope-allowed.txt` gives `.git/scope-allowed.txt` in a plain clone, and a
separate path under `.git/worktrees/<name>/` for each linked worktree. In one shared checkout with
another step's uncommitted work, block A step 1 (status must be empty) stops the second agent.

## 5. Counts

47 items (S01 to S47).

- incidental (including "incidental shape", "incidental wording", "incidental form"): 25
  (S04, S05, S06, S07, S11, S13, S14, S16, S17, S18, S20, S21, S22, S23, S24, S29, S31, S32, S33,
  S36, S39, S42, S45, S46, S47)
- essential rule with an incidental form, count, unit, timing or resource: 14
  (S01, S02, S03, S08, S09, S10, S12, S15, S19, S27, S30, S38, S40, S41)
- essential: 7 (S25, S26, S35, S43, S44; plus S28 and S37, which are essential checks that apply
  only under a project condition)
- stated premise of the guide, not derived from the two rules: 1 (S34)

Reproduced by command: S01, S04, S05, S06, S07, S12, S13, S14 (scenarios P and S), S15 (probe G),
S23 (scenario S), S47 (probe W). All other items are from reading the cited lines.

## 6. What this supports and what it does not

Supported by text and by the reproduction:

- With the templates as written, two step PRs that touch disjoint code cannot both merge without
  manual conflict resolution in the shared record files, and the VERSION gate allows only serial
  dispatch.
- Most of the serial dependency comes from the form of the record (single lines, rolling windows,
  shared counters, version as step id), not from the two rules the guide calls mandatory.
- The items I classed essential (S25, S26, S35, S43, S44) do not chain one step to the next.

Not supported, or not tested:

- That the guide claims parallel work. It does not (section 2).
- Behaviour with real boards (S38). I had no hardware.
- How often the source project hit these conflicts. The guide reports "one operator" (README.md:70),
  and with one operator and one step at a time the conflicts do not arise. I did not check the
  adopter repository history for this.
- Whether removing a dependency costs evidence quality. The removal notes are options, each one
  line; none was tried.

Opinion, labeled: the smallest change with the largest effect is to stop hand-editing shared
single-value lines in every PR (S04 to S07, S13, S14, S16). That keeps "state lives in the
repository" and "the record is in the same PR", and removes the conflicts seen in section 4.
