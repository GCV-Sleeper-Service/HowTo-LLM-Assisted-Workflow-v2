# Reconciled recommendations for the guide (v2.3.1)

Date: 2026-12-23. Author: Claude (Anthropic), in a Claude Code session, at the request of the guide's author. Companion to `2026-12-23_reconciliation-report.md`: each change names the clusters (K01–K60) it rests on, all confirmed there. Line numbers are at `450c446`. `template` is `templates/agent-prompt.template.md`; `setup` is `templates/setup-and-review.template.md`.

## Rules for applying the changes

1. Replace or delete text; add no section. Where a check can do the job, change the template or the tool, not the prose.
2. Measure `wc -c README.md 0*.md` before and after. At `450c446` it is 76,118 bytes. All the edits below except the platform count (change 11, the author's call), applied to a scratch copy, give 74,709 bytes (−1,409). The target is a net decrease; if you rewrite a change, keep the total below 76,118.
3. Change a template, the chapter text that describes it and its test in the same commit. v2.2 lost announced template fixes and v2.3 shipped a template that called the gate wrongly (CHANGELOG.md:25, :5-8; K59).
4. For each gate or test change, write the new test case first, show that it fails on `450c446`, then make it pass, as v2.3 and v2.3.1 did (CHANGELOG.md:9, :17). On the scratch copy the guide's 31 tests pass, each mutant of K11 fails one case, and the new L1 and L3 cases fail against the unedited linter. The three new cases of change 1 and the `--sizes` mode of change 10 were checked separately, not added to that copy.
5. Act only on confirmed clusters. Nothing here rests on the refuted (K12, K20, K60) or unverifiable (K43) ones.
6. One pass. The changes get the guide's normal review, not a new audit round (pitfall 6).

## Changes, in order

Order: dependencies first (tests before the gates they cover, the gate's head line before the evidence that cites it, the corrected evidence before the reviewer-count change that rests on it), then impact on the stated goal. Size is the change in chapter and README bytes; template and test changes are noted separately.

### 1. Tests that fail when a check breaks (K11). Chapters ±0; tests +3 cases.
- `tests/run-tests.sh:64`: baseline fixture `This is an example: ## Device testing (for Human)` → `## Device testing (for Human) - old`. Neon's other example, `# ## …`, does not kill the `-Fq` mutant.
- `tests/run-tests.sh:57`: assert that the warning is printed, not only the exit code: `check "lint: WARN only, printed" "0 1" "$(o=$(bash "$LINT" w.md 2>&1); echo "$? $(grep -c '^WARN' <<< "$o")")"`.
- Add three cases with changes 2, 3 and 10: §2 filled with a wrong VERSION exits 1; a pattern set to `[unclosed` (one ERROR rule, one WARN rule) exits 2; a 9 KB `CURRENT-STATE.md` fails `--sizes`.
- `templates/README.md:15`: `adapt the patterns, keep the regression tests` → `adapt each pattern together with its test case`. Keep the hard-wired paths: `:3` already says to adapt paths, and in another layout the suite fails loudly.

### 2. §2 and the PRE-PR block stop on a mismatch (K01). Chapters −108 B.
- `template:45-54`: replace the three display lines and their `# Expected:` comments with
  ```bash
  chk() { echo "$1: expected $2, actual $3"; [ "$2" = "$3" ] || { echo "⛔ CHECKPOINT FAILED - §2 $1"; exit 1; }; }
  chk VERSION '<value from the live-extract table>' "$(cat VERSION)"
  chk '<symbol> count' '<n>' "$(grep -c '<symbol>' <file>)"
  <build/test gate that proves main is green> || { echo "⛔ CHECKPOINT FAILED - §2 build"; exit 1; }
  ```
  It prints expected and actual into the PR body, stops on a mismatch, a read error or a failed build, and passes a correct zero count (all tested). Do not add `set -e` or `set -euo pipefail` to §2 alone: a correct zero-count check then aborts and a wrong VERSION still passes (reproduced). With Neon's `test` assertions it does stop on a mismatch, but prints nothing into the PR body.
- `template:102`: make `set -e` the first line of the PRE-PR block.
- `04:43-46`: the example becomes `test "$(grep -c 'authFetch' dashboard/core/history.js)" -eq 3 || exit 1`. `04:66`: replace "Prefer the executable form … can fail." with "Write the expected value into the command, as above: a `# Expected: 3` comment cannot fail."

### 3. The starter linter fails closed and catches the guide's own phrases (K09, K08, K10). Chapters ±0.
- `templates/lint-prompts-starter.sh`, before `baseline=""` (`:24`): check every pattern once: `for r in "${ERROR_RULES[@]}" "${WARN_RULES[@]}"; do IFS=$'\t' read -r id re _ <<< "$r"; grep -qE -- "$re" </dev/null || [[ $? -eq 1 ]] || { echo "invalid pattern in rule $id" >&2; exit 2; }; done`. A fix inside `scan()` alone (Neon) still passes a broken WARN pattern, because `:62` reads it through a process substitution (reproduced).
- `:34`: `grep -nE` → `grep -niE` (L1 then catches 04:33's lowercase title), and `while IFS=: read -r ln content; do … "$ln" "$content"` → `while IFS= read -r l; do … "${l%%:*}" "${l#*:}"` (a trailing colon is kept).
- `:16`, L3: `[Ss]ee (v[0-9]+(\.[0-9]+)+ )?(prompt|step) ` → `see (the previous |v[0-9]+(\.[0-9]+)+ )?(prompt|step)([^[:alnum:]_]|$)`. It catches 03:68's phrase and line-final or punctuated forms, and not "prompting", "steps" or "prompts" (tested). The portable boundary avoids GNU-only `\b`.
- `tests/run-tests.sh:52` and `:54`: fixtures `## §9 - post-merge deliverables` and `Scope: see the previous prompt` / `(See v7.7.1.2 prompt.)`.
- Leave L1 unanchored (its false positive fails closed, as the source's did), L6 on one line (advisory), and baseline multiplicity (the documented "same rule, exact same line" key).

### 4. The scope list comes verbatim from §3, and the gate line names the head (K02). Chapters ±0.
- `template:58-61`: replace the instruction to write the list and its bullets with a block the agent runs as given, before any edit. It writes the list in one place, with no transcription, and overwrites a stale file:
  ```bash
  cat > "$(git rev-parse --git-path scope-allowed.txt)" <<'EOF'
  <path>
  <every file your version-bump / generator tooling touches>
  # generated outputs: change only by running <generator command>, never by hand
  <generated output>
  EOF
  ```
- `templates/scope-gate.py:68`: print the head: add `head = git("rev-parse", "HEAD").decode().strip()` and start the line with `scope-gate: head {head[:12]}, base …`.
- `setup:37`, Block B #2 → "The scope-gate output in the PR body names the PR head and says PASS, and every path in the diff is in §3; generated files were regenerated, not hand-edited".
- Why not Claude's CI variant: it needs every bundle on `main` before dispatch, a required status and full-history checkouts. In a depth-1 checkout the gate exits 2 (reproduced). A project with CI can still run the same gate there.

### 5. Evidence names the merged head; the rollback rule gets a carrier (K05, K39, K14). Chapters +34 B.
- `template:113` → "Every checkpoint passes; the PRE-PR gate passes on the PR head (its output names it), run again after any later commit".
- `template:115` → "Deployment evidence posted verbatim, naming the commit deployed, and repeated after any later commit that changes runtime code (if the step changes runtime behavior)". After it, add "Risky step (data migration, boot path, anything irreversible): its rollback was run once before any production target changed; output in the PR body". §6 has no rollback slot, so the line names the rollback itself. Block B #1 already checks every §7 line, so Block B needs no extra row.
- `02:38-41`, flowchart: `C -->|pass| T[Deploy + evidence in PR]`, `T --> R[Reviews by tier]`, `R --> F[Agent assesses findings, fixes warranted ones,<br/>re-runs the gate, redeploys after runtime fixes]`, `F --> M[…]`.

### 6. The audit's completion leaves the reviewers' checklist; reviewers read the prompt (K04, K06). Chapters +25 B.
- `setup:43`, Block B #8 → "Session log, state file and changelog are in the branch".
- `template:116` → "All §6 deliverables committed before merge". The audit's timing stays where it is stated (06:33; `consolidated-audit.template.md:3`), and the operator checks it at merge.
- `setup:32`: "Read the diff and the PR body." → "Read §3 and §7 of the agent prompt (<path> at <commit>), the diff and the PR body."
- `03:25` → "review ≈ layer 1 plus the prompt's §3 and §7, the diff and the checklist (5–10 K)".

### 7. PR skeleton: the gate output and the closing line in, the round summary out (K03, K18). Chapters +30 B.
- `template:128-131` (§8): under `## Files modified` put `<scope-gate output>`; delete `## Round summary` and its table row; end the skeleton with `Fixes #<issue>`. Dispositions stay in the assessment comments and the audit.
- `setup:19-21`: item 6 → "When done: mark the PR ready for review; the description follows §8 of the prompt"; delete item 7.
- `04:32`: "…, files modified, round summary" → "…, files modified with the scope-gate output, `Fixes #<issue>`".

### 8. A high finding not fixed fails the audit, and bundle audits end (K13, K24). Chapters ±0.
- `templates/consolidated-audit.template.md:7`: `FAIL (≥1 high finding; do not merge/dispatch)` → `FAIL (≥1 high finding not fixed here; do not merge/dispatch). In a bundle, a high finding cut from scope or turned into a stop-checkpoint counts as fixed; re-audit only the changed parts, at most once.` A HIGH finding the agent marks "not warranted" then fails the verdict, and only the operator, who alone merges, can go ahead. This gives Neon's sign-off effect without a new rule or step.

### 9. The producer contract is defined from what exists; the precedence line moves into it (K23, K07, K52). Chapters +87 B.
- `05:58`: "Keep one producer-facing contract of about 150 lines, with only the binding MUSTs, most of them machine-checkable." → "Keep one producer-facing contract of at most 6 KB (checked), with only the binding MUSTs of the prompt skeleton (4.2), the gates (5.3) and your `AGENTS.md`, most of them machine-checkable." `07:15`: "producer contract ≤150 lines" → "producer contract ≤ 6 KB".
- `03:23` → "prompt production ≈ layers 1–2, the producer contract (Section 5.4) and the current phase plan; other layer-3 material only when needed (measure your own)".
- Delete `template:7`, the precedence line, which binds the agent to a document it does not read; preamble rule 4 covers a conflict. `05:48`: "Every prompt bundle says which document wins" → "The producer contract says which document wins".
- Shipping contract and AGENTS.md templates (Neon) would add about 200 lines of placeholders.

### 10. Keep the always-read files small (K52, K53, K33). Chapters −138 B; templates −247 B and a short size check.
- Add a `--sizes` mode to `templates/lint-prompts-starter.sh`, before `baseline=""`, that CI runs on every PR, not path-filtered (lint-rules-starter.md:33), and add its row to `lint-rules-starter.md`:
  ```bash
  # Size budgets (chapters 3 and 5). Run on every PR, not path-filtered: lint-prompts.sh --sizes. Adapt paths.
  SIZE_RULES=( $'S1\tCURRENT-STATE.md\tfile\t8192' $'S2\tDocs/decisions/decision-log.md\trow\t300' $'S3\tprompts/producer-contract.md\tfile\t6144' )
  if [[ "${1:-}" == "--sizes" ]]; then rc=0
    for r in "${SIZE_RULES[@]}"; do IFS=$'\t' read -r id f kind max <<< "$r"; [[ -f "$f" ]] || continue
      if [[ $kind == file ]]; then n=$(wc -c < "$f"); (( n <= max )) || { echo "ERROR    $id $f: $n bytes > $max"; rc=1; }
      else while IFS= read -r l; do n=$(printf '%s' "$l" | wc -c); (( n <= max )) || { echo "ERROR    $id $f: row of $n bytes > $max"; rc=1; }; done < <(grep -E '^\| [0-9]{4}-' "$f" || true); fi
    done; exit $rc; fi
  ```
  On the source project it flags 2 old log rows at adoption (`8062726`); on 2026-11-15 the state file (15,293 B) and 20 of 53 log rows; the contract at its first commit (18,497 B, 2026-11-21); and at `4f7384f` the state file (69,750 B), the contract (28,970 B) and 99 of 147 log rows. Shorten the old rows, or baseline them, when the check is adopted. The log keeps Claude's per-row limit and loses its total: a log that only appends outgrows any total (one-sentence rows of about 193 B fill ~3 K tokens after about 62 rows; the adopter passed that on 2026-11-21).
- `03:15-16`, size column: `~2 K tokens` → `≤ 8 KB, checked`; `~3 K tokens` → `rows ≤ 300 B, checked`; content of layer 2: "one line per architecture or plan decision".
- Recommendations go to the tracker, and the state file stops keeping a ledger: `03:49`: "lands either as a tracked issue or as a line in the "unimplemented recommendations" table. There is no third option." → "becomes a tracked issue or is declined with a one-line reason in the PR."; `06:62` → "Every recommendation routed: a tracked issue, or declined with a reason"; `07:10` → "Route every recommendation to a tracked issue, or decline it with a reason". Also remove the table's other mentions: `03:15` and `03:41`, `06:60`, `template:94` ("; unimplemented recommendations"), `consolidated-audit.template.md:45` ("CURRENT-STATE entry /"), and `CURRENT-STATE.template.md:47-53` (the section). Gating issues already sit in "Open issues" with a target step.
- `templates/decision-log.template.md:3` → "One line per architecture or plan decision, in one sentence; process rules are edited where they are stated."; delete the `PROC-001` row (`:9`); `00:14`: "Anything you decided along the way" → "Each architecture or plan decision".

### 11. Correct the evidence (K46, K47, K48, K49, K50, K51, K57). Chapters −845 B.
- `README:59-66`: replace the note and the table with: "Observed on one project, before most of v2 existed. Under the April–May 2026 process (a writing guide, checkpoints and a simple PRE-PR scope check), Phases Y, V and VX averaged 0.3, 0.5 and 1.0 review rounds per step after the first PR, against 2–6 reported before, and runtime-firmware steps merged about every 1.4 days (2026-04-13 to 05-08) at an estimated 2.5–3 h of operator time each. v2's additions - tiered producer audits, compile-before-dispatch, intent-and-acceptance prompts, the producer contract, the freeze rule and `scope-gate.py` - had not run on a code step when this guide was written." `README:7` and `CHANGELOG.md:45` stay: they are true as statements of origin.
- `README:50`: delete the second sentence ("In the batches after the linter went in, …"). `05:36` → "The source project's record is too thin to show what its linter added: batch 1's defect classes were already gone from batch 2 before the linter merged, and no batch was produced after it before the project paused in May 2026." `examples/esp32-gateway/README.md:50`: "after the second batch of prompts repeated defect classes the first batch had already documented in prose" → "after the first batch of prompts broke rules already written in prose".
- `04:39` → "Checkpoints are your friend, but they need to be written properly: as queries with expected outputs, with stop-don't-fix semantics."
- `01:29`: "…agents began making partial edits and started missing cross-references once files passed roughly 800 lines. In the project there were two monoliths (…). As a result, each needed a dedicated refactoring phase to split into 8–12 fragments…" → "…agents began making partial edits and missing cross-references in the project's two monoliths (…). Each needed a dedicated refactoring phase to split into fragments (8 C++, 21 JavaScript)…". `01:31`: delete "translated into a month time spent into refactor and"; "800 and 2,000 lines are what the source project observed, not laws of nature" → "2,000 lines is what the source project used, not a law of nature". `01:52`: delete from "the operator's estimate from the review records is that" through "(an estimate, not a measured detection rate), and", so that the sentence starts "On the source project the incremental catches from reviewers four and five…". Leave "roughly ten times" (02:64, 05:17): it is hedged and of the order of the record.
- `examples/esp32-gateway/README.md:38`: "The fix (…) was written on 2026-09-01 and is the first item of the restart housekeeping PR." → "The fix: move the insertion point and add a `grep -n` ordering check."
- `04:15`: "a precise bundle merges on the first attempt; a vague one costs three to six review rounds and wasted time." → "on the source project, vague bundles cost two to six review rounds." `05:56`: "The evidence that the method works:" → "A sign that the rule budget holds:". `05:34`: "and a producer session's compliance" → "and, in the author's reading, a producer session's compliance".
- `README:70` or `README:7`: name the sixth platform or change the count. The guide names five; the source records also show ChatGPT audits. This is the author's fact to settle.

### 12. Reviewer count set per tier, and escalation by the missing check (K14, K15). Chapters −410 B.
- `02:62` → "Decide each tier's reviewer count in advance. The source project runs five reviewers (three inline, two external) on every code step, because on several occasions exactly one of the five found a defect the others missed (see the previous chapter), and the three inline reviewers on documentation-only steps."
- `06:13`: "The working order of code reviews is five reviews per step, in the following sequence:" → "The source project's working order of code reviews is five reviews per step:". `06:19` → "Above was the source project's default; a project sets its own for each tier, in advance (see Section 2.4 in Chapter 2)."
- `00:23` → "| More reviewers and the consolidated audit (…) | A defect reaches a running system that no test or check you could add would catch |".
- No per-tier numbers: Claude's Low = 1 and Neon's Low = 1–2 were not observed, and the adopter kept five on LOW (PLAN-023).

### 13. Checks that correct code passes; tests are not weakened (K19, K17). Chapters +70 B.
- `04:70` → "count *definitions*, not usages, or check that an old pattern is gone (expected 0): a usage count of code the agent writes cannot be predicted." The stop on a failed checkpoint stays as the mandatory rule (README:14). Claude's one-repair exception does not cure brittle counts (a repair may not change the expected value; reproduced); it stays an option if stops on the agent's own slips recur.
- `04:64` and `template:90`: "fix(es) it within the … scope" → add ", never by weakening a supplied or existing test,".

### 14. One step at a time; each bundle produced after the previous step merges (K21, K22, K25, K30, K34, K35). Chapters −327 B.
- `01:48` → "**Size a phase so its plan fits one planning session, and produce each step's bundle from `main` after the steps it depends on have merged.**" Neon's "1–2 steps ahead" still stops at §2 on the version (reproduced). `02:105`: "phase plan, calendar or batch of prompts" → "phase plan or calendar". `05:42`: "the batch's assumption audit" → "its assumption audit".
- `02:11`: drop "and any edits the next step's prompt needs". `03:64` → "The producer writes step N+1's handoff after step N merges, from `main`, the state file and step N's session log, where step N's coding agent recorded what the next step must know." `template:96`: add "what the next step must know" to the session log; delete `template:98`. `04:30`: "(state file, changelog, session log, handoff, audit)" → "(state file, changelog, session log, audit)". `templates/session-handoff.template.md:3` → "Written by the producer from `main` after the previous step has merged."
- `templates/lint-rules-starter.md:3`: "that runs in CI on every PR touching them" → "that the producer runs on each new bundle before dispatch, and CI runs on every PR touching them".
- `templates/planning-assumption-audit.md`: `:1` → "# Assumption audit"; `:3` → "The planning session answers §§2-5 and 7 with the plan (Section 2.7); the prompt producer fills §§1 and 6 with each bundle, before dispatch."; `:21` column "Why it could not be verified this session" → "Command that checks it, or why it could not run"; drop "batch" at `:25` and `:36`.
- `README:9`: "or a small team, who wants" → "or a small team working one step at a time, who wants". No rebase rule: Neon's "re-run §2 after a rebase" stops every time, because the other step's merge changes VERSION (reproduced).
- `setup:13`: "Stop on any failure." → "Stop on any failure. Resuming after a STOP: skip 1)-2) and the §2 gate in 4), check out the existing branch and follow the operator's reply."

### 15. Trust rules where the agent reads them (K40, K41, K42, K44). Chapters +137 B.
- `templates/README.md:19`: AGENTS.md contents "…, severity classes)" → "…, severity classes, the rules of Section 4.9)". That is where 04:111 says the checklist is set. No allowlist and no copy into two templates (Neon).
- `04:114` → "`main` is protected: the agent pushes to its branch and opens a PR, and no reviewer, bot or other integration can push to that branch; only the operator merges." This is broader than Claude's "review integrations": the push to PR #247 came from a coding-agent integration.
- `00:12` → "The acceptance-criteria outputs go into the PR body verbatim, after a check for credentials and private data." Not Neon's PRE-PR scanner: it scans the diff, not the PR-body text it targets (reproduced).
- `04:116`: "two places only: the task prompt and the project instruction files the prompt names" → "two places only: the operator, in the agent's session, and the project instruction files the prompt names".

### 16. Process numbers per step, at phase closure (K55, K56, K26). Chapters +147 B.
- `05:68`: "For every batch, record five numbers in the consolidated audit:" → "For every phase, the operator records five numbers in the closure PR (6.4):". `07:14`: "per-batch metrics" → "per-phase metrics". `05:75`: "the same or fewer escapes at a lower cost" → "the same or fewer escapes per step, over the same observation period, at a lower cost per step".
- `consolidated-audit.template.md`: delete §6 (`:35-41`) and the last sentence of `:27`; renumber §§7-8. `CURRENT-STATE.template.md`, KPI table: add rows "Checkpoint saves", "Preventable review findings", "Escaped defects (by severity)".
- `06:70`: "Fix cycles per step" → "Fix cycles per step (review rounds after the first PR)"; `06:72`: "Wall-clock per step" → "Operator time per step"; `07:36`: add "(a step's own reviews count in the divisor)".

### 17. Small alignments (K27, K26, K32, K31, K29, K58). Chapters −111 B.
- `03:85`: delete "Whatever was never applied becomes the first PR." `03:86` → "**One housekeeping PR, documentation only.** It corrects the stale documents and updates `Last verified` with the results of step 1; re-check each unapplied fix against the current tree, give code fixes their own PR, and close shipped issues after the merge. Only after it merges does the next code step go out." `templates/restart-checklist.md:3`: "one housekeeping PR" → "one documentation-only housekeeping PR".
- `CURRENT-STATE.template.md`: `:39` → "## Deployment targets and measurements"; `:43` "Target" → "Target (name, address)"; `:45` → "| <every deployment target, even one without a metric> | | | | |" (five cells); `:10` → "- **Current version:** X.Y.Z" (the tag binds the commit after merge).
- `README:11`: "go to chapters 4–5 when you write your first prompts, finally - to chapters 6–7 when your first phase closes" → "go to chapters 4–6 when you write your first prompts, and to chapter 7 when your first phase closes".
- `04:25`: "Clone command (if needed);" → "Branch check (the setup block clones and branches);". `04:50-60`: replace "posts this and does nothing else:" and the nine-line block with "posts the checkpoint-failure comment of the [agent template](templates/agent-prompt.template.md) verbatim and does nothing else." The copy had drifted from the template.
- `README:14`, last sentence → "Counts, sizes and orders from the source project are defaults even where a sentence states them flatly; the author's opinions are marked."

## Confirmed, but no edit

For these, the least text that meets the goal is none:
- K10 (a): copies of an accepted baseline line pass by the documented key and are still printed. Part (b) is in change 3.
- K16: external reviewers read the PR body by design. Change 7 removes the agent's round summary from it. The PDF's correlation values are assumed.
- K28: 02:70 already scopes the list to the state of the project. Neon's fix would drop the plan's rank, which 03:74, 02:113 and pitfall 11 rely on.
- K36: the revert half exists (04:117; 03:40) and change 5 gives it a carrier. A lighter path for AI-written fixes would contradict 00:26 and README:14.
- K37: 02:70 names the plan or requirement as the authority for intent, and README:83 scopes formal requirements. A standing spec and test matrix would add artifacts (pitfalls 5–6).
- K38: README:80 covers migrations, and the page README:82 points to opens with the escalation (00:3).
- K45: vendors' data terms fall outside the three controls the goal names. README:83 sends regulated work to its own controls, and the clause would add a rule with nothing removed.
- K54: 05:62 names a trigger and an end, and 07:14 and 07:36 give the number. A mechanical freeze would add a process step.
- K59: the release failures are disclosed, fixed and tested; rule 3 above carries the lesson. If CHANGELOG.md:25 is touched, it lists five lost fixes where v2.2 announced four (no commit-SHA item).
- Neon's parity check (rec 13) is not taken up. The drift that recurred (a lost patch, a template calling the gate wrongly) is not what link or table checks catch, and the template integration tests already cover the second. The guide adds a rule only after its class recurs (lint-rules-starter.md:34).
