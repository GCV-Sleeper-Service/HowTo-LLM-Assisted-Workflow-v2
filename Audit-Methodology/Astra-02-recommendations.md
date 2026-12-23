# Eight edits to the workflow guide, in order

[Guide v2.3.1][revision] · [Audit and supporting evidence](01-audit.md)

Keep the human merge decision, bounded changes and the [distinction between requirements, code and observed behavior][meaning]. These edits use the existing PR, state file and review process.

## Fix before the next use of the templates

1. **Separate review from merge approval.** Move final audit completion and any pending runtime checks out of the [external reviewer’s pass criteria][external] and into the operator’s [pre-merge checks][accept]. Record the revision each result covers. After fixes, rerun scope on the final diff and refresh affected evidence. This removes the circular requirement and catches stale results.

2. **Make safe publication part of the [minimum workflow][mini].** Use the same wording wherever raw outputs are requested. “Inspect before posting. Include the relevant result, remove secrets and private data, and mark omissions.” Qualify the [scripts row][adapt] so irreversible changes always escalate. A short script can still affect live data.

3. **Make [preflight comparisons][gate] executable.** Compare the actual version and count with their expected values. Stop on mismatch or read error. Extend the [existing tests][tests] so a wrong version or count stops the block even when the build would pass.

## Repair continuity

4. **Shorten [restart steps 4–5][restart].** Point to the [existing checklist][checklist]. Revalidate unfinished proposals, discard obsolete ones and keep code out of the documentation PR. An unapplied suggestion may have expired.

5. **Complete the [state template][statedata].** Give every deployment target one row with its name, address or approved reference, deployed version, commit and verification date. Link to an existing inventory if available. The [handoff][handoff] needs targets even when no metric was sampled.

## Remove rules that overstate the evidence

6. **Replace [automatic keep or revert][decision] with a comparison.** For similar steps, compare operator hours per step and escaped defects per step over equal observation periods. Separate defects by severity. Mark outcomes still awaiting observation. Different batch sizes can reverse the conclusion.

7. **Tie [additional reviews][escalate] to a specific risk.** Keep independent review. Add a specialist or test when a specific failure remains uncovered. Present [fixed staffing][tiers] as one project’s choice.

8. **Narrow the [claims about first-pass success][precision] and [checkpoint effects][claim].** For example, “The project reported 0–1 fix cycles on refactoring steps while using this method.” Drop [rule counts as proof][count]. Use the existing evidence on defects and operator time to judge results.

[revision]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/tree/450c4463832975ca51b5a0929630ab30ac464db4
[meaning]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/02-operating-model.md#L66-L74
[external]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/setup-and-review.template.md#L28-L44
[accept]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/agent-prompt.template.md#L111-L116
[mini]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/00-minimum-workflow.md#L3-L14
[adapt]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/README.md#L73-L85
[gate]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/agent-prompt.template.md#L41-L54
[tests]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/tests/run-tests.sh#L71-L94
[restart]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/03-state-and-continuity.md#L78-L90
[checklist]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/restart-checklist.md#L24-L37
[statedata]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/CURRENT-STATE.template.md#L39-L49
[handoff]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/templates/session-handoff.template.md#L5-L13
[decision]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/05-keeping-the-producer-honest.md#L66-L75
[escalate]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/00-minimum-workflow.md#L16-L24
[tiers]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/02-operating-model.md#L50-L64
[precision]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/04-writing-prompts.md#L9-L17
[claim]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/04-writing-prompts.md#L37-L41
[count]: https://github.com/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/blob/450c4463832975ca51b5a0929630ab30ac464db4/05-keeping-the-producer-honest.md#L52-L58
