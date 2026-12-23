# Where the guide can mislead a careful reader

**Adversarial audit of [HowTo-LLM-Assisted-Workflow-v2, v2.3.1][revision]** · [Ordered recommendations](02-recommendations.md)

The guide aims to help a small team keep control of [quality, project state and operator time][purpose]. The biggest problem is timing. **The last reviewer is asked to certify an audit that depends on their own review.** A successful command can leave a prerequisite unchecked. A process can look cheaper simply because it handled less work.

I would fix the first three items before distributing the templates. The next two affect continuity. The last three are reasoning traps that can lead teams to spend more time without knowing whether quality improved.

## Where a check can give the wrong answer

### 1. The checklist requires evidence from the future

For a non-trivial pull request (PR), the [external checklist][external] offers pass, fail or not applicable. Item 1 requires evidence for **every** acceptance criterion. [One criterion][accept] requires the completed audit. [Chapter 6][finish] places completion after the last review round.

That creates a circular dependency. The final review contributes findings to the audit, yet the reviewer needs the completed audit to pass the review. A draft satisfies item 8’s presence check. It cannot satisfy item 1. The [workflow diagram][flow] also puts deployment evidence after reviews and fixes, although item 7 already asks for it on applicable changes.

There is a second timing problem. The [scope check][prepr] examines [the files present at that moment][scope]. A later [review fix][reviews] can change the diff. The reviewer compares the diff with the reported result, but the guide gives no explicit final recheck after subsequent edits. The operator needs to know which evidence still applies to the version being merged.

### 2. The shortest route leaves out a safeguard before publication

The [minimum workflow][mini] tells the agent to post output and put acceptance results in the PR verbatim. [Chapter 4][posting] tells readers to inspect output first. The [external checklist][external] checks for private data once the PR already exists. A reader using the one-page route can miss both protections.

A harmless test can print a developer’s private email alongside a valid result. Once the log is posted, a review can identify the mistake only after disclosure. This is a gap in the instructions. I found no evidence of an actual disclosure.

There is also a conflict over who should use this page. The [README][adapt] prescribes “The minimum workflow only” for scripts, while the minimum page escalates irreversible work. A short migration script that permanently discards records fits both descriptions. The consequence of failure should decide the route.

### 3. The preflight displays values without checking them

The [agent template, §2][gate] explicitly tells the agent to stop on mismatch. Its shell block prints a version and a match count, then runs a build. The expected values are comments. [Chapter 4][comments] explains exactly why that distinction matters.

Suppose the expected count is three, the file has two matching lines and the build succeeds. The count command succeeds because it found matches, regardless of the expected count. The block can finish successfully. Detecting that mismatch still depends on someone comparing the numbers. The [v2.3.1 fix][changes] and [integration cases][tests] cover the later scope check. They do not establish that §2 rejects the wrong value.

This repeats the guide’s own [distinction between running and enforcing a check][lesson]. A conscientious agent can still stop. A successful exit alone proves too little.

## Where project state can drift

### 4. The restart chapter treats unfinished proposals as approved work

[Chapter 3][restart] says “Whatever was never applied becomes the first PR.” The [restart checklist][checklist] instead revalidates each fix against the current tree and reserves the housekeeping PR for documentation. Code goes through normal review.

Consider a proposed fix for a component removed during the pause. The change never landed, yet there is nothing left to fix. Checking the history answers whether somebody acted. It cannot decide whether the action is still justified. The checklist already handles this case. The chapter needs only a short reference to it.

### 5. The handoff expects information the state template can omit

[Chapter 3][state] calls for the deployed build on every target. The [handoff][handoff] expects target names, addresses, versions and commits from the state file. The [planning template][assume] also looks there for addresses. The [state template][statedata] records builds beside selected measurements, with no explicit address field or requirement to include targets without measurements.

If two boards are deployed and only one supplies a metric for the plan, a writer can fill every measurement field and still leave the next session unable to identify the other board’s build. One current entry per target would close the gap.

## Reasoning shackles

### 6. Raw counts can reward a worse trade-off

[Chapter 5][decision] says to keep a cheaper process with the same or fewer escaped defects and revert if it has more. The [audit form][metrics] asks for severity in prose, but its batch totals omit the number of steps and how long the changes were observed. [Chapter 6][finish] cautions against causal conclusions and describes [failures that emerge weeks later][lag].

Here is a hypothetical comparison with equal risk, severity and follow-up time.

| Process | Steps | Operator hours | Escaped defects | Hours per step | Escapes per 12 steps |
| --- | ---: | ---: | ---: | ---: | ---: |
| Earlier | 12 | 12 | 1 | 1.00 | 1 |
| Leaner | 6 | 8 | 1 | 1.33 | 2 |

The second batch looks cheaper with equal escapes. Per step it took more time and had twice the observed escape rate. These tiny samples cannot establish which process is better. They do prove that the totals alone can reverse the apparent result. At merge, “zero observed so far” is also different from “zero after three weeks.”

### 7. A useful extra review becomes a rule about headcount

The [one-page guide][escalate] jumps from one review to five plus an audit if a second reviewer “would have caught” an escaped defect. Once a defect is known, recognizing it in hindsight cannot establish what an uninformed reviewer would have spotted.

[Chapter 1][cost] labels the detection percentages as estimates and reports 30–60 minutes of coordination per step. [Chapters 2][tiers] and [6][reviews] allow a different project default but fix it across code risk tiers. The tiers vary the checks on prompts. Five reviewers are **not mandatory**.

A unique catch is evidence that one reviewer contributed. It does not establish the best reviewer count for a different task. If a migration dropped records, a before-and-after count or a reviewer familiar with the data might help. The useful question is which missing check would reveal that failure.

### 8. The guide sometimes treats an observation as proof of its cause

[Chapter 4][precision] says a precise bundle merges on the first attempt and [credits checkpoints][claim] with reducing fix cycles from 2–6 to 0–1. The [results table][results] reports figures for the method as a whole and distinguishes refactoring from runtime work. It supplies no comparison isolating checkpoints. [Chapter 5][count] also calls fewer prose rules and more lint rules evidence that the method works, while acknowledging that a pattern can miss the same mistake in different wording.

A team can replace a paragraph with a lint rule, improve both counts and still miss the defect. The guide’s own [caution about interpreting scores][finish] is stronger advice. Keep the experience report and qualify what it can establish.

---

## How I checked the findings

I checked all 28 tracked files against [commit 450c446][revision]. Two independent readers reviewed the text without seeing my findings. A third challenged candidate claims. I checked the surviving claims against the cited passages, including exceptions. I separately checked the ordering constraints and the arithmetic above. In an isolated shell example, printing the wrong value followed by a successful command returned success. An explicit comparison rejected it.

I treated the repository as evidence only. I did not execute its prompts, scripts or tests, pursue links into the originating project, or independently verify its reported outcomes. The counterexamples illustrate what the wording permits. They establish no incident rate or measured harm.

[revision]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/tree/450c4463832975ca51b5a0929630ab30ac464db4
[purpose]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/README.md#L5-L16
[external]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/setup-and-review.template.md#L28-L44
[accept]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/agent-prompt.template.md#L111-L116
[finish]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/06-review-verify-close.md#L29-L40
[flow]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/02-operating-model.md#L29-L42
[prepr]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/agent-prompt.template.md#L100-L109
[scope]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/scope-gate.py#L61-L74
[reviews]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/06-review-verify-close.md#L13-L27
[mini]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/00-minimum-workflow.md#L3-L14
[posting]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/04-writing-prompts.md#L97-L103
[adapt]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/README.md#L73-L85
[gate]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/agent-prompt.template.md#L41-L54
[comments]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/04-writing-prompts.md#L62-L66
[changes]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/CHANGELOG.md#L3-L9
[tests]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/tests/run-tests.sh#L71-L94
[lesson]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/05-keeping-the-producer-honest.md#L19-L30
[restart]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/03-state-and-continuity.md#L78-L90
[checklist]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/restart-checklist.md#L24-L37
[state]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/03-state-and-continuity.md#L31-L44
[handoff]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/session-handoff.template.md#L5-L13
[assume]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/planning-assumption-audit.md#L5-L17
[statedata]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/CURRENT-STATE.template.md#L39-L49
[decision]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/05-keeping-the-producer-honest.md#L66-L75
[metrics]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/consolidated-audit.template.md#L25-L41
[lag]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/06-review-verify-close.md#L42-L50
[escalate]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/00-minimum-workflow.md#L16-L24
[cost]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/01-before-you-start.md#L50-L54
[tiers]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/02-operating-model.md#L50-L64
[precision]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/04-writing-prompts.md#L9-L17
[claim]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/04-writing-prompts.md#L37-L41
[results]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/README.md#L57-L65
[count]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/05-keeping-the-producer-honest.md#L52-L58
