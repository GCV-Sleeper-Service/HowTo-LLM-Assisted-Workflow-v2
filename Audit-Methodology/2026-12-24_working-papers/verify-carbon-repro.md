# Verification of the Carbon audit, reproduction lens (label verify:carbon:repro)

Date: 2026-12-24. Author: Claude (Anthropic), one specialist agent in a multi-agent review. Read-only on the guide, the audits, the inputs and the adopter.

Scope: the 79 Carbon claims that the reconciliation of 2026-12-23 did not already settle (33 findings, 8 numbers, 38 recommendations). Claim ids and the "maps to" column come from `/home/user/audit-work/out/map-carbon.md`.

## 1. Method

- Guide: `/home/user/HowTo-LLM-Assisted-Workflow-v2` at `450c446`. I read README, chapters 00 to 07, every file in `templates/`, `tests/run-tests.sh`, `examples/esp32-gateway/README.md` and `CHANGELOG.md` in full, with line numbers.
- Adopter: `/home/user/ESP32-GW-multi-sensor` at `4f7384f`. The clone has full history (576 commits, not shallow), so no fetch was needed.
- Scripts and templates were copied to `/tmp/claude-0/s/983388445139/scratchpad/wf/carbon-repro/` and run there in throwaway git repositories. Every patched variant is a copy (`guide2` to `guide7`). `git status --short` is empty in both repositories after the work.
- References: `03:23` is chapter file 03, line 23. `template:58` is `templates/agent-prompt.template.md`, line 58. `setup:26` is `templates/setup-and-review.template.md`, line 26.
- Verdicts: confirmed, confirmed_narrowed, refuted, unverifiable. For a recommendation, confirmed means I ran it (or it is a plain text edit) and it does what it says without breaking another rule or gate.
- Severity is for the guide's stated goal (README:5-9): high, medium, low, not material.
- Token figures use 4 bytes per token. That is the guide's own ratio ("~2 K tokens" at 03:15 against "About 8 KB" at examples:54). No tokenizer was run, so every token figure is an estimate.

## 2. Result in short

| Kind | confirmed | confirmed_narrowed | refuted | unverifiable | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| finding | 10 | 20 | 3 | 0 | 33 |
| numeric | 3 | 5 | 0 | 0 | 8 |
| recommendation | 12 | 25 | 0 | 1 | 38 |
| all | 25 | 50 | 3 | 1 | 79 |

No claim reaches high. In every reproduced gate gap the gate fails closed, or the operator still decides and merges.

What the reproduction adds to the picture:

1. Carbon's executable claims reproduce. Every script probe gave the result Carbon reports (scope gate on `./path`, trailing space and non-UTF-8 input; L3 on "See step 2 below for details."; 29 of 31 test assertions with output discarded; the collision of two concurrent steps).
2. Carbon's adopter numbers reproduce, with three corrections to what they are said to show:
   - The 442 to 886 KB files are producer bundle-audit files, written by the planning session. They are not the coding agent's PR audits, which are 8 to 27 KB (N-10).
   - "16.9 MB" is disk usage. Tracked bytes are 15.9 MB, and 6.9 MB of that existed before the guide was adopted (N-11).
   - Finished production code is not the main content of the 200+ KB prompts. It is 35 % and 18 % of the two HIGH prompts and 2 % of the largest MEDIUM prompt. Supplied host tests are 36 to 52 %, prose 24 to 48 % (N-12). So recommendation 7 would not cut those prompts "at the root".
3. Three claims are refuted on the guide's text: the F-8 violation (RS-3.2b), the "deadlock" label (PF-4.0), and the 2:1 breach when reviews are counted (GT-4.1b). On all three the reconciliation is right.
4. Where Carbon and the reconciliation disagree on a fix, the reconciliation's factual objections reproduce in four cases (R3a alone, R4a for WARN rules, R10g before the merge, R11b's numbers). In four others its objection is a cost judgement or a prerequisite, not a failure (R2b, R4b, R4e, R10h). For R10h its stated reason does not match the guide's text.
5. One causal claim falls: the F-6 declaration-order error did not come from fragment concatenation. Both functions were in one fragment (RS-4.2).
6. One note in `map-carbon.md` is wrong: "three to six per day" is in the guide, at 01:43 (N-13).

## 3. Findings

### CC. Core conclusion. confirmed_narrowed, medium

Composite claim. The parts, checked separately below:
- Gates with enforcement gaps: confirmed (GT-1.1e, GT-1.2a, and the reconciliation's K01, K02, K09).
- Two concurrent steps collide: confirmed in a scratch repository (PF-2.1).
- Growth of the always-read files: confirmed on the adopter (N-02, N-04, N-06).
- An exact file list binds intent-tier steps: confirmed (RS-2a).
- "Moves engineering ... into pre-execution Markdown bureaucracy": opinion. The facts under it are narrower than stated (RS-1.1a, RS-1.3, N-12).

### RS-1.1a. "never code" against code-carrying prompts. confirmed_narrowed, low

- 02:20: "Subject to the gates in [Chapter 5](05-keeping-the-producer-honest.md); produces prompts, never code".
- 04:91: "**Prescriptive.** The prompt contains the finished code and exact insertion points."
- 05:46: "the producer drops it into a scratch branch and runs the assembly step and a syntax-only compile."
- 02:60 (High row): "Full prescription allowed; embedded code compiled before dispatch".

The three quotes are exact, so the literal texts do conflict. The process is intended, though: 02:60 and 04:91 state it openly. What needs fixing is the wording of one table cell at 02:20. The reconciliation (K20) is right on substance. Its "refuted" is too strong for the wording, which it concedes itself ("Only loose wording remains").

### RS-1.1b. Producer reading budget has no source code. confirmed_narrowed, low

03:23: "prompt production ≈ layers 1–3 plus the current phase plan (about 20 K tokens plus the plan, with the sizes in the table; measure your own)". Layers 1 to 3 are state, decisions and method (03:15-17). The line names no source code. But it is labelled approximate, and 05:42 has the producer pull values "out of the state file and live `grep`". It is an omission in a rough budget, not a ban on reading code. Carbon cites 03:22; the text is at 03:23.

### RS-1.3. Pays twice, moves verification to prose, against 05:64. confirmed_narrowed, medium

- At High tier the producer writes the code and the agent inserts it. That is by design, and the guide names the cost itself: 04:91 "A prompt with C++ in markdown has moved verification from the compiler to prose reviewers", README:51 the same. Its answer is compile-before-dispatch (05:46).
- 05:64 ("the cheapest way left to find defects was simply to run the prompt") belongs to the freeze rule (05:62: "when a phase is held up by process rather than by code"). It is an observation, not a rule that prescription breaks. No contradiction.
- Adopter: the two HIGH prompts carry 106,464 B and 43,265 B of production C++ (35 % and 18 % of the file). See N-12.

The reconciliation is right that this is not a contradiction. The cost is real and the guide says so.

### RS-2a. Exact file list on intent-tier steps. confirmed, medium

- 04:7: "Both use the same skeleton".
- template:16: "Do NOT make changes to files not listed in §3."
- template:58: "Files you MAY modify (complete list; nothing else)."
- 04:74: "List files, not descriptions."
- 04:93: "The agent writes the code; CI compiles it; reviewers review a real diff. Use it for low and medium tiers."

So the closed list, written before any code exists, binds Low and Medium steps too. No text relaxes it by tier. The gate exits 1 on any unlisted path (run, see GT-1.2a).

### RS-2b. Forces a local hack or a STOP. confirmed_narrowed, medium

- The STOP half is the guide's own rule: template:106 "Anything else: STOP", template:17, and exit 1 from the gate.
- No text lets the agent widen §3. The guide covers only tool side-effects (04:74-75, examples:34).
- "Local hack" is a prediction about agent behaviour. I could not check it.
- Adopter: my grep of the nine post-adoption step logs (`Docs/session-log-2026-1[12]-*.md`) and PR audits found no scope-gate stop. The cost showed on the producer side: scope lists of 37, 40 and 47 paths per step (`v7.7.2.1` prompt, §3: "scope list written: 37 paths"; session logs of v7.7.1.4 and v7.7.1.3, line 26).

### RS-2c. "nothing else" at 00:8. confirmed, low

00:8: "**Give the agent current context.** The state file (`CURRENT-STATE.md`) and the files the task touches - nothing else." Exact. It limits what the operator hands over. The guide does not say the agent may not read other files; 04:107 hands over "the repository and nothing else".

### RS-3.1a. Mid-tier coder judges five reviewers. confirmed_narrowed, low

Facts hold: 01:47 "Coding runs on mid-tier models with tool access"; 02:22 "Assess-then-fix loop is run by the coding agent, not the reviewers"; 06:27 "warranted / not warranted / not actionable". The operator also judges: 02:23 "judgment on findings", 01:61 "read every review left by agent reviewers". The model-tier mismatch is Carbon's opinion.

### RS-3.1b. Agent locked in §3 during review. confirmed_narrowed, low

No text widens §3 for review fixes (template:16; 06:25; setup:26). A valid finding in an unlisted file therefore needs the operator, or goes to an issue: 06:35 "fixed in this PR / tracked as issue #N / accepted with reason". "Cannot be fixed" holds only for that PR without the operator.

### RS-3.2b. Self-audit violates F-8. refuted (narrow form: medium)

- 05:19: "the eight failure modes that are encountered in the Producer session".
- 05:30, F-8: "Producer's self-analysis misattributes the root cause".
- 05:47: "no self-report file from the producer".

F-8 is scoped to the producer in all three places. The agent-written audit is not banned by it. The reconciliation (K13) is right. What remains is its narrow form: nothing makes a HIGH finding that the agent marks "not warranted" fail the agent's own verdict.

### RS-4.1. Fragment assembly presented as a general pattern. confirmed, low

- 01:35: "**Many vs. One: prefer many small files with a deterministic assembly step over one large file.** Process: agents edit fragments; a script produces the artifact; a CI check confirms the artifact matches the fragments."
- 07:11, CURRENT-STATE.template:63, template:61 and 01:74 carry the same pattern.

The text does not say this was the source project's answer to a framework that wants one header. Committing the artifact is implied (the identity check and the MAY list at template:61), not stated. It is worded as a preference ("prefer"), which README:14 makes a default.

### RS-4.2. Fragments created three failure classes. confirmed_narrowed, low

- Adopter fragments are not self-contained: `scripts/assemble-sensor-history.sh` joins them with `cat "${MODULES[@]}"` in a fixed order, and 5 of 9 fragments have no `#include` (among them `nvs-persistence.h`, 202,133 B).
- L6 and the regenerated-artifact scope entries exist only because generated artifacts are committed. Those two legs hold.
- The F-6 leg does not. In the prompt at `b64cd77` the calculator (Task Group 1, line 166) and the functions that call it are all in `firmware/core/nvs-persistence.h`. A declaration-order error inside one file happens in any C++ file.

### PF-1b. L3 as part of the growth mechanism. confirmed_narrowed, not material

L3 does forbid cross-prompt references (lint-prompts-starter.sh:16; 04:76; 03:68). But it acts on prompts, not on the state file or the decision log that PF-1 measures. On the adopter, lines repeated verbatim from the previous step's prompt are 6 to 16 % of unfenced prose (2,838 to 10,710 B per prompt). That is a lower bound, since reworded repetition is not counted.

### PF-1c. Growth repeats pitfalls 5 and 6; CRITICAL. confirmed_narrowed, medium

- Pitfall 5 (07:13), first clause "the corpus grows": measured. State file 7,943 B to 69,750 B; `prompts/` plus `Docs/` 6.90 MB at adoption to 15.93 MB.
- Pitfall 6 (07:14), signal "Verification-to-production sessions ≥ 5:1": cannot be checked. The adopter's KPI row reads "not recorded" for all three phases (`CURRENT-STATE.md:272`).
- PR mix after adoption (`8062726..4f7384f`, 25 merges): 9 versioned code steps, 16 other PRs. Nine documentation and tooling PRs came before the first code step.
- "CRITICAL" is Carbon's rating. Control is not lost; reading cost is. Medium.

### PF-2.1. Every PR edits the same singletons. confirmed_narrowed, medium

- Guide text is narrower than "every PR": the state file and changelog are deliverables of each agent prompt (template:94-95); VERSION moves only "when it changes shipped behavior" (02:10); the log gets a line only from a "session that makes an architectural choice" (03:72).
- Adopter, 25 merges after adoption: `CURRENT-STATE.md` changed in 25, `Docs/decisions/decision-log.md` in 25, `VERSION` in 9, `Docs/changelog.md` in 9.
- Reproduced: two branches that each make the template's edits conflict in four files (CHANGELOG.md, CURRENT-STATE.md, VERSION, decision-log.md).

### PF-2.3. Pre-merge deploys clobber shared targets. confirmed_narrowed, low

02:40-41 puts "Deploy + evidence in PR" before "Operator merges", and 04:115 says "Deployment targets are named in the prompt." Two steps in flight would deploy to the same named targets. The guide has no rule for it, because it describes one step at a time. Not reproduced (no target to deploy to).

### PF-3b. Handoff records the previous step's SHA. confirmed_narrowed, low

session-handoff.template:3 "Written inside PR #<previous step>", :10 "Commit on main (SHA) | | `git rev-parse --short origin/main`". Reproduced: inside an open step branch the command returns main before the merge, beside the branch's own bumped VERSION (`1.0.2` with the base SHA). The table is headed "State snapshot this step was written against" (:5), so the value is stale by one merge, not false. "Paradox" overstates it.

### PF-4.0. "Lifecycle deadlocks", HIGH. refuted (the gaps themselves: medium)

None of the three is a deadlock:
- Mid-step STOP: reproduced that a second Block A stops (`status --short` not empty; `git checkout -b` gives "fatal: a branch named 'step1' already exists", exit 128) and that pre-edit §2 counts fail. But the stop ends with "Awaiting operator decision." (template:151), and the operator can direct a resume.
- Review ordering: Block B allows "pass / fail / not applicable" (setup:32).
- Batch staleness: §2 stops; the prompt is produced again.

Each fails closed and costs operator time. The reconciliation (K04, K35) is right.

### PF-4.3b. No hotfix or rollback procedure. confirmed_narrowed, medium

`grep -iE 'hotfix|urgent|emergency'` over README, chapters and templates: 0 hits. Rollback appears as a per-change requirement (04:117 "carries a rollback path and the evidence that it was exercised once"), not as a procedure. Any merge to main, a hotfix included, changes the VERSION or the counts that a prompt produced earlier pins (same mechanics as PF-2.2).

### GT-1.1e. v2.3.1 moved the list into .git. confirmed, medium

CHANGELOG:7: "The list of allowed paths now lives inside `.git` (`git rev-parse --git-path scope-allowed.txt`) ... Before, the template had the agent create `allowed-paths.txt` in the working tree, and the gate then reported that file itself as out of scope." template:58: "That file sits inside `.git`, so it is never part of the change". The fix for one defect made the list uncommitted and invisible in the diff. Reproduced: `git diff --name-only main` written into that file gives PASS, exit 0, with 6 changed paths.

### GT-1.2a. §3 omits the §6 deliverables. confirmed_narrowed, low

template:59-61 has three placeholders: a code path, tool side-effects, a generated output. None names the five deliverables of template:94-98. Reproduced: with only `a.txt` listed, committing a state file, changelog, session log, audit and next handoff gives "FAIL: out-of-scope paths" for all five, exit 1. It fails closed, and a producer can list them. The adopter did (v7.7.2.1 prompt, §3). The defect is that the template does not remind the producer.

### GT-1.2b. `PR<n>` in the audit file name. confirmed_narrowed, low

templates/README.md:11: "inside each PR (`prompts/<phase>/<step>-PR<n>-audit.md`)". The number does not exist when the prompt is written (Block A opens the PR, setup:14). The gate has no globs: scope-gate.py:67 is a set difference, and a `PR*` entry fails (exit 1, reproduced). But the list file is written by the agent after the PR exists, so the agent can fill the number. The adopter did that with a script: "`...-PR<NN>-consolidated-audit-and-lessons.md`, the number of this PR" and `checks.sh scope <PR#> <YYYY-MM-DD>`. "Unrepresentable" overstates it.

Side effect to note, by inference from the same run: the reconciliation's change 4 fixes the list as a heredoc at production time. With this file name unchanged, the audit path could not be in that heredoc.

### GT-3.3b. L3 false positive. confirmed, low

Reproduced: `See step 2 below for details.` gives `ERROR    L3`, exit 1. The reconciliation's replacement pattern still matches it (count 1). A regex cannot tell an in-prompt "step 2" from another step's prompt, and 04:76 wants "see step 3's list" to fail. In the guide's vocabulary a step is a PR (02:10). The false positive fails closed.

### GT-4.1a. The ratio's formula. confirmed_narrowed, low

- 06:75: "Verification-to-production ratio | Process weight | ≤2:1 sessions | ≥5:1". No definition there, nor at CURRENT-STATE.template:74.
- 07:36 defines it once: "sessions spent on audits and methodology divided by sessions spent on steps that merge code. Above 2:1, look for pitfalls 6–7". Its 2:1 agrees with 06:75.
- 05:68-73 lists five counts and no ratio. None of them is "methodology sessions".

So: one definition, two undefined uses, and inputs that do not match the definition. Not a three-way conflict.

### GT-4.1b. Counting reviews breaches 2:1 on every step. refuted, low

By 07:36 reviews are not in the numerator. The arithmetic (five reviews against two producing sessions is 2.5:1) holds only under a definition the guide does not use, and fails for documentation steps with three reviewers. The reconciliation (K56) is right. The ambiguity that invites the reading is GT-4.1a.

### GT-4.2a. "More than one step old" from a date. confirmed_narrowed, low

03:48: "If `Last verified` is more than one step old"; CURRENT-STATE.template:3: "_Last verified: YYYY-MM-DD - <what was verified ...>_"; 07:38: "**Days since `Last verified`** ... More than one step". A date can be compared with merge dates in `git log`, so the rule can be evaluated, except when several merges fall on one day. Adopter, after adoption, by author date: 7 days with two or more merges, one of them with two code steps (2026-12-14).

### GT-4.2b. Every PR bumps `Last verified` without verifying. confirmed_narrowed, low

template:94 says "bump Last verified" with no check attached. CURRENT-STATE.template:3 does ask what was verified. Not observed on the adopter: the date stayed at 2026-11-14 through nine documentation and tooling merges (2026-11-15 to 11-22) and moved on steps with board evidence.

### GT-4.3a. Session log has no template. confirmed, low

`templates/` holds 12 files; none is a session log, and templates/README.md:5-17 has no row for it. template:96 gives its contents in one line ("context, changes, validation commands and outputs, stops and recoveries"). 02:11 and setup:43 require the file.

### GT-4.3b. Audit template reused for bundles. confirmed_narrowed, low

consolidated-audit.template.md:1: "# Consolidated audit - <step id or prompt bundle id> - PR #<n>"; :3: "Written inside the PR, completed after the last review round ... and for every prompt bundle at medium/high tier." For a bundle audit there is no review round, and the guide does not say which PR a bundle lands in. The fields are undefined for bundles, not impossible. The file name Carbon quotes is in templates/README.md:11, not in the template.

### GT-4.3d. README:43 list. confirmed, not material

README:43 names nine items. `templates/` has eleven files besides its README. `scope-gate.py` and `planning-assumption-audit.md` are not named.

### GT-4.4a. `./path` and trailing spaces. confirmed, low

Reproduced: `./a.txt` and `a.txt ` (trailing space) each give "FAIL: out-of-scope paths: 'a.txt'", exit 1; the bare path passes. Cause: scope-gate.py:47 strips only `\r\n`. Carbon cites :41-50. It fails closed.

### GT-4.4b. Non-UTF-8 input exits 1. confirmed, low

Reproduced: `UnicodeDecodeError` traceback, exit 1. The docstring (scope-gate.py:20-21) reserves 1 for out-of-scope paths and 2 for errors; :48 catches only `OSError`. It still fails closed.

### GT-4.4e. 29 of 31 assertions discard output. confirmed, low

`gate()` (run-tests.sh:19) is used 14 times, two `--base` cases (:42, :45) and `lint()` (:49, 13 uses) all send stdout and stderr to `/dev/null`: 29. The two template cases read output. Total 31.

## 4. Numbers about the adopter

| ID | Verdict | Measured | Command |
| --- | --- | --- | --- |
| N-02 | confirmed | 7,943 B at `b64cd77` (2026-05-10) | `git cat-file -s b64cd77:CURRENT-STATE.md` |
| N-04 | confirmed_narrowed | 69,750 B / 4 = 17.4 K tokens (estimate), above 03:24's "10–15 K" | `git cat-file -s HEAD:CURRENT-STATE.md` |
| N-06 | confirmed_narrowed | (69,750 + 128,003) / 4 = 49.4 K tokens (estimate) | same, plus the decision log |
| N-09 | confirmed | 273,141 B (v7.7.3.1) and 306,737 B (v7.7.2.2): 267 and 300 KiB. A third, v7.7.1.4, is 244,187 B | `ls -l` on `prompts/phase7/` |
| N-10 | confirmed_narrowed | 452,111, 458,136 and 907,185 B exist, but as producer bundle-audit files. The coding agent's PR audits are 8,225 to 26,570 B | `ls -l`, file heads |
| N-11 | confirmed_narrowed | Tracked bytes: prompts 12,133,157 + Docs 3,800,582 = 15.93 MB. `du -sk` gives 16,928 K. 587,220 B = `firmware/core/*.h` (389,914) + dashboard JS modules (197,306) | `git ls-files -z ... | xargs -0 cat | wc -c`, `du -sk` |
| N-12 | confirmed_narrowed | See below | fence parser |
| N-13 | confirmed | 01:43: "Mechanical refactoring steps ran at three to six per day"; README:64 and 01:43 for 1.4 days | text |

N-10 detail. Head of `v7.7.1.4-audit.md`: "# Audit file — v7.7.1.4 (R8), the producer audit of the bundle". Head of `v7.7.2.2-audit.md`: "Written by the planning session's tool `make_audit.py`". So Carbon's use of these sizes under "consolidated audits", and its link to the agent's self-audit, does not hold.

N-11 detail. At adoption (`8062726`) the same two directories already held 4,013,407 + 2,885,028 = 6.90 MB. Growth in the 37 days after adoption: +9.03 MB. Over the same days `firmware/core` grew by 196,769 B and the dashboard sources by 7,626 B. All non-generated sources (fragments plus `dashboard/core` and `dashboard/components`, CSS and HTML included) are 648,886 B.

N-12 detail, bytes per prompt:

| Prompt (tier) | Total | C++ labelled as a test | Other C++ | Other fences | Unfenced prose |
| --- | ---: | ---: | ---: | ---: | ---: |
| v7.7.2.2 (HIGH) | 306,737 | 111,635 (36 %) | 106,464 (35 %) | 15,477 | 73,161 (24 %) |
| v7.7.3.1 (MEDIUM) | 273,141 | 120,334 (44 %) | 5,703 (2 %) | 16,491 | 130,613 (48 %) |
| v7.7.1.4 (HIGH) | 244,187 | 127,122 (52 %) | 43,265 (18 %) | 4,448 | 69,352 (28 %) |
| v7.7.2.3 (MEDIUM) | 158,519 | 68,928 (43 %) | 5,535 (3 %) | 9,407 | 74,649 (47 %) |
| v7.7.2.1 (MEDIUM) | 115,699 | 47,782 (41 %) | 650 (1 %) | 9,010 | 58,257 (50 %) |

A block counts as a test when the line before it contains "test" (for example "Supplied text H6 — the host test of Task Group 1"). The MEDIUM prompts say so themselves: "this prompt gives the intent, the interfaces and the tests; you write the code" (v7.7.3.1, line 22). So three prompts exceed 200 KB, and embedded finished code is one cause of two of them. The largest single part of each is a supplied host test of 109 to 120 KB.

## 5. Recommendations

Each was tested where it is executable. "31 pass" means the guide's own `tests/run-tests.sh` passes against the patched copy.

| ID | Verdict | Result of the test or reading |
| --- | --- | --- |
| R-W1 | confirmed_narrowed, low | The guide says copy and adapt (templates/README.md:3; README:12). On the one adopter `scripts/scope-gate.py` is byte-identical to the template (0 differing lines, since `1a7bf84`); the linter was rewritten (427 lines against 65). |
| R1b | confirmed, low | One-cell label change at session-handoff.template:10. The reconciliation's change 14 also removes the cause. Either is enough. |
| R2a | confirmed_narrowed, medium | Prototype: §3 parsed from the prompt at the merge-base, fed to the unchanged gate. Valid change: PASS. Agent edits `c.txt` and adds it to the branch copy of §3: FAIL, exit 1 (the shipped self-written list gives PASS on the same tamper). Needs the prompt committed before the branch is cut, which the guide does not state, and backticked paths (the shipped §3 has one bullet without them). |
| R2b | confirmed_narrowed, medium | Depth-1 clone: exit 2. After `git fetch --unshallow`: PASS. Needs a committed list. The reconciliation's objections are prerequisites; the guide already assumes CI (01:78). The PR-label variant was not tested. |
| R2c | confirmed, low | Two added lines print each allowed path. 31 pass. |
| R2d | confirmed_narrowed, low | Plain text edit. The audit path needs R2e or a number filled at run time; the next step's handoff conflicts with template:64 ("`<other steps' files>`"). |
| R2e | confirmed_narrowed, low | Plain text edit. The template also serves bundle audits, so the PR audit needs its own fixed name; the adopter uses `<step>-audit.md` for the bundle audit. |
| R2f | confirmed_narrowed, low | 31 pass; `./a.txt` and `a.txt  ` then pass. Side effect: a file whose name ends in a space can no longer be listed (original exit 0, patched exit 1). |
| R2g | confirmed, low | `except (OSError, UnicodeError)` gives a one-line message and exit 2. 31 pass. |
| R2h | confirmed_narrowed, low | Full history works. Carbon's alternative, `git fetch origin main` alone, still exits 2 in a depth-1 checkout of the branch (no merge base). |
| R3a | confirmed_narrowed, medium | Alone, as the reconciliation says: wrong VERSION exit 0; a correct zero count aborts with exit 1. Carbon proposes it together with R3c; together the block stops correctly. |
| R3b | confirmed, medium | `set -euo pipefail` as the first line of the PRE-PR block: 31 pass. A two-command tail then stops on the first failure (exit 1 against exit 0). |
| R3c | confirmed_narrowed, medium | `test ... || exit 1` stops on a mismatch, on a missing file, and passes a correct zero count. It prints 0 bytes, so "<verbatim §2 output>" (template:122-123) would be empty. The reconciliation's `chk()` prints expected and actual. |
| R4a | confirmed_narrowed, medium | Fix inside `scan()`: a broken ERROR pattern exits 2; a broken WARN pattern still exits 0 (line 62 reads `scan` through a process substitution). 31 pass. The reconciliation's up-front check covers both. A WARN rule never fails the run anyway. |
| R4b | confirmed, low | Per-key counter, two added lines: 1 EXISTING and 3 ERROR for four copies, exit 1. 31 pass. It uses a bash 4 associative array and changes the documented key (:5-7). The reconciliation's "no edit" is a cost judgement. |
| R4c | confirmed_narrowed, low | Carbon's shape catches "see the previous prompt", "(See v7.7.1.2 prompt.)" and "see the prior handoff". It no longer catches "see step 3's list", the phrase 04:76 says lint should fail. |
| R4d | confirmed_narrowed, low | The one-line limit is real: `--check` and `--write` on two lines print no WARN. Aligning the wording is a one-line edit. lint-rules-starter.md:16 describes the source project's check, and L6 is advisory. I did not build the multi-line variant. |
| R4e | confirmed, not material | One line (a root temp directory and an EXIT trap): 0 directories left against 19. 31 pass. The leak is immaterial, as the reconciliation says. |
| R4f | confirmed, low | A case asserting `^ERROR    L1 ` on stdout passes (32 of 32). |
| R5c | confirmed_narrowed, medium | A line limit does not bound size. Adopter: the 100 smallest rows total 38,448 B, the last 100 total 112,603 B, against about 12 KB for "~3 K tokens". It also needs a definition of "active" that keeps 03:74 working. |
| R6b | confirmed_narrowed, medium | Per-PR changelog fragments merge with 0 conflicts (reproduced). Without a per-PR VERSION bump both builds report one version: §2's VERSION check and version-tied evidence (06:48, 02:73) lose their anchor. Updating state only at milestones reverses 02:11-13. |
| R6c | unverifiable | No mechanism is given, and an ephemeral environment does not exist for hardware targets. Needed only if concurrency is supported. |
| R7a | confirmed_narrowed, medium | Prescription is already optional at High tier ("allowed", 02:60). Removing it would cut the adopter's two HIGH prompts by 35 % and 18 %; supplied tests and prose stay. 04:95 asks for a trial first. It does not depend on the refuted K20. |
| R8a | confirmed_narrowed, medium | Needs a gate change, a small one: a two-line prototype that accepts directory prefixes in `--allowed` passes the 31 tests, passes edits and a new file under `src/api/`, and fails an edit under `src/auth/`. "Diff-size budget" and "justify in the PR body" are unchecked prose as proposed. |
| R8b | confirmed, low | Rewording of 00:8. No gate depends on it. |
| R8c | confirmed, low | Edit of 01:35. The generated-artifact rules still apply where artifacts exist. |
| R9a | confirmed_narrowed, low | Six places change (02:11, 04:30, 04:64, template:90, :96, setup:43). The log then leaves git. Adopter logs are 4,394 to 36,436 B. I did not check any platform's PR-body size limit. |
| R9b | confirmed_narrowed, low | Works for PR audits if the score counts (06:37) and the routing (06:38) also move. Bundle audits (05:47) still need the template. It removes one of the three copies of K18, as change 7 does from the other side. The primary source does not decide between them. |
| R9c | confirmed_narrowed, low | For PR audits only: 06:33-38 never asks for a verdict. Bundle audits need it (audit template:7), and there an independent auditor writes it. Not compatible with the reconciliation's change 8. |
| R9d | confirmed, low | No gate reads the grades. 06:36-37 and audit template:20-23, :32 change. |
| R10b | confirmed_narrowed, medium | After a context stop the last completed checkpoint passes on resume while pre-edit §2 counts fail (reproduced). After a failed checkpoint K it cannot apply: K fails again. Use the "Last completed checkpoint" of template:150. |
| R10d | confirmed_narrowed, medium | Re-running the PRE-PR gate and target checks works. Re-running exact-count checkpoints does not: one added call from a warranted fix fails the count (reproduced), which forces a STOP. The line exists twice (06:25, setup:26). |
| R10g | confirmed_narrowed, medium | Holds only as "after the previous step merges". Produced earlier, §2 pins the old VERSION and stops, or uses a predicted value that 05:42 and planning-assumption-audit.md:17 forbid. The reconciliation is right. |
| R10h | confirmed_narrowed, medium | Feasible as a note. Chapter 0 itself keeps the untrusted-output rule (00:26), so the reconciliation's stated conflict with 00:26 and README:14 does not hold. The real conflict is 00:3, which sends "anything a customer runs" to the full method. |
| R11b | confirmed_narrowed, low | Tiering fits README:14 and :16. The numbers 1, 2-3 and 3-5 have no source. The adopter tiered upward: PLAN-023 requires a third external review "on MEDIUM and HIGH firmware steps". The reconciliation is right to give no numbers. |
| R11c | confirmed, low | Plain text edit: state 07:36's definition at 06:75 and name the counts of 05:68-73 that feed it. |
| R11d | confirmed_narrowed, low | Edits at CURRENT-STATE.template:3 and template:94. Use the step id; the tag is created after the merge (template:135). |
| R11f | confirmed, not material | README:43 names 9 of 11 template files. |

## 6. Where Carbon and the reconciliation disagree: which side the primary source supports

| Claim | Reconciliation | Supported side |
| --- | --- | --- |
| RS-1.1a, RS-1.3 | K20 refuted | Reconciliation on substance; the literal wording conflict at 02:20 is real and low. |
| RS-3.2b | K13: not an F-8 breach | Reconciliation. |
| PF-4.0 | K04, K35: not a deadlock | Reconciliation. |
| GT-4.1b | K56: no breach by 07:36 | Reconciliation. |
| R3a | Not in §2 | Reconciliation for `set -e` alone. Carbon did not propose it alone. |
| R4a | Not inside scan() | Reconciliation: the WARN case still passes. |
| R10g | 1-2 steps ahead still stops | Reconciliation, if "ahead" means before the merge. |
| R11b | No per-tier numbers | Reconciliation. |
| R2b | CI variant declined | Neither is wrong. The objections are prerequisites; the gate runs in CI with full history. |
| R4b | Baseline copies: no edit | Carbon's fix works. Declining it is a cost judgement. |
| R4e | Trap declined | Carbon's fix works in one line. The leak is immaterial either way. |
| R10h | Lighter path contradicts 00:26 | The stated reason does not match the text. Chapter 0 keeps 00:26. The actual limit is 00:3. |
| R7a | Barred as resting on K20 | R7a does not need K20. Its claimed effect is overstated (N-12). |
| R9a, R9b, R9c | Incompatible with changes 6, 7, 8, 14 | Design choice. The text does not decide. |

## 7. Limits

- One adopter, the author's own project. Its numbers show what happened there.
- Token figures are bytes divided by 4.
- The fence parser labels a C++ block a test by the line before it. I spot-checked the five largest blocks of three prompts, not every block.
- The search for scope stops was a grep over the post-adoption session logs and PR audits. A stop worded differently would be missed.
- Not tested: a CI run on a hosted platform, the PR-label variant of R2b, any target lock (R6c), a multi-line L6, any platform's PR-body size limit.
- `/tmp` holds `tmp.*` directories that I did not create (my runs set `TMPDIR` to the scratch folder). I left them.

## 8. Commands, for replay

All under `/tmp/claude-0/s/983388445139/scratchpad/wf/carbon-repro/`.

- `guide/`: unchanged copy of `templates/` and `tests/` (only `/tmp/allowed` in the test script points to the scratch folder). `bash tests/run-tests.sh`: "31 passed, 0 failed", 19 directories left.
- `guide2/`: scope-gate.py with R2c, R2f, R2g. `guide3/`: PRE-PR block with `set -euo pipefail`. `guide4/`: linter with R4a. `guide5/`: linter with R4b. `guide6/`: tests with R4e and R4f. `guide7/`: scope-gate.py with directory prefixes.
- `fences.py`: the fence counter used for N-12.
- Adopter measurements: `git cat-file -s <commit>:<path>`; `git ls-tree -r -l <commit> -- <dir>` summed; `git diff --name-only <c>^1 <c>` over `git log --first-parent 8062726..HEAD`; `git show <c>:CURRENT-STATE.md | grep -m1 '^_Last verified'`.
