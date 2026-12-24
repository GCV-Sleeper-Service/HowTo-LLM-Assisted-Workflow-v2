# Inventory: what in the guide stands in the way of broad applicability

Label: inventory:applicability. Guide: `/home/user/HowTo-LLM-Assisted-Workflow-v2` at `450c446` (v2.3.1, main). Read-only. Date: 2026-12-24.

## 1. Scope and method

- Read in full: `README.md`, chapters `00` to `07`, every file in `templates/` (11 files), `tests/run-tests.sh`, `examples/esp32-gateway/README.md`, `.github/workflows/tests.yml`. `CHANGELOG.md` was not inventoried (not in the task list).
- An item is one line of the guide that assumes something a general software project may not have. Classes a to g are the ones the task defines.
- Every quote below was checked by script against the cited line of the checked-out file (`verify.py` in the scratch folder: 122 items, 0 mismatches). Quotes are exact substrings of the cited line.
- 'Labeled' means the guide says nearby that the thing is an example, a source-project observation or a default. Two general labels exist and are cited where they are the only cover: `README.md:14` ("a *recommended default* (five reviewers, a size threshold, a reading budget - adapt these)") and `templates/README.md:3` ("fill every `<placeholder>`, and adapt paths, commands, scope lists and lint patterns").
- Tier is my judgment (opinion), not a measurement. Tier 1: sits in a template line or a binding rule that every step passes through, and is unlabeled or only generally labeled. Tier 2: binding or copied but labeled or narrow. Tier 3: labeled example or low reach.
- 'Neutral mechanism' is my reading of what the line protects, in at most 20 words. It is a reading, not guide text.
- Not checked here: whether an adopter actually tripped on an item. That is outside this task.

## 2. Counts

| Class | Items | Tier 1 | Tier 2 | Tier 3 |
| --- | --- | --- | --- | --- |
| (a) embedded or hardware assumption | 24 | 4 | 8 | 12 |
| (b) per-step version bump or version file | 13 | 2 | 6 | 5 |
| (c) generated artifacts or fragment concatenation as default | 11 | 3 | 5 | 3 |
| (d) one platform or vendor set | 18 | 4 | 6 | 8 |
| (e) one operator, one step in flight, one target set | 17 | 6 | 6 | 5 |
| (f) source-project numbers used as targets | 16 | 3 | 6 | 7 |
| (g) incident narrative carrying a rule | 23 | 2 | 7 | 14 |
| Total | 122 | 24 | 44 | 54 |

Items by location (an item is counted where its cited line is):

| Location | a | b | c | d | e | f | g | Total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `README.md` | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 |
| `00-minimum-workflow.md` | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
| `01-before-you-start.md` | 1 | 0 | 2 | 3 | 2 | 5 | 2 | 15 |
| `02-operating-model.md` | 4 | 1 | 1 | 4 | 4 | 1 | 4 | 19 |
| `03-state-and-continuity.md` | 1 | 1 | 0 | 0 | 4 | 1 | 2 | 9 |
| `04-writing-prompts.md` | 2 | 1 | 1 | 0 | 0 | 0 | 5 | 9 |
| `05-keeping-the-producer-honest.md` | 2 | 1 | 1 | 0 | 1 | 1 | 4 | 10 |
| `06-review-verify-close.md` | 5 | 0 | 0 | 3 | 2 | 5 | 1 | 16 |
| `07-pitfalls.md` | 0 | 1 | 1 | 0 | 0 | 1 | 2 | 5 |
| `templates/ (all files)` | 8 | 8 | 5 | 7 | 4 | 1 | 3 | 36 |
| `tests/run-tests.sh` | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |

Templates, per file: `agent-prompt.template.md` 7; `CURRENT-STATE.template.md` 6; `setup-and-review.template.md` 5; `lint-rules-starter.md` 4; `session-handoff.template.md` 3; `README.md` 3; `restart-checklist.md` 3; `planning-assumption-audit.md` 2; `lint-prompts-starter.sh` 2; `consolidated-audit.template.md` 1. `scope-gate.py` and `decision-log.template.md`: 0 items.

The inventory is a list of lines I judged relevant, so the counts show where the assumptions sit, not how many exist in an absolute sense. Another reader could split or merge items differently.

## 3. Incident narrative versus total words, per chapter

How counted (script `count.py` in the scratch folder, run on the checked-out files):

- Words = whitespace-separated tokens of the raw Markdown, including table pipes and markup. My totals are 0.2 % above `wc -w` (12,489 against 12,469 for the nine files), because `wc -w` skips tokens with no ASCII printable character.
- A, callout blocks: every line of a blockquote that starts with `> **From the source project.**` or `> **Why all in-PR.**`, to the end of the blockquote. Seven such blocks exist (01:68; 02:13, 02:84, 02:97-99, 02:115; 03:88; 05:77).
- B, A plus marked sentences: outside those blocks, each sentence (split after `. ! ? :`) that contains one of: `source project`, `source ESP32 project`, `ESP32 project`, `ESP32 sensor-gateway`, `ESP32-GW`, `ESP32-BLE`, `In the project there were`, `the project runs five`, `example from the project`, `the project had 67`, `All twelve occurred`. A table row counts as one or more sentences by the same split.
- C, B plus whole lines I judged to be mostly incident narrative although not every sentence has a marker. The lines are: README.md 7, 47, 50, 63-66, 70; 01: 29, 31, 43, 52, 54; 05: 13, 15, 17, 19, 34, 36; 06: 87; 07: 24, 26, 30. C is a judgment and leans high, because a counted line can contain a neutral sentence.
- Not counted in any column: source-project identifiers inside code examples (for example 04:44, 04:86) and the F-1 to F-8 table rows (05:23-30).

| File | Total words | A callouts | B A + marked sentences | C B + judged lines | A % | B % | C % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `README.md` | 1516 | 0 | 146 | 461 | 0.0 | 9.6 | 30.4 |
| `00-minimum-workflow.md` | 531 | 0 | 0 | 0 | 0.0 | 0.0 | 0.0 |
| `01-before-you-start.md` | 1449 | 36 | 266 | 445 | 2.5 | 18.4 | 30.7 |
| `02-operating-model.md` | 2006 | 376 | 468 | 468 | 18.7 | 23.3 | 23.3 |
| `03-state-and-continuity.md` | 1326 | 98 | 192 | 192 | 7.4 | 14.5 | 14.5 |
| `04-writing-prompts.md` | 1732 | 0 | 191 | 191 | 0.0 | 11.0 | 11.0 |
| `05-keeping-the-producer-honest.md` | 1540 | 58 | 193 | 528 | 3.8 | 12.5 | 34.3 |
| `06-review-verify-close.md` | 1270 | 0 | 163 | 167 | 0.0 | 12.8 | 13.1 |
| `07-pitfalls.md` | 1119 | 0 | 105 | 325 | 0.0 | 9.4 | 29.0 |
| All nine files | 12489 | 568 | 1724 | 2777 | 4.5 | 13.8 | 22.2 |

Reading: the labeled callouts are a small share (4.5 %). Most source-project narrative sits inside rule sentences and rule bullets (B minus A is 9.3 % of all words), which is where a reader cannot skip it. Chapter 0 has none by this count. `examples/esp32-gateway/README.md` (633 words by `wc -w`) is source-project material by design and is labeled so on its line 3; it is not in the table.

## 4. The 30 most obstructive items (my ranking, opinion)

| # | Ref | Class | Quote | Assumes | Labeled nearby? | Neutral mechanism |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `templates/agent-prompt.template.md:46` | b | "cat VERSION" | Every repository has a root file named VERSION and every step's gate reads it. Literal command, not a placeholder. | No label on the line. General only: templates/README.md:3 'adapt paths, commands'. | Gate checks that main is at the commit or state the prompt was written against. |
| 2 | `03-state-and-continuity.md:64` | e | "The handoff for step N+1 is written or amended *inside step N's PR*" | Steps form one ordered chain: step N's PR edits step N+1's handoff. The guide has no rule for two steps open at once (grep: 'parallel' 0 hits, 'concurrent' only README.md:83). | No. | A step that invalidates another open step's assumptions says so where that step will read it. |
| 3 | `03-state-and-continuity.md:31` | e | "one file at the repository root, updated inside every PR that changes shipped state" | Every PR edits the same file. Probe: two branches that each update lines 3-4 of the template (Last verified, Next action) give a git merge conflict (throwaway repo, section 7 fact 7). | Partly, far away: README.md:83 says one state file and a single next step 'need rethinking with several teams'. | Current state is committed and each change updates the part it owns. |
| 4 | `01-before-you-start.md:48` | e | "**Size a phase so its prompt production fits one planning session.**" | Prompt production for a whole phase fits one session, so prompts are written ahead of their steps; 02:11 and 03:64 then have earlier PRs patch later prompts and handoffs. | No. Stated as a rule that 'emerges'. | Produce a prompt when its step is ready to start. |
| 5 | `06-review-verify-close.md:13` | d | "The working order of code reviews is five reviews per step, in the following sequence: " | Five AI reviews per step: three inline on the PR platform, two on other platforms (lines 15-17). | Yes: 06:19 'Above was the source project's default'; README.md:14 lists 'five reviewers' as a default to adapt. But 06:19 adds 'it sets it once'. | Independent review by something other than the author, count by risk. |
| 6 | `02-operating-model.md:62` | d | "the project runs five reviewers (three inline, two external) on every code step" | Reviewer count fixed regardless of risk tier ('does not change'). | Partly: 'Set the reviewer count once per project'; doc-only exception in the same paragraph. | Review depth set by risk. |
| 7 | `02-operating-model.md:38` | d | "  C -->\|pass\| R[Reviews: 3 inline + 2 external]" | The one-step loop diagram hard-codes the reviewer split. | No label in or next to the diagram. | Review stage. |
| 8 | `02-operating-model.md:10` | b | "a version tag when it changes shipped behavior" | One version tag per behavior-changing step, so step identity and release identity are coupled. | Partly: same line exempts research steps ('no version bump'). Not labeled as a default. | Tag releases when the project releases; identify steps by issue or PR id. |
| 9 | `06-review-verify-close.md:70` | f | "\| Fix cycles per step \| Prompt quality \| 0 low / ≤1 medium / ≤2 high \| >3 on any step \|" | KPI table (lines 70-75) gives Target and Red flag values: 6–8 steps per phase, ≤3 h, ≤2:1, ≥5:1. | No label in section 6.5. README.md:14 does not list KPI targets among the defaults. | Record the measure and its trend; set targets from the project's own baseline. |
| 10 | `01-before-you-start.md:35` | c | "prefer many small files with a deterministic assembly step over one large file" | Splitting large files into fragments concatenated by a script, with a CI identity check, is the default structure. | Partly: 'prefer'. Not labeled as source-specific; origin told at 01:29. | Keep files small enough for the agent; use the language's own module system. |
| 11 | `01-before-you-start.md:74` | c | "- [ ] Every generated artifact has a source and a build step; nobody edits artifacts" | First item of the pre-phase checklist assumes generated artifacts exist. | No. | If the project has generated files, nobody edits them by hand. |
| 12 | `templates/CURRENT-STATE.template.md:63` | c | "- Sources → generated artifacts → build command (never edit artifacts)" | State file's architecture reference is a generation pipeline (line 64 'Pipeline order:'). | No. Fixed template bullet. | Short architecture notes that the project chooses. |
| 13 | `templates/CURRENT-STATE.template.md:4` | e | "_Next action: <phase> step <id> - <one line>_" | Exactly one next action for the whole project. | No. README.md:83 only. | State lists open work items; more than one may be ready. |
| 14 | `01-before-you-start.md:60` | e | "- read and approve every prompt that was produced by the prompt producing session" | One human reads every prompt (also lines 61, 63, 64: every review, every merge, the one state file). | No. Introduced as 'a partial list of responsibilities' (01:58). | Human approval is placed where risk requires it. |
| 15 | `templates/lint-prompts-starter.sh:14` | g | "$'L1\tPost-Merge Deliverables\tdocumentation deferred to after merge (allowed title: "Post-merge bookkeeping (tag and close only)")'" | The runnable linter ships five ERROR rules (lines 14-18) that are source-project incidents: a section title, '(for Human)', v-numbered references, a board IP, a YAML name. | Partly: line 9 'Edit the pattern lists below for your project'; L4, L5 say 'replace with your own'. lint-rules-starter.md:3 says a rule is added only after its class has recurred. | Empty rule list plus the mechanism (rule table, baseline mode, fixture per rule). |
| 16 | `05-keeping-the-producer-honest.md:13` | g | "**Example**: batch 1 prompts of one feature phase were produced by a Prompt Producer (highly capable frontier model) session." | Section 5.1 (lines 11-30) is the incident; the seven gates of 5.3 are derived from it and its F-1..F-8 table. | Yes: heading 'What went wrong on the source project'; 'Example'. | Prompt producers drift; check their output mechanically. |
| 17 | `06-review-verify-close.md:48` | a | "the binary size against its partition" | Runtime evidence includes flash partition headroom. | No. Section scoped by 06:46 'For systems that run on hardware or against live services'. | Post raw evidence from the running system, tied to a named build. |
| 18 | `templates/setup-and-review.template.md:42` | a | "\| 7 \| Device or system evidence exercises the acceptance criterion as written (full-length, smallest target) \|" | Fixed reviewer check assumes deployment evidence and a 'smallest target'. | No. Fixed row; rows 4-6 are the placeholders. | Evidence exercises the acceptance criterion as written. |
| 19 | `templates/planning-assumption-audit.md:11` | a | "\| target address \| §6 device test \| `grep -n '<target>' CURRENT-STATE.md` \| \| \|" | Every batch has a device test and a target network address. | No. Pre-filled example row. | Table lists whatever values the prompts embed. |
| 20 | `04-writing-prompts.md:101` | a | "wrapped in a timeout, and preceded and followed by a clean build. Evidence - the curl output, the health line, the size of the binary - goes into the PR body verbatim." | Firmware-style deploy: clean build around each deploy, binary size as evidence. | Partly: '(example from the project - ...)' labels only the interactive `run` remark. | Deploy commands are non-interactive and bounded; output goes to the change record. |
| 21 | `templates/README.md:19` | d | "a short `.github/copilot-instructions.md`" | GitHub plus GitHub Copilot review with its instruction-file character limit. | Yes: same line 'from the source project's pattern'. Still phrased 'Also create'. | Reviewer instructions live in the repository. |
| 22 | `templates/session-handoff.template.md:3` | e | "_Written inside PR #<previous step>; amend inside any later PR that changes these assumptions._" | Each step has exactly one previous step. | No. | Handoff states the base commit it was written against. |
| 23 | `templates/agent-prompt.template.md:136` | d | "- Issues auto-close via `Fixes #N`" | GitHub closing keyword and GitHub Issues as tracker (also line 117 PR title). | No. | Change links to its tracked item. |
| 24 | `templates/setup-and-review.template.md:14` | d | "2) Make an empty bootstrap commit, push the branch, open a DRAFT PR to main titled" | Draft PRs, 'ready for review' as the bot trigger (line 19), default branch named main. | No. | Work is visible on a branch from the start. |
| 25 | `02-operating-model.md:110` | a | "4. What happens to this feature after three weeks of running unattended - memory, storage, logs, quotas?" | Mandatory planning question assumes a long-running deployed system (also planning-assumption-audit.md:36, no 'Not applicable' option there). | No. | Ask what degrades over time, where the product runs continuously. |
| 26 | `01-before-you-start.md:47` | d | "Coding runs on mid-tier models with tool access" | A vendor line-up with a rate-limited top model for planning and cheaper models for coding. | No. Stated as a rule that 'emerges'. | Assign models by measured results and cost. |
| 27 | `templates/agent-prompt.template.md:22` | g | "- <errata id>: <one line>" | Template assumes an errata and lessons corpus with ids (line 23) and numbered critical rules (line 71 'Rule <n>'). | No. | Prompt names the few constraints that apply. |
| 28 | `05-keeping-the-producer-honest.md:48` | g | "On the source project the process guide wins over the prompt-writing methodology." | Precedence line presumes two methodology documents; template header line 7 hard-codes 'Doctrinal precedence ... <process guide> governs'. | Yes, in-sentence. The template line is unlabeled. | One binding document, or a stated order. |
| 29 | `02-operating-model.md:9` | f | "and contains 6–12 steps, depending on phase complexity" | Phase size stated as a definition. | No. | Phase is a themed group of steps. |
| 30 | `05-keeping-the-producer-honest.md:58` | f | "Keep one producer-facing contract of about 150 lines" | Size cap (also 07-pitfalls.md:15 '≤150 lines'). | No. | Short binding contract; the rest is reference. |

## 5. Full inventory by class

### (a) embedded or hardware assumption

| Tier | Ref | Quote | Assumes | Labeled nearby? | Neutral mechanism |
| --- | --- | --- | --- | --- | --- |
| 1 | `06-review-verify-close.md:48` | "the binary size against its partition" | Runtime evidence includes flash partition headroom. | No. Section scoped by 06:46 'For systems that run on hardware or against live services'. | Post raw evidence from the running system, tied to a named build. |
| 1 | `templates/setup-and-review.template.md:42` | "\| 7 \| Device or system evidence exercises the acceptance criterion as written (full-length, smallest target) \|" | Fixed reviewer check assumes deployment evidence and a 'smallest target'. | No. Fixed row; rows 4-6 are the placeholders. | Evidence exercises the acceptance criterion as written. |
| 1 | `templates/planning-assumption-audit.md:11` | "\| target address \| §6 device test \| `grep -n '<target>' CURRENT-STATE.md` \| \| \|" | Every batch has a device test and a target network address. | No. Pre-filled example row. | Table lists whatever values the prompts embed. |
| 1 | `04-writing-prompts.md:101` | "wrapped in a timeout, and preceded and followed by a clean build. Evidence - the curl output, the health line, the size of the binary - goes into the PR body verbatim." | Firmware-style deploy: clean build around each deploy, binary size as evidence. | Partly: '(example from the project - ...)' labels only the interactive `run` remark. | Deploy commands are non-interactive and bounded; output goes to the change record. |
| 2 | `01-before-you-start.md:62` | "- run every test on a physical hardware that an agent cannot run or emulate" | Operator duty list assumes physical hardware tests. | No. 'partial list' (01:58). | Human does the checks an agent cannot run. |
| 2 | `02-operating-model.md:23` | "physical tests, judgment on findings, merge, state file" | Operator role defined partly by physical tests. | No. | Same as above. |
| 2 | `02-operating-model.md:60` | "Boot path, persistence/migration, auth, anything irreversible on a device or in data" | High-tier examples are firmware cases; Medium row (02:59) names 'dashboard behavior'. | Yes: 02:52 'Risk tiers below are from the source ESP32 project' and the note at 02:54. | High tier = irreversible or hard to roll back. |
| 2 | `02-operating-model.md:110` | "4. What happens to this feature after three weeks of running unattended - memory, storage, logs, quotas?" | Mandatory planning question assumes a long-running deployed system (also planning-assumption-audit.md:36, no 'Not applicable' option there). | No. | Ask what degrades over time, where the product runs continuously. |
| 2 | `templates/CURRENT-STATE.template.md:65` | "- Non-negotiable constraints (auth, content types, threading, resource limits):" | Constraint categories of a networked device firmware. Inference: they match the adopter's AGENTS.md topics (auth pattern, POST content type, deferred task). | No. | Project's own invariants. |
| 2 | `templates/CURRENT-STATE.template.md:43` | "\| Target \| Deployed build (version / SHA) \| Metric \| Value \| Measured on \|" | Measurements are per deployment target (per board). | No. | Measurement with source, date and build. |
| 2 | `templates/session-handoff.template.md:12` | "\| Deployment targets (name → address → deployed version and commit) \| \| `CURRENT-STATE.md` \|" | Named targets with network addresses, in every handoff. | No. | Where the change will be exercised. |
| 2 | `templates/restart-checklist.md:7` | "- [ ] Every deployment target answers and reports the version last deployed to it (record each: name, address, version)" | Addressable devices reporting a version (also 03-state-and-continuity.md:82). | 03:82 labels the board case: '(in the source project - the firmware version flashed on each board)'. | Deployed environments run the build you think they run. |
| 3 | `templates/restart-checklist.md:8` | "- [ ] Toolchain at the pinned version; local patches/overrides still present (`--check` mode only - never re-apply blind)" | A locally patched toolchain. 03-state-and-continuity.md:82 gives the reason: 'auto-updated toolchains quietly drop local patches'. | No. | Build environment is reproducible. |
| 3 | `06-review-verify-close.md:44` | "No reviewer will catch a heap exhaustion that shows up after three weeks of data, a stack overflow that happens only in one specific case (a new board, for example), or a client that drops a chunked response." | All three examples are from the firmware. | Partly: 'for example' covers the board only. | Some defects show only in the running system. |
| 3 | `06-review-verify-close.md:49` | "on the smallest environment (in the source project - the smallest board)" | Smallest-target testing. | Yes, same line. | Test the acceptance criterion under the tightest supported condition. |
| 3 | `06-review-verify-close.md:50` | "plus a weekly scripted sample committed next to the state file" | Weekly telemetry sample committed to the repository. | No; next sentence is a source-project observation. | Keep a record of long-running health. |
| 3 | `03-state-and-continuity.md:39` | "(using data from the current project - heap, sizes, test counts - with the date they were taken and the build they came from)" | Measurements are heap and binary sizes. | Yes: 'using data from the current project'. | Measurements the plan depends on. |
| 3 | `02-operating-model.md:70` | "A deployed board can run an older build than `main`" | Deployment unit is a board. | No, but the sentence is an illustration. | Deployed build can differ from main. |
| 3 | `05-keeping-the-producer-honest.md:25` | "\| F-3 \| Device-test section names one target when the plan requires two \| Coverage narrower than the pre-defined acceptance criteria \|" | Failure mode stated in device terms. | Yes: second column is the generalization. | Coverage matches the acceptance criteria. |
| 3 | `05-keeping-the-producer-honest.md:64` | "the agent, CI, the device" | Execution environment includes a device. | No. | Running it finds the next defect. |
| 3 | `06-review-verify-close.md:33` | "(new feature, runtime data path, dashboard, build script, or three or more sub-fixes)" | Trigger list for the consolidated audit names the source project's dashboard; template line 3 says 'UI'. | No. | Audit trigger by risk. |
| 3 | `templates/lint-rules-starter.md:24` | "\| - \| Interactive deploy \| `esphome run`, `docker run -it`, any tailing command without a timeout in agent-executed blocks \| Candidate; the source project catches it in audits \|" | Candidate rule names the source toolchain. | Yes: 'Candidate; the source project'. | No interactive commands in agent blocks. |
| 3 | `04-writing-prompts.md:44` | "grep -c 'authFetch' dashboard/core/history.js" | Checkpoint examples use source-project paths (also 04:66, 04:86). | Yes: 04:41 'Example:'. | Checkpoint is a query with an expected output. |
| 3 | `tests/run-tests.sh:56` | "printf 'esphome compile old-config-name.yaml\n' > l5.md;" | Test fixtures use source-project strings (also lines 53-55). | n/a (test fixture). | Fixture per rule. |

### (b) per-step version bump or version file

| Tier | Ref | Quote | Assumes | Labeled nearby? | Neutral mechanism |
| --- | --- | --- | --- | --- | --- |
| 1 | `templates/agent-prompt.template.md:46` | "cat VERSION" | Every repository has a root file named VERSION and every step's gate reads it. Literal command, not a placeholder. | No label on the line. General only: templates/README.md:3 'adapt paths, commands'. | Gate checks that main is at the commit or state the prompt was written against. |
| 1 | `02-operating-model.md:10` | "a version tag when it changes shipped behavior" | One version tag per behavior-changing step, so step identity and release identity are coupled. | Partly: same line exempts research steps ('no version bump'). Not labeled as a default. | Tag releases when the project releases; identify steps by issue or PR id. |
| 2 | `templates/planning-assumption-audit.md:15` | "\| version \| §2 gate \| `cat VERSION` \| \| \|" | Live-extract table pre-fills a VERSION-file row for every batch. | No. General only: templates/README.md:3. | Record the base commit the prompts were written against. |
| 2 | `templates/session-handoff.template.md:9` | "\| Version on main \| \| `VERSION` \|" | Handoff snapshot keyed to a VERSION file; next row (line 10) already has the commit SHA. | No. General only: templates/README.md:3. | Base commit SHA alone identifies the snapshot. |
| 2 | `03-state-and-continuity.md:64` | "if your step/version is v8.2.1.4 next step is v8.2.1.5" | Step id equals a four-part version number, incremented per step. | Yes: 'As an example' on the same line. | Any stable step identifier. |
| 2 | `templates/agent-prompt.template.md:135` | "- Tag `<version>`" | Every step ends with a version tag in post-merge bookkeeping. | No. Placeholder inside a fixed section (§9). | Post-merge action list is project-defined and may be empty. |
| 2 | `templates/agent-prompt.template.md:60` | "- <every file your version-bump / generator tooling touches, listed explicitly>" | A version-bump tool that edits several files runs in every step. | No. Placeholder text presumes the tool exists. | Allow-list includes side-effect files of any tool the step must run. |
| 2 | `04-writing-prompts.md:27` | "including every file your version-bump or generator tooling touches" | Same as above, in the skeleton table that defines §3. | No. | Scope list covers tool side effects. |
| 3 | `templates/agent-prompt.template.md:95` | "- `<changelog>`: entry under <version>" | Changelog entry per step filed under a version. | No. | Record the change where the project records changes. |
| 3 | `templates/CURRENT-STATE.template.md:10` | "- **Current version:** X.Y.Z (main at `<short SHA>`)" | Project has one current semantic version. | No. Placeholder. | State file names the commit it describes. |
| 3 | `05-keeping-the-producer-honest.md:42` | "addresses, filenames, function signatures, constants, the version" | Live-extract list assumes device addresses and a version are among the embedded values. | No. | Extract every embedded value from a live source, whatever the values are. |
| 3 | `07-pitfalls.md:20` | "research steps (no version bump) precede implementation" | Implementation steps bump a version by default. | No. | Research steps produce a document and a decision. |
| 3 | `templates/lint-prompts-starter.sh:16` | "[Ss]ee (v[0-9]+(\\.[0-9]+)+ )?(prompt\|step) " | Prompts are named by version number (v7.x.y.z). | Partly: line 9 'Edit the pattern lists below for your project'. | Lint any cross-prompt reference in scope or constraint sections. |

### (c) generated artifacts or fragment concatenation as default

| Tier | Ref | Quote | Assumes | Labeled nearby? | Neutral mechanism |
| --- | --- | --- | --- | --- | --- |
| 1 | `01-before-you-start.md:35` | "prefer many small files with a deterministic assembly step over one large file" | Splitting large files into fragments concatenated by a script, with a CI identity check, is the default structure. | Partly: 'prefer'. Not labeled as source-specific; origin told at 01:29. | Keep files small enough for the agent; use the language's own module system. |
| 1 | `01-before-you-start.md:74` | "- [ ] Every generated artifact has a source and a build step; nobody edits artifacts" | First item of the pre-phase checklist assumes generated artifacts exist. | No. | If the project has generated files, nobody edits them by hand. |
| 1 | `templates/CURRENT-STATE.template.md:63` | "- Sources → generated artifacts → build command (never edit artifacts)" | State file's architecture reference is a generation pipeline (line 64 'Pipeline order:'). | No. Fixed template bullet. | Short architecture notes that the project chooses. |
| 2 | `02-operating-model.md:21` | "never edits generated files" | Role rule for every coding agent. | No. | Conditional on the project having generated files. |
| 2 | `04-writing-prompts.md:69` | "pair every edit to a generated artifact's source with the regeneration command *before* the identity check (`--write` then `--check`, never the reverse)" | Generator scripts with --write and --check modes. | Yes: 04:68 'Two more rules from the source project'. | Run the build before the check that depends on it. |
| 2 | `07-pitfalls.md:11` | "assemble artifacts; never hand-edit generated files" | Prevention for large files is fragment assembly. | Partly: '(~2,000 lines on the source project)' labels the number only. | Split when edits start failing. |
| 2 | `templates/agent-prompt.template.md:61` | "- `<generated output>` - only by running `<generator command>`, never by hand" | Every step's scope list has a generated-output entry. | No. Placeholder. | Optional line. |
| 2 | `templates/setup-and-review.template.md:37` | "generated files were regenerated, not hand-edited" | Fixed reviewer check 2 of 10. | No. | Optional check. |
| 3 | `templates/lint-rules-starter.md:16` | "\| L6 \| Pipeline order (WARN) \| Identity `--check` within 20 lines before regeneration `--write` \| Same; advisory, because intentional pre-checks trigger it \|" | Shipped lint rule about a --check/--write pipeline (also lint-prompts-starter.sh:21). | Yes: table header 'Source project's check' (line 9), section title line 5. | Not needed without such a pipeline. |
| 3 | `05-keeping-the-producer-honest.md:46` | "runs the assembly step and a syntax-only compile" | Compiled language plus an assembly step; gate 5 of 7. | Partly: conditional 'If a prompt carries code that ends up in a compiled artifact'. | Code in a prompt is checked by the project's own toolchain before dispatch, or not embedded. |
| 3 | `templates/README.md:19` | "what never to edit, mandatory patterns, pipeline, review checklist, severity classes" | AGENTS.md contents modeled on a generated-file pipeline project. | Yes: 'from the source project's pattern'. | Agent instructions state the project's own invariants. |

### (d) one platform or vendor set

| Tier | Ref | Quote | Assumes | Labeled nearby? | Neutral mechanism |
| --- | --- | --- | --- | --- | --- |
| 1 | `06-review-verify-close.md:13` | "The working order of code reviews is five reviews per step, in the following sequence: " | Five AI reviews per step: three inline on the PR platform, two on other platforms (lines 15-17). | Yes: 06:19 'Above was the source project's default'; README.md:14 lists 'five reviewers' as a default to adapt. But 06:19 adds 'it sets it once'. | Independent review by something other than the author, count by risk. |
| 1 | `02-operating-model.md:38` | "  C -->\|pass\| R[Reviews: 3 inline + 2 external]" | The one-step loop diagram hard-codes the reviewer split. | No label in or next to the diagram. | Review stage. |
| 1 | `02-operating-model.md:62` | "the project runs five reviewers (three inline, two external) on every code step" | Reviewer count fixed regardless of risk tier ('does not change'). | Partly: 'Set the reviewer count once per project'; doc-only exception in the same paragraph. | Review depth set by risk. |
| 1 | `templates/README.md:19` | "a short `.github/copilot-instructions.md`" | GitHub plus GitHub Copilot review with its instruction-file character limit. | Yes: same line 'from the source project's pattern'. Still phrased 'Also create'. | Reviewer instructions live in the repository. |
| 2 | `02-operating-model.md:22` | "3 inline on the PR platform + 2 external, different model families" | Access to at least three review bots on the forge plus two other products. | Yes: column header 'Typical assignment' (02:17). | Reviewer differs from author; model family differs when AI. |
| 2 | `templates/agent-prompt.template.md:136` | "- Issues auto-close via `Fixes #N`" | GitHub closing keyword and GitHub Issues as tracker (also line 117 PR title). | No. | Change links to its tracked item. |
| 2 | `templates/setup-and-review.template.md:14` | "2) Make an empty bootstrap commit, push the branch, open a DRAFT PR to main titled" | Draft PRs, 'ready for review' as the bot trigger (line 19), default branch named main. | No. | Work is visible on a branch from the start. |
| 2 | `templates/setup-and-review.template.md:3` | "Block B goes to the reviewers after the inline reviews land." | Two review waves: automatic forge bots, then external chat reviewers. | No. | Reviewers get a checklist keyed to the step. |
| 2 | `06-review-verify-close.md:15` | "Three inline AI reviewers that run automatically on the PR platform once the PR is marked ready for review" | Forge-integrated AI reviewers from three vendors. | Yes: same line '(the source project is on GitHub and uses three different model families)'. | Automatic review on the change request. |
| 2 | `01-before-you-start.md:47` | "Coding runs on mid-tier models with tool access" | A vendor line-up with a rate-limited top model for planning and cheaper models for coding. | No. Stated as a rule that 'emerges'. | Assign models by measured results and cost. |
| 3 | `06-review-verify-close.md:17` | "The second of the two external reviews is a structured multi-turn review" | One particular review format (multi-turn, external) is part of the pipeline. | Yes: 06:19. | One whole-change review against the acceptance criteria. |
| 3 | `01-before-you-start.md:54` | "triggering five reviewers on three platforms and correlating their findings took 30–60 minutes per step" | Three vendor platforms and manual orchestration. | Yes: narrative of the source project (01:52 'On the source project'). | Review cost is measured and counted. |
| 3 | `01-before-you-start.md:78` | "- [ ] `CURRENT-STATE.md`, `AGENTS.md`, a decision log, and CI path filtering exist (see templates in this repo)" | AGENTS.md convention and a CI system with path filters. | No. Checklist item. | Agent instructions and state are committed; CI runs the checks. |
| 3 | `templates/lint-rules-starter.md:33` | "Required status checks must not be path-filtered, or docs-only PRs deadlock on a check that never runs; use a stub job that always reports." | GitHub required-status-check behavior. | No. | A required check always reports a result. |
| 3 | `templates/restart-checklist.md:10` | "- [ ] Every agent platform connects (execution agent, inline reviewers, external reviewers)" | The three-kind platform set. | No. | Tools used by the workflow are reachable. |
| 3 | `templates/README.md:8` | "\| `decision-log.template.md` \| `Docs/decisions/decision-log.md` \| 3 \|" | Source project's directory layout (also `prompts/<phase>/...` on lines 9-13). | General: templates/README.md:3 'adapt paths'. | Files live where the project keeps them. |
| 3 | `02-operating-model.md:3` | "The pull request is the only place where a step is considered done." | A forge with pull requests and a human merge button. | No. Opening rule of the chapter. | A change is done when its evidence and its merge decision are recorded together. |
| 3 | `00-minimum-workflow.md:23` | "\| Five reviewers and the consolidated audit ([Chapter 6](06-review-verify-close.md)) \| A defect reaches a running system that a second reviewer would have caught \|" | The full method is described as five reviewers even on the one-page version. | Partly: it is in the 'Skipped here' column; rule 5 (line 11) asks for one independent review. | Add reviewers when escapes show one is not enough. |

### (e) one operator, one step in flight, one target set

| Tier | Ref | Quote | Assumes | Labeled nearby? | Neutral mechanism |
| --- | --- | --- | --- | --- | --- |
| 1 | `03-state-and-continuity.md:64` | "The handoff for step N+1 is written or amended *inside step N's PR*" | Steps form one ordered chain: step N's PR edits step N+1's handoff. The guide has no rule for two steps open at once (grep: 'parallel' 0 hits, 'concurrent' only README.md:83). | No. | A step that invalidates another open step's assumptions says so where that step will read it. |
| 1 | `templates/session-handoff.template.md:3` | "_Written inside PR #<previous step>; amend inside any later PR that changes these assumptions._" | Each step has exactly one previous step. | No. | Handoff states the base commit it was written against. |
| 1 | `03-state-and-continuity.md:31` | "one file at the repository root, updated inside every PR that changes shipped state" | Every PR edits the same file. Probe: two branches that each update lines 3-4 of the template (Last verified, Next action) give a git merge conflict (throwaway repo, section 7 fact 7). | Partly, far away: README.md:83 says one state file and a single next step 'need rethinking with several teams'. | Current state is committed and each change updates the part it owns. |
| 1 | `templates/CURRENT-STATE.template.md:4` | "_Next action: <phase> step <id> - <one line>_" | Exactly one next action for the whole project. | No. README.md:83 only. | State lists open work items; more than one may be ready. |
| 1 | `01-before-you-start.md:48` | "**Size a phase so its prompt production fits one planning session.**" | Prompt production for a whole phase fits one session, so prompts are written ahead of their steps; 02:11 and 03:64 then have earlier PRs patch later prompts and handoffs. | No. Stated as a rule that 'emerges'. | Produce a prompt when its step is ready to start. |
| 1 | `01-before-you-start.md:60` | "- read and approve every prompt that was produced by the prompt producing session" | One human reads every prompt (also lines 61, 63, 64: every review, every merge, the one state file). | No. Introduced as 'a partial list of responsibilities' (01:58). | Human approval is placed where risk requires it. |
| 2 | `03-state-and-continuity.md:48` | "If `Last verified` is more than one step old" | Freshness is counted in steps of one global sequence. | No. | Freshness by commit distance or date against main. |
| 2 | `02-operating-model.md:42` | "M --> N[Next step reads<br/>CURRENT-STATE + handoff]" | The step loop is a single line: merge, then the next step starts. | Partly: 02:29 says the chart is simplified, about producer gates only. | A step starts from committed state at a named commit. |
| 2 | `02-operating-model.md:11` | "and any edits the next step's prompt needs" | Next step's prompt already exists while this step runs (prompts produced ahead in batch). | No. | Prompts are written against current main, or re-checked against it at dispatch. |
| 2 | `02-operating-model.md:23` | "The only role allowed to override a checkpoint failure" | Single operator is the only unblocker for every stop. | No. | A named human owner decides stops; ownership may be per area. |
| 2 | `02-operating-model.md:25` | "Keep every role in its own session, even when the same model could do two of them." | Chat-session tooling with one role per session; five roles even for small changes (chapter 0 relaxes this). | Partly: 00-minimum-workflow.md:20 lists separate sessions as skippable for small work. | The author of an artifact does not approve it. |
| 2 | `templates/setup-and-review.template.md:5` | "## Block A - agent setup (paste first, then the agent prompt)" | Dispatch is a human pasting text into one agent chat. | No. | Agent receives the task and the setup from a committed file or a tracker item. |
| 3 | `06-review-verify-close.md:54` | "Every phase ends with one closure step whose PR contains:" | Work is organized in closed phases with a seven-item closure PR. | No. | Periodic check that open items and recommendations are routed. |
| 3 | `06-review-verify-close.md:88` | "(×1.6 for three sessions a week instead of five)" | Capacity is one operator's weekly sessions. | No. | Calendar derives from measured throughput and stated availability. |
| 3 | `03-state-and-continuity.md:86` | "Only after it merges does the next code step go out." | Single queue: all code work waits behind one housekeeping PR. | Yes for the protocol: 03:80 '(the source project is the example)'. | Reconcile state before dispatching work that depends on it. |
| 3 | `05-keeping-the-producer-honest.md:62` | "until the next code step merges" | Freeze rule keyed to one serial step stream. | No. | Stop meta-work until product work ships. |
| 3 | `templates/CURRENT-STATE.template.md:21` | "## What's next (next 3 steps)" | Ordered single queue of steps. | No. | List of ready work. |

### (f) source-project numbers used as targets

| Tier | Ref | Quote | Assumes | Labeled nearby? | Neutral mechanism |
| --- | --- | --- | --- | --- | --- |
| 1 | `06-review-verify-close.md:70` | "\| Fix cycles per step \| Prompt quality \| 0 low / ≤1 medium / ≤2 high \| >3 on any step \|" | KPI table (lines 70-75) gives Target and Red flag values: 6–8 steps per phase, ≤3 h, ≤2:1, ≥5:1. | No label in section 6.5. README.md:14 does not list KPI targets among the defaults. | Record the measure and its trend; set targets from the project's own baseline. |
| 1 | `06-review-verify-close.md:71` | "\| Steps per feature phase \| Scoping accuracy \| 6–8 \| >12 \|" | Phase size target. 02-operating-model.md:9 gives '6–12 steps' as the definition of a phase. | No. | Same as above. |
| 1 | `06-review-verify-close.md:72` | "\| Wall-clock per step \| Execution efficiency \| ≤3 h operator time \| consistently >4 h \|" | Operator-hours target equals the source project's estimate (README.md:64 '~3 h ... (est.)'). | No. | Same as above. |
| 2 | `02-operating-model.md:9` | "and contains 6–12 steps, depending on phase complexity" | Phase size stated as a definition. | No. | Phase is a themed group of steps. |
| 2 | `01-before-you-start.md:79` | "(start from 1 step per 1–2 days for anything that touches runtime behavior)" | Starting cadence target equals the source measurement (01:43 'one merged step per 1.4 calendar days'). | No. 01:45 says 'Your numbers ... most likely will be different' about 1.3 in general. | Write down a cadence target, then replace it with the measured one. |
| 2 | `05-keeping-the-producer-honest.md:58` | "Keep one producer-facing contract of about 150 lines" | Size cap (also 07-pitfalls.md:15 '≤150 lines'). | No. | Short binding contract; the rest is reference. |
| 2 | `03-state-and-continuity.md:15` | "\| ~2 K tokens \| Read first on every session by every agent \|" | Layer sizes in the table (2 K, 3 K, 15 K, 10–20 K, 100 K+). | Partly: 03:21 'Approximate reading budgets based on the source project' and 03:23 'measure your own' cover the budgets below the table. | Layer documents by read frequency; keep the always-read layer small. |
| 2 | `06-review-verify-close.md:75` | "\| Verification-to-production ratio \| Process weight \| ≤2:1 sessions \| ≥5:1 (the audit arms race, pitfall 6) \|" | Ratio thresholds (also 07:14 and 07:36). 'Sessions' as the unit assumes chat-session tooling. | No. | Track verification cost against production cost. |
| 2 | `01-before-you-start.md:52` | "one reviewer caught roughly 60 % of defects, three about 85 %, five about 92 % (an estimate, not a measured detection rate)" | Detection figures that justify five reviewers. | Yes: labeled as an estimate. It is still the only stated basis for the fixed count (02:62 adds 'on several occasions'). | Different model families catch different defects. |
| 3 | `01-before-you-start.md:34` | "The source project used ~2,000 lines." | Split threshold (also 01:75 and 07:11). | Yes: labeled, and 01:31 'not laws of nature'. | Threshold is where your own partial edits start. |
| 3 | `07-pitfalls.md:16` | "Prompts over ~20 KB with fenced source blocks" | Size signal. | No. | Finished code embedded in a prompt. |
| 3 | `06-review-verify-close.md:87` | "On the source project it was ±40 %" | Uncertainty figure. | Yes, same sentence. | State the uncertainty. |
| 3 | `01-before-you-start.md:43` | "**1.5–3 hours of operator time and 7–8 LLM sessions**" | Cost per step. | Yes: 'On the source ESP32 project, the operator's estimate'; 01:45. | Measure cost per step. |
| 3 | `01-before-you-start.md:36` | "a 15 K-token methodology guide, a 30 K-token phase plan" | Document sizes of the source project. | No. | Reading counts against the context window. |
| 3 | `templates/consolidated-audit.template.md:3` | "or ≥3 sub-fixes" | Audit trigger count (also 06:33 'three or more sub-fixes'). | No. | Trigger by risk. |
| 3 | `README.md:63` | "\| Fix cycles per step (review rounds after the first PR) \| 2–6 \| 0–1 on refactoring phases; ≈1.0 on runtime-firmware phases \|" | Results table. | Yes: README.md:59 'Observed on one project; the time figures are the operator's estimates'. | None needed; it is a report. |

### (g) incident narrative carrying a rule

| Tier | Ref | Quote | Assumes | Labeled nearby? | Neutral mechanism |
| --- | --- | --- | --- | --- | --- |
| 1 | `05-keeping-the-producer-honest.md:13` | "**Example**: batch 1 prompts of one feature phase were produced by a Prompt Producer (highly capable frontier model) session." | Section 5.1 (lines 11-30) is the incident; the seven gates of 5.3 are derived from it and its F-1..F-8 table. | Yes: heading 'What went wrong on the source project'; 'Example'. | Prompt producers drift; check their output mechanically. |
| 1 | `templates/lint-prompts-starter.sh:14` | "$'L1\tPost-Merge Deliverables\tdocumentation deferred to after merge (allowed title: "Post-merge bookkeeping (tag and close only)")'" | The runnable linter ships five ERROR rules (lines 14-18) that are source-project incidents: a section title, '(for Human)', v-numbered references, a board IP, a YAML name. | Partly: line 9 'Edit the pattern lists below for your project'; L4, L5 say 'replace with your own'. lint-rules-starter.md:3 says a rule is added only after its class has recurred. | Empty rule list plus the mechanism (rule table, baseline mode, fixture per rule). |
| 2 | `04-writing-prompts.md:33` | "the source project's first batch failed on exactly that title" | A section-title wording rule (§9 name) carried by one incident; enforced by L1 (lint-prompts-starter.sh:14), L7 listed at lint-rules-starter.md:17. | Yes, same cell. | Step deliverables are in the change, not after merge. |
| 2 | `02-operating-model.md:99` | "The architecture-conditional stack hypothesis (RISC-V needs 20KB vs Xtensa 16KB)" | Truth-seeking rule illustrated by a firmware quote a non-embedded reader must decode. | Yes: 02:97 callout. | Check the fact before explaining it. |
| 2 | `04-writing-prompts.md:91` | "two auditors on the source project found a declaration-order error that a syntax-only compile would have caught in seconds" | Compile-before-dispatch rule carried by a C++ incident. 'declaration' appears on 7 chapter lines: 04:91, 05:28, 05:36, 05:46, 05:77, 07:16, 07:26. | Yes, in-sentence. | Code in prose is unchecked code. |
| 2 | `05-keeping-the-producer-honest.md:48` | "On the source project the process guide wins over the prompt-writing methodology." | Precedence line presumes two methodology documents; template header line 7 hard-codes 'Doctrinal precedence ... <process guide> governs'. | Yes, in-sentence. The template line is unlabeled. | One binding document, or a stated order. |
| 2 | `templates/agent-prompt.template.md:22` | "- <errata id>: <one line>" | Template assumes an errata and lessons corpus with ids (line 23) and numbered critical rules (line 71 'Rule <n>'). | No. | Prompt names the few constraints that apply. |
| 2 | `templates/lint-rules-starter.md:5` | "## Rules the source project implemented (L1-L7)" | The lint specification is the source project's rule history. | Yes: heading, and a 'Generalize to' column (line 9). | Add a rule when a defect class recurs. |
| 2 | `01-before-you-start.md:29` | "In the project there were two monoliths (a 4,300-line C++ header and a 4,000-line JavaScript file)." | File-size and fragment rule (class c) comes from this incident. | Yes: 'On the source ESP32 project'. | Agents edit reliably only what they can hold whole. |
| 3 | `02-operating-model.md:13` | "> **Why all in-PR.** Here is a lesson from the source project with the attempt to put documentation "after merge"." | In-PR rule justified by the incident. | Yes. | State and docs ship with the change. |
| 3 | `02-operating-model.md:84` | "> **From the source project.** Three sources disagreed about whether the project's critical crash bug was fixed" | Hierarchy rule illustrated by incident. | Yes. | Rank sources by question. |
| 3 | `02-operating-model.md:115` | "> **From the source project.** A calendar drafted in a separate conversation set the v1.0 date around fixing a bug that the code had already fixed" | Assumption-audit rule illustrated by incident. | Yes. | Check assumptions before planning. |
| 3 | `03-state-and-continuity.md:49` | "The source project lost a critical health-check recommendation for six weeks" | Routing rule carries its incident inside the rule bullet. | Yes, in-sentence. | Every recommendation becomes a tracked item. |
| 3 | `03-state-and-continuity.md:88` | "> **From the source project.** The restart found: a bundle of eight prompt fixes that was produced and never committed" | Restart protocol illustrated by incident. | Yes. | After a pause, reconcile repo, docs and last session. |
| 3 | `04-writing-prompts.md:74` | "a version-bump script on the source project touched six source files and regenerated six artifacts" | Scope side-effect rule carried by a version-bump incident. | Yes, in-sentence. | Allow-list covers tool side effects. |
| 3 | `04-writing-prompts.md:70` | "count *definitions* not usages when a symbol appears in the prompt's own sample code" | Rule about grep-count checkpoints over embedded sample code, from one incident. | Yes: 04:68. | Checkpoint expectation must be derived from the tree, not from the prompt. |
| 3 | `04-writing-prompts.md:80` | "On the source project a stale address and a renamed config file cost one full device-test cycle" | Embedded-fact rule illustrated by device incident. | Yes, in-sentence. | Embedded facts go stale. |
| 3 | `05-keeping-the-producer-honest.md:34` | "At one point the project had 67 critical rules, nine errata, seven lint rules with an eighth planned" | Rule-budget argument rests on the source project's counts. | Partly: says 'the project'. | Fewer prose rules; lint what recurs. |
| 3 | `07-pitfalls.md:30` | "On the source project a plan step assumed the firmware framework could act as a Zigbee coordinator while running a Wi-Fi access point for provisioning." | Pitfall 12 illustrated by a firmware case. | Yes, in-sentence. | Cite current documentation for each capability a plan relies on. |
| 3 | `07-pitfalls.md:5` | "All twelve occurred on the source project." | Pitfall list is one project's incident list. | Yes. | Pitfalls with signal and prevention. |
| 3 | `06-review-verify-close.md:64` | "skipping closure is how the source project arrived at a plan that contradicted its decision log" | Closure rule justified by incident. | Yes. | Route open items at closure. |
| 3 | `01-before-you-start.md:68` | "> **From the source project.** The operator's own note when the project resumed after a pause" | Operator-attention rule illustrated by quote. | Yes. | Prompts need checking too. |
| 3 | `05-keeping-the-producer-honest.md:77` | "> **From the source project.** Two auditors caught the declaration-order defect (F-6); a third did not." | Closing rule illustrated by incident. | Yes. | Remove the failure mode instead of watching for it. |

## 6. Parts checked and found free of these assumptions

- `templates/scope-gate.py`: uses only git. The default target `origin/main` (line 41) can be replaced with `--target` or `--base` (lines 41-42). 0 items.
- `templates/decision-log.template.md`: 0 items.
- `00-minimum-workflow.md`: 0 incident-narrative words by the count in section 3. Its eight rules (lines 7-14) name no board, no version file, no bot and no reviewer count. Rule 6 (line 12) says "on hardware or against a live service", which covers both cases.
- `04-writing-prompts.md:109-118` (section 4.9, permissions): no source-project term; `AGENTS.md` is given "for example" (line 116).
- `02-operating-model.md:88-95` (section 2.6, the four rules and the evidence order): neutral. The narrative is in the callout that follows (lines 97-99).
- `04-writing-prompts.md:50-64` (checkpoint failure comment and the checkpoint versus test distinction): neutral apart from the example path at lines 44 and 66.

## 7. Observations (facts first, then opinion, labeled)

Facts:

1. `README.md:9` says the guide "does not assume any particular language, framework, or vendor". The templates contain literal lines that do: `cat VERSION` (`templates/agent-prompt.template.md:46`), "Issues auto-close via `Fixes #N`" (`templates/agent-prompt.template.md:136`), "open a DRAFT PR" (`templates/setup-and-review.template.md:14`), "`.github/copilot-instructions.md`" (`templates/README.md:19`).
2. 36 of the 122 items are in `templates/`. The templates are what `templates/README.md:3` tells an adopter to copy. Several of those lines are fixed text, not `<placeholders>`: the VERSION command, the generated-files reviewer check (`setup-and-review.template.md:37`), the device-evidence reviewer check (`setup-and-review.template.md:42`), the target-address row (`planning-assumption-audit.md:11`), the generated-artifact and pipeline bullets (`CURRENT-STATE.template.md:63-64`).
3. The adaptation section `README.md:73-85` covers class a (line 79, "Board evidence → API and integration checks"), touches class d for prototypes (line 82) and class e for large teams (line 83). It says nothing about classes b, c or f.
4. The words "parallel" and "concurrent" do not appear in the chapters or templates. "concurrent" appears once, in `README.md:83`, in the row for large teams. The stated audience includes "a small team" (`README.md:9`). The serial assumptions (class e) are therefore not labeled for the audience the guide names.
5. The KPI targets (`06-review-verify-close.md:70-75`) have no source-project label in section 6.5, and the general label at `README.md:14` does not name them. One of them equals a source-project figure reported elsewhere: "≤3 h operator time" against "~3 h operator time per step (est.)" (`README.md:64`).
6. `templates/lint-rules-starter.md:3` and `:34` say a lint rule is added only after its defect class has recurred. `templates/lint-prompts-starter.sh:14-18` ships five ERROR rules modeled on the source project's recurrences (L4 and L5 carry placeholder values and say 'replace with your own'). An adopter who runs the starter unedited enforces rules for defects that have not occurred in their project. The script says to edit them (line 9).
7. Probe (throwaway repo under the scratch folder, `probe/`): `CURRENT-STATE.template.md` copied as `CURRENT-STATE.md`; branch A and branch B each rewrite line 3 (`_Last verified`) and line 4 (`_Next action`), as `templates/agent-prompt.template.md:94` asks every step to do ("bump Last verified; What just shipped; What's next"). Merging A then B into main: `CONFLICT (content): Merge conflict in CURRENT-STATE.md`, exit 1. Two open steps cannot both merge without a manual resolve of the state file.

Opinion:

- Classes a, b and c are mostly removable by making a line conditional ("if the project has generated files", "if the step deploys") or by replacing a literal with a placeholder. This does not change the method.
- Classes d and e need a decision, not a wording change: review depth as a function of risk instead of a fixed five, and state that more than one open step can update without conflict. These two classes hold 10 of the 24 tier-1 items.
- Class f: the numbers can move to the results section (`README.md:57-66`) or the example folder, leaving the measure and "set your own baseline" in the rule.
- Class g: the incident can move to `examples/` and the rule can keep one line. By the count in section 3 this would remove up to 14 % (B) to 22 % (C) of the words in the nine files. This range depends on my markers and judged lines.

## 8. Limits of this inventory

- Line selection and tiers are judgment. The quotes and line numbers are checked; the classification is not checkable by command.
- Some lines carry two classes (for example `03-state-and-continuity.md:64` is listed under b and e, `templates/README.md:19` under c and d). They are counted once per class.
- I did not read other branches, `/home/user/Planning-Workflow`, or the earlier audits for this task, so this inventory is independent of them and may repeat or miss what they list.
- The one note marked "Inference" in section 5 (`templates/CURRENT-STATE.template.md:65`) compares a template line with the adopter's `AGENTS.md` as shown in my session instructions; I did not trace the template line's history.
