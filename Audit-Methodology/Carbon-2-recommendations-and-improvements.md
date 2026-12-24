# Prioritized Recommendations & Improvements for `HowTo-LLM-Assisted-Workflow-v2`

**Design Constraint:** Every change below brings [`HowTo-LLM-Assisted-Workflow-v2`](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/README.md) closer to its stated goal—*a fast, reliable, project-agnostic workflow for an architect-engineer or small team*—by **deleting redundant ceremony, closing concrete gate bypasses, and removing reasoning shackles**, never by adding new audit layers or longer prose rules.

---

## Wave 1 — Fix Broken Gates & Impossible Template Fields First
*Why first: Users copy `templates/` directly into their repositories ([templates/README.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/README.md#L3)). Broken scripts and impossible template fields fail immediately or provide false security (`F-7`).*

1. **Remove impossible post-merge `main` SHAs from in-PR templates (`PF-3`)**
   - **What to change:** In [CURRENT-STATE.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/CURRENT-STATE.template.md#L10), change `Current version: X.Y.Z (main at <short SHA>)` to record only the version (or *previous* baseline SHA), since git tags/history already map versions to merge SHAs. In [session-handoff.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/session-handoff.template.md#L10), label the SHA `Base commit on main when drafted` or resolve it live at Step N+1 start.
   - **Why:** An unmerged PR commit cannot contain the SHA `main` will get after merging that PR.

2. **Anchor `scope-gate.py` outside the untrusted agent and fix deliverable paths (`GT-1`, `GT-4`)**
   - **What to change:**
     - Parse allowed paths directly from a committed section of the prompt/task file (or run `scope-gate.py` in CI against a committed manifest/PR label) instead of having the coding agent write an unversioned `.git/scope-allowed.txt` ([agent-prompt.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md#L58), [L103](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md#L103)), and print the actual allowed list in `scope-gate.py` output.
     - Add the mandatory in-PR deliverable paths to `§3` of [agent-prompt.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md#L58-L62), and drop `PR<n>` from `prompts/<phase>/<step>-PR<n>-audit.md` ([templates/README.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/README.md#L11)) so the filename is known before the PR is opened.
     - In [scope-gate.py](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/scope-gate.py#L46-L59), strip whitespace/leading `./`, catch `UnicodeError` with exit `2`, and note `fetch-depth: 0` (or `git fetch origin main`) for CI runners.
   - **Why:** Eliminates self-attested scope theatre and stops valid deliverables from tripping the gate.

3. **Make `agent-prompt.template.md` gates actually fail closed (`GT-2`)**
   - **What to change:** Add `set -euo pipefail` to `§2` and `PRE-PR` in [agent-prompt.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md#L45-L54), [L102-L109](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md#L102-L109), and replace `# Expected:` comments in `§2` with executable `test "$(cat VERSION)" = "<expected>" || exit 1` assertions.
   - **Why:** Aligns the shipped template with Chapter 4's own rule ([04-writing-prompts.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/04-writing-prompts.md#L66)) that comments cannot fail.

4. **Fix `lint-prompts-starter.sh` fail-open regex handling, `--baseline` counts, and test cleanup (`GT-3`, `GT-4`)**
   - **What to change:**
     - Check `grep -nE` exit status in `scan()` ([lint-prompts-starter.sh](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/lint-prompts-starter.sh#L34)): allow exit `1` (no match), fail with exit `2` on invalid regexes instead of masking with `|| true`.
     - Compare occurrence counts (`<=` baseline count per rule+line) instead of `grep -Fxq` set membership ([L50](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/lint-prompts-starter.sh#L50)).
     - Fix `L3` ([L16](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/lint-prompts-starter.sh#L16)) to catch `"see (the )?(previous|prior|v...) (prompt|handoff)"` across punctuation/EOL without flagging `"See step 2 below"`, and update `L6` ([L21](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/lint-prompts-starter.sh#L21)) to scan a multi-line window (or update [lint-rules-starter.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/lint-rules-starter.md#L16) to match).
     - Add a `trap` cleanup for `mktemp -d` directories and assert rule IDs on stdout in [tests/run-tests.sh](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/tests/run-tests.sh#L14-L96).
   - **Why:** Prevents broken custom regexes and duplicated baseline debt from silently passing CI.

---

## Wave 2 — Cap Active-Context Growth & Enable Small-Team Concurrency
*Why second: Without eviction rules and singleton decoupling, the method exceeds its own token budgets within a few phases (`PF-1`) and deadlocks as soon as a second engineer joins (`PF-2`).*

5. **Add hard size budgets and eviction rules to `CURRENT-STATE.md` and `decision-log.md` (`PF-1`)**
   - **What to change:** In [03-state-and-continuity.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/03-state-and-continuity.md#L31-L51) and [06-review-verify-close.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/06-review-verify-close.md#L54-L63):
     - Enforce a hard ceiling (e.g., `<= 250 lines / 10 KB`, checked by CI) on `CURRENT-STATE.md`.
     - Route deferred recommendations to the **issue tracker** (with milestone/tag) rather than keeping an unbounded append-only table inside `CURRENT-STATE.md`; keep only active blockers for the current phase in `CURRENT-STATE.md`.
     - Split `decision-log.md` into active architectural invariants (`<= 100 lines`) and an archived log rotated at phase closure (never loaded by default).
   - **Why:** Prevents the 8 KB → 70 KB (`CURRENT-STATE.md`) and 128 KB (`decision-log.md`) active-context explosion observed on the source project (`E-1`).

6. **Decouple per-PR global singletons for 2–4 engineer "small teams" (`PF-2`, `PF-4`)**
   - **What to change:** Either (a) state explicitly in [README.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/README.md#L9) that the default template set assumes **single-stream serialized execution (`concurrency = 1`)**, or (b) stop mutating `VERSION`, `CHANGELOG`, and `CURRENT-STATE.md`'s top lines inside every feature PR—bump versions/changelogs at release/tag time (or via per-PR changelog fragments) and update `CURRENT-STATE.md` only when architectural/deployment state changes or at phase milestones, while gating pre-merge target deploys behind an explicit target lock or ephemeral environment.
   - **Why:** Eliminates 100% merge-conflict hotspots, `cat VERSION` `§2` gate breakage after peer merges, and shared-target clobbering.

---

## Wave 3 — Remove Reasoning Shackles & Cut Per-Step Ceremony
*Why third: These changes directly reduce operator hours and verification overhead (`≤2:1` target) while improving code quality on tool-using agents.*

7. **Retire "code-in-Markdown" in favor of Intent + Compiler/Branch Verification (`RS-1`)**
   - **What to change:** In [04-writing-prompts.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/04-writing-prompts.md#L90-L96) and [05-keeping-the-producer-honest.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/05-keeping-the-producer-honest.md#L46): stop having a "non-coding" Producer write finished code on a scratch branch, paste it into Markdown for two prose audits, and pay a Coding Agent to paste it back. For High-risk steps, specify **strict invariants, interface signatures, rollback proofs, and negative tests** in a short prompt, let the Coding Agent produce a real git diff compiled by CI, and focus extra reviewer scrutiny on the compiled PR diff. Also reconcile [01-before-you-start.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/01-before-you-start.md#L48) with [02-operating-model.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/02-operating-model.md#L25) on planning vs. prompt-writing sessions.
   - **Why:** Cuts 200–300 KB prompts at the root, removes the Producer role contradiction, and keeps code verification in the compiler and diff tools where it belongs.

8. **Replace pre-discovery exact-file allowlists on Intent-tier steps with protected-path boundaries (`RS-2`, `RS-4`)**
   - **What to change:**
     - In [04-writing-prompts.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/04-writing-prompts.md#L72-L77) and [agent-prompt.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md#L56-L68), reserve strict closed file allowlists for narrow/surgical High-risk patches. On Low/Medium Intent-tier steps, enforce a **MUST-NOT-touch protected list** (e.g., auth, migrations, build config, unrelated subsystems) plus a diff-size/directory budget, allowing the agent to update discovered callers and tests cleanly and justify any extra touched file in the PR body.
     - In [00-minimum-workflow.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/00-minimum-workflow.md#L8), clarify *"give `CURRENT-STATE.md` and target files as starting pointers; let the agent read callers, types, and tests freely."*
     - In [01-before-you-start.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/01-before-you-start.md#L35), recommend **standard language modules/imports with `.gitignore`d build outputs** first, presenting script-concatenated fragments + committed generated files strictly as a fallback when a framework requires single-file headers/bundles.
   - **Why:** Stops forcing agents into single-file hacks or unnecessary `STOP` cycles, and avoids self-inflicted `F-6` declaration-order bugs on normal projects.

9. **Fold session logs and review dispositions into the PR body; stop agent self-grading (`RS-3`)**
   - **What to change:** Instead of requiring separate `<session log>` and `<consolidated audit>` files committed inside every PR ([02-operating-model.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/02-operating-model.md#L11), [agent-prompt.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md#L96-L97)):
     - Keep the coding agent's factual **checkpoint outputs and reviewer-disposition table** inside the PR body (`§8`).
     - Remove `Verdict: PASS`, self-graded `Helpful / harmful` autonomous-decision scores, and unobservable batch/escape counters (`Producer sessions`, `Audit sessions`, `Defects escaped to the running system`) from the coding agent's duties ([consolidated-audit.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/consolidated-audit.template.md#L5-L42)); record batch/escape metrics once per phase at closure.
   - **Why:** Eliminates the `F-8` self-audit conflict of interest, fixes the missing session-log template gap by removing file sprawl rather than adding another template, and cuts two meta-files from every PR.

---

## Wave 4 — Close Operational Loops & Align KPIs
*Why fourth: Straightens out remaining workflow deadlocks and prose inconsistencies once the core templates and state model are lean.*

10. **Add a mid-step resume path and fix `Review -> Fix -> Re-Verify` ordering (`PF-4`)**
    - **What to change:**
      - Make `Block A` ([setup-and-review.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/setup-and-review.template.md#L9-L17)) idempotent for resuming an interrupted branch/Draft PR, and note that on resume after Task Group `K`, the new session verifies Checkpoint `K` rather than pre-edit `§2` symbol counts.
      - Align [02-operating-model.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/02-operating-model.md#L38-L40), [06-review-verify-close.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/06-review-verify-close.md#L25-L33), and [setup-and-review.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/setup-and-review.template.md#L24-L45): run `PRE-PR` + target verification **before** external reviews *and* update the verbatim post-review fix instruction ([L26](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/setup-and-review.template.md#L26)) to **re-run `PRE-PR`, checkpoints, and target verification after any review-fix commit**; remove post-review Check #8 (`consolidated audit`) from the mid-review checklist.
      - Recommend producing prompts **just-in-time (1 step ahead)** rather than large pre-extracted batches, and add a 5-line **Hotfix / Revert** note (hotfix merges directly via minimum workflow; next step refreshes `§2` baseline before dispatch).
    - **Why:** Prevents unverified review-fix commits, unrecoverable mid-step `STOP`s, and full-batch re-audits after minor drift.

11. **Scale code-review count by risk tier and unify KPI & template definitions (`GT-4`)**
    - **What to change:**
      - Allow code-review count to scale by risk tier in [02-operating-model.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/02-operating-model.md#L56-L63) (e.g., `1` independent reviewer on Low, `2–3` on Medium, `3–5` on High) instead of locking a fixed 5-reviewer floor on trivial code edits.
      - Write one explicit formula for `Verification-to-production ratio` across [05-keeping-the-producer-honest.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/05-keeping-the-producer-honest.md#L68-L74), [06-review-verify-close.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/06-review-verify-close.md#L75), and [07-pitfalls.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/07-pitfalls.md#L36).
      - Track `Last verified` in [CURRENT-STATE.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/CURRENT-STATE.template.md#L3) by `YYYY-MM-DD at <step/tag>` and bump it **only** when target measurements/checks are actually run (not automatically in every PR).
      - Sync the 7-line `STOP` block in [04-writing-prompts.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/04-writing-prompts.md#L53-L60) with [agent-prompt.template.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/templates/agent-prompt.template.md#L143-L151), and add `scope-gate.py` + `planning-assumption-audit.md` to [README.md](file:///home/antigravity/GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2/README.md#L43).
    - **Why:** Removes internal arithmetic contradictions, rubber-stamped freshness dates, and minor doc/template drift.
