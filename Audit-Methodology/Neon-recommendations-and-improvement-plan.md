# Recommendations & Improvement Plan: `HowTo-LLM-Assisted-Workflow-v2`

- **Target:** `GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2` (`v2.3.1`, commit `450c446`)
- **Goal:** Bring the guide closer to its stated goal (*project-agnostic, multi-vendor AI development without losing control of quality, state, or operator time*) **without adding process weight** and **without repeating past guide pitfalls** (v1 prose bloat, v2.2 unshipped template fixes, v2.3 partial template/prose retrofits, F-7 silent-pass gates).
- **Companion Audit:** See [pitfalls-and-reasoning-shackles.md](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/78327024-2943-49ae-ba36-18d19f7f9717/pitfalls-and-reasoning-shackles.md) for all Finding IDs (`RS-*`, `PF-*`, `GT-*`, `DOC-*`) and replayed Evidence IDs (`E-1`–`E-9`).

---

## Execution Order Overview (Why This Sequence)

| Wave | Theme | Findings Addressed | Net Complexity Effect |
| --- | --- | --- | --- |
| **Wave 1** | **Repair broken gates & tests first** | `GT-1`, `GT-2`, `GT-3` | **Fixes** existing tools (no new concepts) |
| **Wave 2** | **Unblock lifecycle deadlocks & role inversions** | `PF-1`, `RS-1`, `RS-2`, `PF-3`, `PF-2` | **Simplifies** workflow (removes redundant loops & deadlocks) |
| **Wave 3** | **Remove reasoning shackles & harden trust boundaries** | `RS-3`, `RS-4`, `PF-4` | **Simplifies** prompts & scales review cost with risk |
| **Wave 4** | **Sync templates/prose, align epistemic labels & lock parity in CI** | `DOC-1`, `DOC-2` | **Prevents** future v2.2/v2.3 patch drift |

> [!NOTE]
> **Why this order matters:** Wave 1 fixes the test harness first so Waves 2–4 are mechanically verified. Wave 2 settles the operating model *before* Wave 3 adjusts prompt/review mechanics. Wave 4 synchronizes prose and templates *last* — once all structural edits have settled — so chapters are edited once instead of drifting again.

---

## Wave 1 — Repair Executable Gates, Templates, and Tests (Do First)

Fix every silent-pass defect before touching methodology prose so CI actually guards the rest of the work.

1. **Fix vacuous tests, adopter paths, and temp-dir leaks in [run-tests.sh](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/tests/run-tests.sh)** (`GT-1`, `E-1`, `E-2`)
   - **What:**
     - Change line 64's baseline fixture to a line that actually matches `L2` (e.g., `# ## Device testing (for Human) - old` or `## Device testing (for Human) - old`) so `grep -Fxq` vs `grep -Fq` is genuinely tested.
     - Capture stdout in `lint()` and assert `WARN` output on line 57 (so deleting `WARN_RULES` fails the suite).
     - Parameterize `GATE`, `LINT`, and `TEMPLATE` via env vars with sane defaults (`GATE="${GATE:-...}"`) and fail fast if a target script does not exist (eliminating false `exit 2` passes on missing files).
     - Track created `mktemp -d` paths and clean them up via `trap` on `EXIT`.
   - **Why:** Eliminates proven mutant survival (`31/31` pass on broken code) and makes `run-tests.sh` usable in the adopter layout described in [templates/README.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/README.md#L14-L15).

2. **Fix silent-pass regex errors and spec mismatches in [lint-prompts-starter.sh](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/lint-prompts-starter.sh)** (`GT-2`, `E-3`–`E-6`)
   - **What:**
     - In `scan()` (`:34`), capture `grep`'s exit status explicitly: `0` = matches, `1` = no matches, `>=2` = abort non-zero (never swallow `grep` exit `2` with `|| true`).
     - Fix regexes to match [lint-rules-starter.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/lint-rules-starter.md#L11-L17) and [03-state-and-continuity.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/03-state-and-continuity.md#L68): anchor `L1` to headings (`^#`), drop `L3`'s trailing-space requirement and match `"see the previous prompt"` (with word boundaries), and implement `L6` as a multi-line window check (or explicitly narrow `lint-rules-starter.md:16` if starter stays single-line — do not leave spec and code disagreeing).
     - Fix `IFS= read -r` line splitting (strip only the leading `<lineno>:` via `${line#*:}` instead of `IFS=: read` so trailing colons are preserved) and compare baseline matches by **count** (`sort | uniq -c` / multiset) rather than set presence so duplicate violations cannot slip past `--baseline`.
   - **Why:** Eliminates a live F-7 failure where customizing a regex silently disables enforcement, and stops the starter linter from missing the guide's own examples.

3. **Make `agent-prompt.template.md` gates fail-fast, fix `scope-gate.py` provenance, and fix GitHub auto-close** (`GT-3`, `E-7`–`E-9`)
   - **What:**
     - In [agent-prompt.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md#L45-L54) (§2) and `:102-109` (PRE-PR), add `set -euo pipefail` and replace passive `# Expected:` comments in §2 with executable assertions (`test "$(cat VERSION)" = "..."`).
     - In [scope-gate.py](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/scope-gate.py#L68-L74), include `HEAD` short SHA, target ref, and changed/allowed path summary (or allowlist SHA-256) in the `PASS` line so Block B #2 (`setup-and-review:37`) is verifiable.
     - Eliminate cross-step stale `.git/scope-allowed.txt` reuse (`E-8`): either clear/overwrite it in Block A (`setup-and-review:10-12`), store it per-branch (`scope-allowed-<branch>.txt`), or read §3 directly from the committed step prompt file.
     - Add a bare `Fixes #<issue>` line in [agent-prompt.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md#L119-L131) (§8 PR description skeleton), not only in the PR title.
   - **Why:** Prevents silent exit-0 gate failures, eliminates stale-allowlist leaks in reused clones, makes pasted scope-gate output verifiable, and fixes §9 issue auto-closing on GitHub.

---

## Wave 2 — Unblock Lifecycle Deadlocks & Role Contradictions (Simplify the Core Loop)

Resolve structural contradictions in the operating model by **simplifying** broken rituals rather than adding compensating rules.

4. **Break the Consolidated Audit circular deadlock and end coder self-grading** (`PF-1`, `RS-1`)
   - **What:**
     - Remove the consolidated audit from pre-review Task Group N ([agent-prompt.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md#L97)) and from Block B #8 ([setup-and-review.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/setup-and-review.template.md#L43)).
     - Split cleanly: the coding agent may draft factual tables (finding list, disposition links), **but the final external reviewer or operator** owns the `PASS/FAIL` Verdict and grades `Agent autonomous decisions` (`helpful/harmful/neutral`). Require explicit operator sign-off whenever the coding agent marks a `HIGH`-severity review finding as "not warranted."
     - Make the post-review closure commit explicitly doc-only (or keep the audit as a PR comment/closure record rather than mutating reviewed code commits).
   - **Why:** Eliminates the unresolvable causal loop where reviewers check a file that cannot exist until after they finish, and closes the direct F-8 violation of letting a coding agent grade its own work.

5. **Eliminate the High-tier "scratch-branch → Markdown prose → weaker-coder paste" round-trip** (`RS-2`)
   - **What:**
     - Revise [02-operating-model.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/02-operating-model.md#L20-L60), [04-writing-prompts.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/04-writing-prompts.md#L91), and [05-keeping-the-producer-honest.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/05-keeping-the-producer-honest.md#L46) so High-tier steps choose one clean path:
       - **Option A (simpler):** Let the frontier model write and compile the High-tier code directly on the PR branch (keeping the prompt short: scope, invariants, rollback, acceptance criteria) and put the verification budget into reviewing the real PR diff and running hardware/staging tests.
       - **Option B (only if tool isolation forces prose):** Explicitly drop "never code" from `02:20` and scope prescriptive prompts to short interface/invariant snippets rather than 30 KB full-file code dumps.
   - **Why:** Removes a role contradiction, saves two redundant prose-audit sessions, eliminates transcription drift, and directly recovers operator time and context window.

6. **Stop Step N's coding agent from editing Step N+1's prompt/handoff** (`PF-3`)
   - **What:**
     - Replace the instruction in [02-operating-model.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/02-operating-model.md#L11), [03-state-and-continuity.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/03-state-and-continuity.md#L64), and [agent-prompt.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md#L98) so Step N's coder only writes a short **"Carry-forward deltas"** section inside Step N's session log / `CURRENT-STATE.md` — never editing Step N+1's prompt. Step N+1's producer reads those deltas when generating (or refreshing) Step N+1 under normal Chapter 5 gates.
   - **Why:** Preserves role separation, keeps Chapter 5 producer gates intact, and stops Step N's static §3 scope list from breaking whenever Step N discovers an assumption change.

7. **Add concise state-machine recovery rules and realistic scope boundaries** (`PF-2`)
   - **What (keep brief — one short subsection or checklist block each, not new chapters):**
     - **Resume after `STOP` / context exhaustion:** Add a 4-line "Resume Block" in [setup-and-review.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/setup-and-review.template.md) (check out existing branch, read last completed checkpoint + operator decision, skip completed task groups instead of re-running clean-tree Block A / pre-step §2).
     - **Deploy-fix loop-back & rollback rehearsal:** State in [02-operating-model.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/02-operating-model.md#L38-L60) that code edits triggered by deployment failures re-enter review, and add `04:117`'s rollback rehearsal as one checkbox in High-tier `agent-prompt.template.md` §7 and `setup-and-review.template.md` Block B.
     - **Pre-merge SHA, post-merge release, and concurrency honesty:** Remove post-merge `main` SHA from pre-merge `CURRENT-STATE.template.md:10` (record version + PR `#N`, or update deployed-build state via CI/tag automation on release rather than banning post-release state updates). Explicitly state in [README.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/README.md#L9,L83) that serialized single-PR-at-a-time execution is assumed whenever PRs edit root `CURRENT-STATE.md`, and add a 3-line rebase rule (re-run §2 + tests after rebase) plus a 4-line **emergency hotfix / revert** exception in [00-minimum-workflow.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/00-minimum-workflow.md) (fast revert/fix first, backfill state/review immediately after).
   - **Why:** Closes every dead-end state transition and eliminates impossible pre-merge SHA / post-merge release contradictions without adding heavy ceremony.

---

## Wave 3 — Remove Reasoning Shackles & Harden Trust Boundaries

8. **Separate assumption gates from post-edit assertions; drop brittle `grep -c == N` counts** (`RS-3`)
   - **What:**
     - Make the boundary in [04-writing-prompts.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/04-writing-prompts.md#L43-L93) and [agent-prompt.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md#L80-L90) unambiguous:
       - **Pre-edit assumption checkpoints (§2 / mid-step preconditions):** Fail → `STOP`, never alter expectations.
       - **Post-edit implementation checks (after task groups):** Treat as behavioral/structural verification the agent fixes within scope (just like unit tests).
     - Replace exact non-zero occurrence counts (`grep -c 'fn' == 3`) with **absence invariants** (`grep -c 'forbidden_pattern' == 0`), **symbol-existence checks** (`grep -q`), or **behavioral/unit/compile assertions** — especially for Intent-and-Acceptance steps. Note that adding a helper/test file requested by a reviewer requires an operator scope bump rather than silent preamble violation.
   - **Why:** Stops clean refactoring and valid review fixes from triggering false hard stops or compliance-theater code duplication.

9. **Scale review depth with risk tier and shift from upfront phase batching to just-in-time prompt production** (`RS-4`)
   - **What:**
     - Align [02-operating-model.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/02-operating-model.md#L58-L62) and [06-review-verify-close.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/06-review-verify-close.md#L13-L19) with [README.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/README.md#L52): let review depth scale with risk tier by default (e.g., Low: 1–2 automated/inline reviewers; Medium: inline + 1 external; High: full cross-vendor multi-turn review), keeping fixed 5-reviewer coverage as an explicit optional policy for safety-critical repos.
     - Resolve the [01-before-you-start.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/01-before-you-start.md#L48) vs [02-operating-model.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/02-operating-model.md#L25) contradiction: plan the whole phase (6–12 steps) in one planning session, **but produce prompt bundles just-in-time (1–2 steps ahead)** against the live merged `main` instead of batch-writing all 6–12 bundles upfront.
   - **Why:** Cuts Low-risk review fatigue by 50–70% and prevents Steps 2–12 from going stale before they ever run — removing the root cause of embedded-fact drift instead of policing it.

10. **Embed concrete trust-boundary guardrails into the templates** (`PF-4`)
    - **What:**
      - Copy a concise 2-line version of `04:116` (untrusted content boundary) directly into `agent-prompt.template.md` preamble and `setup-and-review.template.md:26`, specifying that the agent only acts on review comments from **allowlisted reviewers / after operator trigger**.
      - Add a 1-line automated secret-scan/redaction check (e.g., `gitleaks` / `trufflehog` / regex filter) to the PRE-PR gate before posting verbatim logs (`04:103`, `06:48`).
      - Correct [04-writing-prompts.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/04-writing-prompts.md#L113) from *"a token scoped to the repository and the branch"* to *"a repository-scoped token paired with server-side branch protection rulesets restricting push/merge."*
    - **Why:** Puts prompt-injection and secret-leak defenses where the coding agent actually sees and runs them, and replaces an impossible GitHub PAT claim with real enforcement.

---

## Wave 4 — Synchronize Templates, Prose, Epistemic Labels & Lock Parity in CI (Do Last)

Execute once Waves 1–3 settle, then add a lightweight automated parity check so v2.2/v2.3 drift cannot recur.

11. **Repair all cross-document and template-schema contradictions** (`DOC-1`)
    - **What:**
      - [CURRENT-STATE.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/CURRENT-STATE.template.md): restore the separate Deployment Targets table (`name | address | deployed version/SHA | verified on`) expected by `03:40`, `planning-assumption-audit.md:11`, `session-handoff.template.md:12`, and `lint-rules-starter.md:14`; fix the 5-col/4-cell row at `:43-45`; align the KPI table (`:67-75`) with `06:61,68-75` (phases as rows, include `Checkpoint saves`, `Preventable review findings`, and `Models/tools`).
      - [agent-prompt.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md): add scope-gate output and verbatim deployment evidence slots to §8 (`:121-131`); remove the misplaced Layer-3 `<process guide>` precedence line from `:7` (keep precedence on the producer side per `05:48`, or point coders to `AGENTS.md`).
      - [02-operating-model.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/02-operating-model.md#L70-L80), [03-state-and-continuity.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/03-state-and-continuity.md#L84-L86), and [04-writing-prompts.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/04-writing-prompts.md#L25-L60): finish the incomplete v2.2/v2.3 retrofits — pull `#2 measurements` and `#5 phase plan` out of the `02:72-80` single ranking so `02:70` holds (and align `03:84` / `restart-checklist:22`), align `03:85-86` with `restart-checklist.md:30-36`, and sync `04:25,52-60` with `agent-prompt.template.md:29-34,142-152`.
      - [planning-assumption-audit.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/planning-assumption-audit.md#L1-L24): clarify ownership (planner owns §§4,5,7 at plan time; producer adds §1 live-extract at bundle time — or split cleanly) and add the per-assumption verifying-command column required by `02:107`.
      - [README.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/README.md#L11): update reading order so readers read Chapter 6's review pipeline (`6.1–6.3`) *before* Step 1, and only defer `6.4–6.6` (phase closure/KPIs/calendar) until phase end.
    - **Why:** Every single one of these breaks a cross-file reference that an adopter hits on their very first phase.

12. **Calibrate epistemic claims, enforce the rule-weight legend, and decide the 150-line contract template** (`DOC-2`)
    - **What:**
      - Soften `README:7` (*"Every rule..."*) and `CHANGELOG:45` to distinguish **battle-tested practices** (from the 180+ PR history) from **v2 post-hoc reforms** still recommended for trial (`02:64` risk tiers, `04:95` intent-and-acceptance, `05:46` compile-before-dispatch, `05:58` 150-line producer contract).
      - Audit categorical phrasing against `README:14` on adaptable defaults (`02:9`, `02:62`, `04:101`, `06:13`).
      - Either ship a concrete ~100–150-line `producer-contract.template.md` (and minimal `AGENTS.template.md`) in `templates/`, **or** remove the `~150 lines` mandate in `05:58` so the guide doesn't mandate an unshipped artifact.
      - Fix the two minor README copyedits (`README:7` vs `:70` platform count; `README:66` explicit mention of L7 alongside L1).
    - **Why:** Makes the guide practice the exact truth-seeking honesty (`02:95`) it preaches.

13. **Add a tiny doc-and-template parity check to `tests/run-tests.sh` (Anti-Drift Lock)** (`DOC-1`)
    - **What:** Add ~20 lines of automated checks in `tests/run-tests.sh` verifying: (a) all internal Markdown links and `#anchor` slugs resolve, (b) every Markdown table row has the same column count as its header (would have caught `CURRENT-STATE.template.md:45`), (c) every `templates/*` file is listed in `templates/README.md`, and (d) key shared strings/headings (e.g., checkpoint-failure fields, `Fixes #` in §8, §2 `set -e` / executable checks) stay in sync across prose and templates.
    - **Why:** Applies the guide's own best principle — *replace prose discipline with a tiny CI check* — to the guide repository itself, preventing future v2.2/v2.3 half-applied patches without adding human review ceremony.

---

## Guardrails: How to Execute This Without Repeating Past Guide Pitfalls

1. **Net line-count budget:** Target **≤ 0 net prose lines added** across Chapters `00`–`07`. Every clarification in Waves 2–4 should replace redundant or contradicted paragraphs rather than appending new sections (avoiding v1's 100 KB bloat and Pitfall 7 doctrine attenuation).
2. **One atomic PR per wave (or small paired template+prose commits):** Never merge a template change without updating its chapter reference in the same PR (avoiding v2.2's lost template patch and v2.3's stale Chapter 4/3 prose).
3. **Test every gate negatively:** For every fix in Wave 1 and Wave 4 #13, prove the new test fails against the unpatched `v2.3.1` file before accepting it (the exact discipline introduced in `CHANGELOG.md:9,17`).
4. **Keep `00-minimum-workflow.md` one page:** Do not let Wave 2's hotfix note push Chapter 0 past one printable page; keep the minimum workflow genuinely lightweight.
