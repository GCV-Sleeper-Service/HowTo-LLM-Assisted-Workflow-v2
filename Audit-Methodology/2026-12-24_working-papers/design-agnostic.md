# Design proposal for v3 of the guide: project-agnostic first

Label: design:agnostic. Date: 2026-12-24. Guide read at `450c446` (v2.3.1, `main`), read-only. Adopter read at `4f7384f`, read-only. Scratch: `/tmp/claude-0/s/983388445139/scratchpad/wf/design-agnostic/`.

This is one specialist's proposal from one angle. It is a proposal, not a result: no project has run it. Section 12 lists what no source observed.

References: `04:64` is chapter file `04-...md`, line 64. `template` = `templates/agent-prompt.template.md`; `setup` = `templates/setup-and-review.template.md`; `state` = `templates/CURRENT-STATE.template.md`; `audit` = `templates/consolidated-audit.template.md`; `handoff` = `templates/session-handoff.template.md`; `assume` = `templates/planning-assumption-audit.md`; `lint.sh` = `templates/lint-prompts-starter.sh`; `lint.md` = `templates/lint-rules-starter.md`; `tREADME` = `templates/README.md`. K ids are clusters of the reconciliation report. RS-, PF-, GT-, R- and N- ids are Carbon claims as verified in `verify-carbon-text.md` and `verify-carbon-repro.md`. S ids are rows of `inventory-serialization.md`; AC ids are rows C01 to C33 of `inventory-agent-constraints.md`; "class a" to "class g" are the classes of `inventory-applicability.md`.

## 1. What I read and what I checked myself

Read in full: the guide (README, chapters 00 to 07, all templates, the examples README), both reconciliation files, Carbon-2, both Claude-2 files, the playbook, and the four inventories. Carbon-1 I read through its verified claim list and the two verify reports, not line by line. I did not read other branches or `/home/user/Planning-Workflow`.

Commands I ran (all in the scratch folder, on copies or throwaway repositories):

| Probe | What | Result |
| --- | --- | --- |
| T | `bash tests/run-tests.sh` on a copy of `templates/` and `tests/` | 31 passed, 0 failed |
| G1 | `grep -n -i 'parallel\|concurren'` over README, chapters, templates | one hit: README:83 ("concurrent changes", row for large teams) |
| L | literal lines in templates: template:46, :117, :136; setup:14, :37, :42; assume:11, :15; state:63-64 | all present as fixed text, as the applicability inventory says |
| W | `wc -w README.md 0*.md` | 12,469 words; chapter 0 is 531 |
| P-lean | two step branches from one `main`; each changes its own code file and adds its own per-step file `steps/<id>.md`; A merges first | B merges clean (`git merge-tree` exit 0); scope gate on B passes with 2 paths |
| P-v231 | same, but both steps also edit line 3 of the state file and insert a changelog entry at the head | conflict in `CHANGELOG.md` and `CURRENT-STATE.md`, exit 1 |
| P-fact | one step edits one fact line of the state file, the sibling edits none | sibling merges clean |
| P-anc | precondition written as `git merge-base --is-ancestor <prerequisite commit> main` | exit 0 before and after a sibling merge; exit 1 when the prerequisite commit is not on `main` |
| P-dir | scope gate with `src/` in the allowed list and a new file `src/new.txt` | FAIL, exit 1 (exact paths only) |
| P-self | the same path appended to `.git/scope-allowed.txt` | PASS, exit 0 |
| P-log | two branches each append one row to the decision log | conflict, exit 1; with `Docs/decision-log.md merge=union` in `.gitattributes` both rows merge, exit 0 |
| P-empty | `lint-prompts-starter.sh` with both rule arrays set to `()` | runs, exit 0 (bash 5.2.21 only; older bash not tested) |
| A | adopter `AGENTS.md` headings; decision-log rows PLAN-023, -044, -045, -046, -066 | `AGENTS.md:137` "Code Review Checklist", `:165` "PR Description Standards"; the five rows exist at decision-log lines 65, 86, 87, 88, 109 |

Everything else in this report rests on the guide text at the cited line or on a report under `OUT/`, named where used. Where I rely on another report's probe and did not rerun it, I say so.

## 2. Thesis

The guide already contains a domain-neutral kernel. It is chapter 0 (531 words, no source-project narrative by the applicability inventory's count, one inventory item) plus sections 2.5 to 2.7, the checkpoint rule of 4.3, 4.5 and 4.9. Chapters 1 to 6 and the templates then wrap that kernel in the source project's own practice: a version file bumped per step, fragment assembly, three inline plus two external reviewers, device evidence, KPI targets, lint rules for that project's incidents, and a serial chain of one step at a time. 36 of the 122 inventoried obstacles sit in `templates/`, which adopters copy, and several are fixed text.

Proposal: v3 states the kernel once, in neutral terms, and makes it the Low tier. Medium and High add named items to it. Every source-project practice becomes a filled-in example under `examples/esp32-gateway/` or goes. Templates keep placeholders and lose every literal. A step then owns its own files, so two steps with no declared dependency can be in flight together.

Opinion: most of the gain comes from deleting per-step documents and shared-file edits, not from new mechanisms. By my count from the proposal a code step needs 3 texts at Low and Medium and 4 at High, against 11, 12 and 12 in v2.3.1 (`inventory-ceremony.md` section 4.2). That count is a design count, not a measurement.

## 3. Principles

1. The kernel is what a web service, a library, a data pipeline and firmware all need. Everything else is an example or an add-on by tier.
2. A rule states its mechanism in one line. The incident that taught it lives in `examples/`, linked.
3. Templates hold placeholders, never a literal from the source project.
4. A check is written and committed before the work, can fail, and cannot be edited by the party it checks.
5. A step owns its files. A shared file changes only when a fact it records changes.
6. The agent is free on reversible work inside its branch. It stops on a false precondition and before an irreversible or outward-facing action.
7. One home per text and per number. Delete before adding; a new item names what it replaces.

Principle 4 is the one non-negotiable rule (README:22-26, 00:26) with "defined in advance" made checkable. Principles 6 and 7 take the usable part of the playbook (its 0.7, its IV.3 and its III.2 source 4), not the playbook itself.

## 4. The kernel

Thirteen rules. Each is already in the guide; the right column says where. Nothing in this table is new, except the wording "cannot be edited by the party it checks" in N2, which generalises K17 and 00:10.

| # | Kernel rule, neutral form | Where the guide states it today |
| --- | --- | --- |
| N1 | Nothing an AI produced is used until a check defined in advance has confirmed it. | README:22-26; 00:26 |
| N2 | "Done" is written as commands with expected results before the work starts. The worker cannot edit those checks. | 00:7; 00:9; 04:66; 00:10 |
| N3 | One change, one branch, one change request. A human merges. | 00:7; 00:13; 04:114 |
| N4 | State is what is committed. Memory and chat are hints. When sources disagree, the question decides the authority. | README:53; 03:7; 03:94-98; 02:70-82 |
| N5 | A prompt's assumptions about the base are commands that can fail. A failed precondition stops the agent; the human decides. | 04:26; 04:64; template:43 |
| N6 | Evidence comes from running the thing, names the commit it ran, and travels with the change. | 00:12; 02:73; 06:46-49 |
| N7 | Someone other than the author reviews. Depth follows the risk tier, set in advance. The author assesses each finding before fixing. | 00:11; 06:27; 02:50-64 |
| N8 | Irreversible and outward-facing actions belong to the human or need a rehearsed rollback. Least privilege, named targets, named instruction sources, no secrets in text. | 04:103; 04:111-118 |
| N9 | Every fact embedded in a prompt is a liability: extract it live, check it at execution, anchor by symbol. | 04:78-87 |
| N10 | Confirm what before explaining why. Label what is unverified. Before a plan, answer the assumption questions; a capability claim cites current documentation. | 02:86-95; 02:103-113 |
| N11 | What a session learns is routed in the same change: a decision to the decision log, a recommendation to the tracker, a changed fact to the state file. | 02:11-13; 03:49; 03:72-74 |
| N12 | Add a mechanical check when a defect class recurs and delete the prose it replaces. Freeze method work when process, not code, holds a phase up. | 05:54; 05:62; lint.md:34 |
| N13 | After a pause, reconcile repository, documents and the last conversation before any code step. | 03:76-86 |

Tiers on top of the kernel (replaces the escalation table 00:16-24 and the examples column of 02:56-60; the criterion wording is mine and needs the author):

| Tier | Criterion | Adds to the kernel |
| --- | --- | --- |
| Low | Undone by reverting the commit. | Nothing. Low is the kernel: one task prompt, one record, at least one independent review. |
| Medium | Changes an interface or behaviour that other work relies on; still undone by a revert. | One independent read of the prompt before dispatch. The project's Medium reviewer count. |
| High | Not undone by a revert: data migration, boot or start-up path, auth, a production target (02:60). | Independent audit of the prompt, at most two rounds. Prescribed code allowed, run through the project toolchain first (05:46). Rollback rehearsed, output in the record (04:117). The project's High reviewer count. |

This settles which path a small change takes in a full-method project (Claude-2 C12, K38): the same path, at Low.

## 5. Source-project practice: the neutral mechanism under each, or drop

Tier-1 and tier-2 items of the applicability inventory, grouped. "Examples" means: the text moves to `examples/esp32-gateway/` as the source project's filled-in choice.

| Class | Source-project rule (ref) | Neutral mechanism that stays | Where the practice goes |
| --- | --- | --- | --- |
| a | Device evidence: binary size against its partition (06:48); "full-length, smallest target" (setup:42); clean build before and after deploy (04:101); weekly committed sample (06:50) | N6: evidence exercises the acceptance criterion as written and names the commit. Deploy commands are non-interactive and bounded. | Examples |
| a | Target address rows as fixed text (assume:11; handoff:12; state:43) | A step that deploys names its targets (04:115). The state file lists deployment targets if the project has any. | Placeholder rows; filled example in Examples |
| a | Planning question 4, "three weeks of running unattended" (02:110; assume:36) | Ask what degrades over time, where the product runs continuously; otherwise "not applicable". | Reword in place |
| a | Operator runs physical hardware tests (01:62; 02:23) | The human does the checks an agent cannot run. | Reword in place |
| b | `cat VERSION` gate (template:46-47); version row (assume:15; handoff:9) | N5: a precondition that the step's prerequisites are on the target branch. | Placeholder; the VERSION form in Examples |
| b | A version tag per behaviour-changing step, version as step id (02:10; 03:64; template:135) | A step has a stable id. The project versions at release. | Examples |
| b | Version-bump tool side effects in every scope list (template:60; 04:27; 04:74) | A scope list covers the side effects of any tool the step must run. | Reword in place |
| c | Fragments plus assembly step plus identity check as the preferred structure (01:35; 07:11) | Keep files small enough that the agent edits them reliably; split with the language's own modules; the signal is your own partial edits (01:31). | Examples, with the reason it was needed there |
| c | Generated-file lines as fixed text (01:74; 02:21; state:63-64; setup:37; template:61; 04:69; L6) | If the project has generated files, nobody edits them by hand and a build check proves it. | One conditional line; the rest to Examples |
| d | Five reviewers, 3 inline plus 2 external, same at every tier (02:22; 02:38; 02:62; 06:13-21) | N7. | Examples |
| d | `Fixes #N`, DRAFT PR, `.github/copilot-instructions.md` (template:117, :136; setup:14; tREADME:19) | A change links to its tracked item; work is visible on a branch from the start; reviewer instructions live in the repository. | Placeholders |
| d | "Coding runs on mid-tier models ... the prompt ... does the reasoning" (01:47) | None found. No evidence in the guide (AC-C26). | Drop |
| e | Step N edits step N+1's handoff or prompt (03:64; handoff:3; template:98; 02:11) | A step reads committed state at dispatch. What it discovers is routed by N11. | Drop |
| e | One state file with fields every PR rewrites (state:3-4, :10-11, :15-25; template:94) | N4 and N11: a change updates the fact it changed. | Drop the rolling fields |
| e | Prompts for a phase produced in one session (01:48) | Produce a prompt when its step's dependencies have merged. | Reword (reconciled change 14) |
| e | Operator pastes Block A and a fixed review line per step (setup:5-26; 06:23) | The agent takes its routine from the project instruction file. | Once per project |
| f | KPI targets and red flags (06:66-75); "6-12 steps" (02:9); "1 step per 1-2 days" (01:79); "about 150 lines" (05:58); 60/85/92 % (01:52) | Record the measure and its trend; set thresholds from your own baseline. | Examples, labelled as the source project's numbers |
| g | Section 5.1 and the F-1 to F-8 table (05:11-30); seven callouts; incident clauses inside rule sentences | One line of mechanism per rule (05:54 extended from linted rules to all rules). | Examples |
| g | Lint rules L1 to L7 as shipped defaults (lint.sh:13-22; lint.md:5-17) | N12: the mechanism ships; a rule is added after a recurrence. | Examples |
| g | Lessons, errata, numbered critical rules and Do-NOT slots in every prompt (template:20-23, :69-75) | Project invariants live once in the project instruction file; a prompt names only what is specific to the step. | Once per project |

Size of the move, from `inventory-applicability.md` section 3 (not recounted by me): source-project narrative is 13.8 % of the 12,489 chapter and README words by the marked-sentence count and 22.2 % by the judged count.

## 6. Keep

| Item | Why |
| --- | --- |
| The one rule (README:22-26; 00:26) | Hard constraint; every other rule is derived from it. |
| Chapter 0's eight rules as the spine | Neutral already: one inventory item, no incident words. |
| Human merge, protected target branch, section 4.9 | The irreversible group (AC-C11 to C15, C29); the applicability inventory found 4.9 free of source terms. |
| Precondition gate with stop (04:26; template:43) | The stop is consistent here: a failed precondition means the prompt is wrong (AC-C06). |
| Executable acceptance criteria and evidence from the running system, tied to a build (00:9; 00:12; 02:73) | This is N1 in practice. |
| Truth-seeking rules and source authority (02:66-95) | Neutral; 02:70 already scopes the ranking. |
| Plan-level assumption audit and capability citations (02:103-113) | A check defined in advance on the plan; does not serialize steps (S25, S26). |
| Decision log, routing of recommendations, the in-PR rule (03:72-74; 03:49; 02:11-13) | Carries state between sessions without a handoff chain. |
| Risk tiers, intent-and-acceptance as the default style, toolchain check for prescribed code (02:50-64; 04:93; 05:46) | The guide's own lever for verification cost; no data supports retiring the prescriptive style (R7a). |
| Restart protocol, freeze rule, rule budget, `scope-gate.py` and its tests (03:76-90; 05:52-64) | Neutral; the gate has no inventory item and tolerates a moved `main` (P-lean). |

## 7. Drop

Each row: what leaves the kernel and the templates, where it is in the guide, what it resolves, what is lost and what still catches it.

| # | Drop | Guide refs | Resolves | Lost, and what still catches it |
| --- | --- | --- | --- | --- |
| D1 | The `VERSION` gate literal and the per-step version and tag. Version is set at release. | template:46-47, :135; assume:15; handoff:9; 02:10; 03:64 | K34, K21, PF-2.1, R6b, S14, S16, class b | The visible "main is where I expect" signal. The prerequisite precondition, symbol checks and a green build still stop on a wrong base. Evidence is anchored by commit (02:73). |
| D2 | The session handoff as a file, and step N editing step N+1's handoff or prompt. | 03:53-68; 04:13; template:98; 02:11 (last clause); handoff:1-35; tREADME:10 | K22, PF-3b, R1b, S18, S21, S22, Claude-2 C5 | The risk table and the operator questions. They become two optional header lines of the prompt. 04:107 already requires the prompt to suffice alone. |
| D3 | Setup-and-review as a per-step file. Block A and the fixed Block B rows are written once in the project instruction file. | setup:5-22, :34-47; 04:12; tREADME:13 | K35, K04, ceremony finding 6, class d (setup:14), class a (setup:42) | A checklist keyed to the step. Reviewers read the prompt's scope and acceptance criteria (reconciled change 6) plus the project checklist. |
| D4 | The coding agent's consolidated audit of its own PR: verdict, self-grades, score, per-batch numbers. | 06:31-40; audit:5-7, :20-41; template:97, :116; 02:11; setup:43 | K13, K04, K18, K55, GT-4.3b, ceremony finding 8 | One collected view of findings. Dispositions stay in the assessment comment (06:27); an unfixed high finding goes to the operator (S4 below); numbers move to closure (change 16). |
| D5 | The session log as a second record beside the PR body. | template:96; 02:11; 04:30; setup:43 | GT-4.3a, ceremony finding 5 | A record inside git. The project chooses one home for the record: the change request body or one file in the branch (open decision 2). |
| D6 | The per-bundle live-extract table and the "pre-batch" sections of the assumption audit. | assume:5-17, :25-28, :38-41; 05:42 (table clause) | K30, K21, S19, S24, ceremony finding 7 | A list of extracted values. Nothing read it. Each embedded value keeps a precondition that can fail at execution (04:85). |
| D7 | State-file fields that every PR rewrites: next action, version and SHA, steps-done counter, last three and next three steps, recently resolved, unimplemented recommendations. | state:4, :10-11, :15-25, :33-37, :47-53; template:94; 03:36-37, :41 | K34, K32, K53, K52, PF-2.1, GT-4.2b, S04 to S08, N-04 | "Where things stand" in one file. It is read from the target branch's log, the plan and the tracker. A session without a shell needs the operator to paste them. |
| D8 | The fixed five-reviewer pipeline as the method's rule. | 02:22; 02:38; 02:62; 06:13-21; 00:23 | K14, K15, class d | Defects that only one of five reviewers caught (01:52, unmeasured). The project's High count can stay at five. |
| D9 | Fragment assembly as the preferred structure, and generated-file lines as fixed template text. | 01:35; 01:74; 02:21; 04:69; 07:11; state:63-64; setup:37; template:61 | RS-4.1, RS-4.2, R8c, class c | Nothing for a project without generated files. With them, one conditional line and the project's identity check remain. |
| D10 | Shipped lint rules L1 to L7, and the sentences that mandate a lint rule before any recurrence. | lint.sh:13-22; lint.md:5-17; 03:68; 04:76; 05:45 | K08, GT-3.3b, R4c, Claude-2 C9, class g | Lint from day one. The self-containedness test (04:107) and review catch a cross-reference until the class recurs. |
| D11 | The premise "mid-tier model, the prompt does the reasoning, the agent supplies labor". | 01:47; 01:23; 02:21 (assignment cell) | RS-3.1a, AC-C26, AC-J01 | Nothing measured. A project picks models from its own fix-cycle numbers. |
| D12 | The producer contract as a separate required document, and the precedence line. | 05:58; 07:15; template:7; 05:48; 03:23 | K23, K07, Claude-2 C10 | Nothing that exists today: no template supplies it. The kernel plus the prompt template are the contract. |
| D13 | Lessons, errata, critical-rules and Do-NOT slots in every prompt. | template:20-23, :69-75; 04:24, :28-29 | AC-C21, ceremony findings 4 and 6, class g | A per-step reminder. The agent reads the project instruction file in every session. template:76 (credentials) is kept and moves with 4.9 (change 15). |
| D14 | The mandatory per-step entry in a shared changelog. | 00:13 (clause); template:95; 02:11; setup:43 | PF-2.1, R6b, S13 | A changelog that is current after each merge. Release notes are assembled at release from merged change titles; a project that ships a changelog keeps fragments. |

## 8. Simplify

| # | Item | Guide refs | Change | Resolves | Risk |
| --- | --- | --- | --- | --- | --- |
| S1 | Preconditions | template:43-54; 04:43-46, :66 | Apply reconciled change 2 (`chk`); the VERSION line becomes `<command that shows the prerequisites are on the target branch>`. | K01, R3c, D1 | Low. Change 2 was tested in the reconciliation. |
| S2 | Two kinds of check | 04:64; template:84-90; README:14 | Precondition: stop. Result check after the agent's own edit: repair inside scope, re-run the same check, stop on a second failure. | K19, K48, RS-2b, AC-C07, Claude-2 C2 | Alters a rule README:14 calls mandatory. Observed only as the adopter's exception (PLAN-045), with no outcome data. |
| S3 | Scope | template:56-67; 04:72-77 | The prompt names protected paths (the checks, the prompt, areas outside the task) and the expected area. An exact list stays for prescribed steps. | RS-2a, RS-2b, RS-3.1b, K17, K02, AC-C03 | Needs a prefix or deny mode in `scope-gate.py` (P-dir; R8a). Trial first. |
| S4 | Review | 02:62; 06:13-29; audit:7 | Reviewer count per tier, set in advance, floor one (change 12). An unfixed high finding needs the operator's decision before merge. | K14, K15, K13, K24 | Fewer reviewers may miss defects; effect unmeasured. |
| S5 | Tier table | 02:56-60; 00:16-24 | Replace the examples column with one criterion per tier (section 4). Low is the kernel. | K14, K38, K58, Claude-2 C12 | The criterion wording is mine; a wrong criterion mis-tiers steps. |
| S6 | Assumption audit | 02:105-111; assume:1-3, :30-36 | Five questions, once, with the plan. Question 4 applies where the product runs continuously. | K30, class a | None seen. |
| S7 | State file | 03:29-51; state:3, :39-45, :61-65, :78 | Slow facts only, each with date and build. `Last verified` changes only when its checks ran (R11d). Size check of change 10. | K52, K26, GT-4.2a, GT-4.2b, R5c | Two PRs that both verify conflict on one line. |
| S8 | Evidence wording | 06:48-50; 04:101; setup:42; template:113-115 | "Exercises the criterion as written, names the commit, repeated after any later commit that changes runtime code" (change 5). Device terms to examples. | K05, K39, class a | None seen. |
| S9 | Measures | 06:66-77; 07:34-38; 05:66-75; state:67-74 | One list, the three numbers of 07:34-38, each computed from the repository or the change platform. Thresholds labelled as the source project's. | K56, K55, GT-4.1a, class f | Operator-time and steps-per-phase targets go. Cadence stays measured from merge dates (06:85). |
| S10 | Phase closure | 06:54-62 | Four items: issue sweep, routing check, state re-verified, measures row. A rule is added only with its check or with a removal. | Claude-2 C9, S41, K53 | Lessons not written down at closure; a recurring class still triggers N12. |
| S11 | Narrative | 05:11-36; 01:29-31; 02:13, :84, :97-99, :115; 03:88; 05:77; 07:22-30 | One line of mechanism in the chapter; the story in examples, linked. Apply change 11's corrections to the moved text. | K46 to K49, K57, class g | README:14's provenance is one click away instead of inline. |
| S12 | Recommendations and decisions | 03:49; 06:62; 07:10; 03:72; decision-log template:3-9; 00:14 | Recommendations to the tracker or declined with a reason; decision rows one sentence (change 10). Decision ids are not a shared counter. | K53, K33, S12 | Appended rows still conflict in git (P-log). |
| S13 | Production timing | 01:48; 02:105; 05:42; template:5 | Produce a prompt from the target branch when the steps it depends on have merged. Header line "Depends on" replaces "Prerequisite". Do not add "one step at a time" to README:9. | K21, K34, PF-2.3, R10g, S23 | Steps that share a deployment target stay serial; not tested here. |
| S14 | Platform and vendor terms | template:117, :136; setup:14; tREADME:8-13, :19; 02:17-25 | Placeholders for the tracker link, the change request and paths. The "typical assignment" column moves to examples; the rule that stays is "the author of an artifact does not approve it". | class d, K51 | None seen. |

## 9. More freedom for the coding agent

| Constraint (ref) | Change | What takes over |
| --- | --- | --- |
| "Execute them literally" above both prompt styles (template:14; 02:21; 04:5) | Literal execution applies to prescribed blocks only. On intent steps the agent designs and writes the code. | Existing: acceptance commands, build and tests, review of the real diff (04:93). |
| Never fix a failed check after its own edit (template:88-90; 04:64) | One repair inside scope, same check re-run, then stop (S2). | Existing: the unchanged check, build, tests. No outcome data: trial. |
| Exact file list on intent steps (template:16, :58) | Protected paths and an expected area (S3). | Proposal to trial; the shipped gate matches exact paths only. |
| Fix a failing test "within scope" (04:64; template:90) | Supplied and existing tests are protected paths; the agent repairs code, not the test. | Existing: the scope gate fails any path not in the list (P-dir, P-self shows the limit). |
| "nothing else" on reading (00:8) | The limit is on what the operator must supply; the agent may read any file in the repository. 03:27 stays. | Nothing needed: no check ever enforced it (R8b). |
| Setup ritual pasted per step (setup:10-20) | Stated once in the project instruction file. | Existing: protected target branch, branch test (template:33). |
| Review handling starts only on a pasted line (06:23; setup:24-26) | A standing instruction: assess, fix inside scope, re-run gate and acceptance on the new head. | Existing: the operator reads the assessment and merges (01:61; 01:63). |
| Verdict and self-grades in an audit (06:33-37; audit:5-7, :20-33) | The agent reports outputs, dispositions and what it did not check. No verdict. | Existing: reviewers and the operator; measures at closure. |

Unchanged on purpose: stop on a failed precondition, no merge, no push to the target branch, named deployment targets only, instruction sources, credentials, rollback on risky steps. The inventory found these eight to be the ones that protect something irreversible, and three of them have no template carrier today (04:115, 04:116, 04:117); reconciled changes 5 and 15 give them one.

## 10. A step end to end under this proposal

Once per project, not per step: the project instruction file (the guide already requires `AGENTS.md`, tREADME:19) holds the invariants, protected paths, the branch and change-request routine, the stop comment, the record skeleton, the review checklist with severity classes, the 4.9 rules and the standing review instruction. The state file holds slow facts. The tier table holds the project's reviewer counts.

1. Plan. The plan lists steps. Each has an id that is not a version, a tier, and what it depends on: merged steps, or an exclusive resource such as a deployment target. The assumption questions are answered once, with the plan.
2. Prompt. When a step's dependencies are on the target branch, the producer writes one file from that branch: header (id, tier, depends on), preconditions as commands that can fail, scope (protected paths and expected area, or an exact list for prescribed code), the task as intent and interface contracts, acceptance criteria as commands. High tier adds prescribed code that has passed the toolchain, and the rollback command. Low: lint, if the project has lint rules. Medium: one independent read. High: independent audit, at most two rounds. The prompt is committed before the agent starts.
3. Dispatch. The operator gives the agent the prompt's path. The agent reads the instruction file, the state file, the prompt and whatever code it needs.
4. Work. The agent branches and runs the preconditions. A mismatch: it posts the stop comment and waits. Otherwise it implements. A failed result check or test: it repairs code inside scope and re-runs; a second failure of the same check is a stop. It runs the acceptance commands, deploys to the named targets if the step has any, and writes the record: precondition output, acceptance output naming the head commit, changed files with the gate output, what was not checked. It touches the state file only if a recorded fact changed, and the decision log only if a decision was made. Each recommendation becomes a tracker issue or is declined with a reason.
5. Review. The tier's reviewers start together when the change is ready. They read the prompt's scope and acceptance criteria, the diff and the record. The agent assesses each finding, fixes the warranted ones inside scope, re-runs gate and acceptance on the new head and updates the record. A high finding it does not fix goes to the operator.
6. Merge. The operator reads the reviews and the assessment, checks that the record names the head, and merges. Production release and other irreversible actions are the operator's.
7. After merge: nothing is required. Any step whose dependencies are merged may already be in flight.

Texts per step: prompt, record, assessment comment. Conditional: a state-file line, a decision-log row, issues, the High audit.

What stays serial, stated plainly: steps with a declared dependency; steps that need the same exclusive target (not tested, no hardware); two PRs that change the same state fact or both run verification (one line); two PRs that append decision-log rows (P-log); the human merge and the human reading of reviews (README:9, a premise); counts in files a sibling edits (S15, covered by reconciled change 13).

## 11. Patch or structure

The reconciled recommendations are 17 text edits to v2.3.1. Against this proposal:

| Reconciled change | Under this proposal |
| --- | --- |
| 1 tests, 2 fail-closed §2, 5 evidence names the head, 11 evidence corrections, 12 reviewers per tier, 13 counts and tests, 15 trust rules, 17 small alignments | Patch is enough. Apply as written. Where 11 and 17 touch text that moves to examples, apply them there. |
| 3 linter | The fail-closed part applies. The "catch the guide's own phrases" part is moot if D10 is taken (open decision 5). |
| 4 scope list from §3 | Patch for now. Superseded if the prompt is on the target branch before dispatch and the gate reads it (open decision 1; R2a). |
| 6 audit leaves the checklist; reviewers read the prompt | Second half applies. First half is moot under D4. |
| 7 PR skeleton | Applies. With D4, dispositions have one home, the assessment comment. |
| 8 high finding and audit end | The rule moves to the review rule (S4). The cap stays for High prompt audits; I use "at most two rounds" where change 8 says re-audit "at most once", which is the same count. |
| 9 producer contract | Replaced by D12: no separate contract. Deleting template:7 stays. |
| 10 size check, tracker routing, decision-log scope | Applies. D7 removes most of what grew. |
| 14 one step at a time | Structure must change. Keep "produce each bundle from `main` after the steps it depends on have merged" and the resume line at setup:13. Do not add "working one step at a time" to README:9; D1, D2, D7 and D14 remove what forced it. |
| 16 process numbers at closure | Applies, except the three KPI rows it adds; S9 keeps one list. |

Structure must change in three places, and only there: the shared files every PR rewrites (class e), the per-step version (class b), and the count of per-step documents. Everything else is wording, placeholders and moves.

## 12. Unproven: proposals to trial, not rules

No source observed these.

1. A prerequisite precondition in place of `cat VERSION`. P-anc shows one form works in a throwaway repository. Not run on a project.
2. A prefix or deny mode in `scope-gate.py` for intent steps. Not built; R8a says the shipped gate cannot do it.
3. One repair of a failed result check. The adopter adopted an exception (PLAN-045); nothing records whether stops or escapes changed.
4. The full method without a handoff file and without a per-step setup-and-review file. Chapter 0 does without both; no High step has.
5. A state file without rolling fields, with sessions reading the log and the plan.
6. Two steps in flight on a real project. Only scratch merges were tested; shared deployment targets were not.
7. A starter linter with no active rule. P-empty ran on bash 5.2.21 only.
8. Fewer than five reviewers at Low and Medium, and evidence anchored by commit on a system that reports only a version string.

Also unproven as a whole: that the proposal speeds development up. The design count (3 or 4 texts against 11 or 12) is the only basis. The measure that would show it is the adopter's own: days per code step (4.1 after adoption against 1.39 before, `metrics-adopter.md`) and documentation bytes per step.

`merge=union` for the decision log (P-log) is an option a project can try, not part of the proposal.

## 13. Open decisions for the author

1. Where does a task prompt enter git before dispatch: a commit on the target branch, or the first commit of the step branch? And who commits it? The answer decides whether the scope gate can read a list the agent did not write (K02, K25, R2a).
2. Is the change record the change-request body, which is outside git, or one file in the branch? One of them, not both (R9a; 03:7).
3. May the agent repair a failed result check once, although README:14 lists "checkpoints stop the agent" as mandatory?
4. Does a step keep its own version, as the source project does, or is the version set at release? Keeping it keeps merges serial (S14, S16).
5. Does the starter linter ship with no active rule, or keep L3 as one generic rule?
6. Does the prescriptive style stay for High tier, or is it retired as Carbon proposes? The guide has no data for either and asks for a trial (04:95).

## 14. What v3 should refuse

1. The playbook as a second boot document. It is 2,244 words of absolute rules with no precedence against the prompt or `AGENTS.md`, and 05:34 says compliance falls as rules rise (`playbook-fit.md`).
2. More review passes: a second wave of fresh reviewers, a blind round, a fixed-point re-run (playbook IV.1, loop steps 2 and 6). They add sessions per step.
3. A rule register, a traceability ledger or a glossary as new files (Claude-2 items 8 and 9; playbook III.2 source 1). The kernel list is the register.
4. Per-tier reviewer numbers such as 1, 2-3, 3-5 as rules (Carbon item 11). None was measured (R11b). The project sets them.
5. New KPI rows for checkpoint saves and preventable findings (reconciled change 16), and placeholder templates for a contract and `AGENTS.md` (Neon). The first are numbers the agent types; the second is about 200 lines of placeholders.
6. Per-workstream state files, a rebase rule, a target lock or a separate hotfix lane (PDF, Neon, Carbon items 6 and 10). The "depends on" line and the Low tier cover the cases without a new mechanism.

## 15. Contradictions I checked the proposal for

| # | Possible contradiction | Result |
| --- | --- | --- |
| 1 | "State lives in the repository" (N4) against a record in the change-request body | Not a contradiction: the record is evidence, and the guide already puts evidence there (00:12). State facts go to git by N11. Open decision 2 covers projects that want the record in git. |
| 2 | The in-PR rule (02:11-13) against "edit the state file only when a fact changed" | Consistent: when a fact changes, the edit is in the same change. 03:31 already says "every PR that changes shipped state". |
| 3 | "Checkpoints stop the agent" (README:14) against one repair (S2) | Real change to a mandatory rule. Resolved by naming two kinds of check; the stop stays for preconditions. Needs the author (open decision 3). |
| 4 | N1 against "a file outside the expected area is allowed" (S3) | The check defined in advance is the protected-path gate plus acceptance plus review. A reason written by the agent is not a check (R8a). Stated as such; trial. |
| 5 | No per-step version (D1) against evidence "tied to the build (version and commit)" (02:73) | The commit is the anchor. Systems that report only a version need the project to embed the commit; listed as unproven item 8. |
| 6 | Parallel steps against shared deployment targets (PF-2.3) | The dependency line makes those steps serial. No lock is added. |
| 7 | Dropping the handoff (D2) against 03:5 "one short file and one handoff document" | 03:5 must be reworded to "the state file and the task prompt". 04:107 already requires the prompt to stand alone. |
| 8 | No shipped lint rules (D10) against "rules ... enforced by a linter" (README:50) | Consistent with lint.md:34 (a rule after recurrence), provided the three "a lint rule should catch" sentences go too. D10 includes them. |
| 9 | Reviewer count by tier (S4) against "one independent review" (00:11) | Floor of one. Consistent. |
| 10 | Dropping the agent's audit (D4) against "the score is the method's feedback loop" (06:40) | The loop moves to closure numbers computed from the repository (S9; change 16). 06:40 itself calls the score an indicator. |
| 11 | S9 against reconciled change 16, which adds KPI rows | Conflict, by choice: this proposal keeps one list. Listed in section 14. |
| 12 | D6 against 05:42 "prompts may use only values from that table" | 05:42 is reworded: every embedded value has a precondition that can fail. One rule where there were two. |
| 13 | D5 against 04:64 and template:90, which record test fixes "in the session log" | Every "session log" becomes "the record". No second home remains. |
| 14 | S13 against reconciled change 14's README:9 edit | This proposal does not take that one edit. The rest of change 14 is kept. |
| 15 | D13 against template:76, a credentials rule inside the Do-NOT slot | template:76 is kept and moves with the 4.9 rules. Refs for D13 stop at :75. |
| 16 | D12 against 05:48's precedence need | With one binding text there is no second document to rank. Preamble rule 4 (template:17) covers an instruction that seems wrong (K07). |
| 17 | Reliance on a refuted claim | None. The proposal does not use RS-3.2b, PF-4.0, GT-4.1b, K12, K20 or K60. D4 rests on K13's narrow form and on duplication (K18), not on an F-8 breach. D11 rests on the model-tier premise (AC-C26), not on "never code". |
| 18 | A rule that needs a second rule to undo it | One candidate: S7 leaves a one-line conflict when two PRs both verify. Using the per-row "Measured on" column (state:43) and deleting the header line would remove it, at the cost of rewording 03:48, 06:60, 07:38, state:78 and restart-checklist:35. I kept the smaller edit and name the residue. |

## 16. Limits

- The classification of a line as kernel or source practice is judgment. The quotes and line numbers were read by me; the class is not checkable by command.
- Tier criteria in section 4 are my wording.
- I did not rebuild any tool. S3 and D10 need changes to `scope-gate.py`, the linter and `tests/run-tests.sh` that I did not write or test, apart from P-empty.
- Adopter facts come from one adoption in the author's own project. I checked only the items in probe A myself; the sizes and cadence figures are from `metrics-adopter.md`.
- Other design proposals written in parallel under `OUT/` were not read.
