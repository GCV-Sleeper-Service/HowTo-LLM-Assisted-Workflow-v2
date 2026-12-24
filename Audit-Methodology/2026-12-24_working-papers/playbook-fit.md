# Playbook fit: which parts of "Software_Agent_Boot_Playbook.md" a leaner guide should take

Date: 2026-12-24. Task label: playbook:fit. Author: Claude (one specialist in a multi-agent review).

Sources read in full: the playbook (`/home/user/audit-work/inputs/Software_Agent_Boot_Playbook.md`, 109 lines, 2,244 words, 16,805 bytes), the guide at `450c446` (README, chapters 00-07, all templates, tests, CHANGELOG, examples), and `2026-12-23_reconciliation-report.md` with its companion recommendations. Carbon's two files were read only where they touch the same points (RS-2, RS-3, PF-2, recommendations 7-9).

References: `05:34` is chapter file `05-...md` line 34; `template:58` is `templates/agent-prompt.template.md` line 58; `setup:32` is `templates/setup-and-review.template.md` line 32; `audit:7` is `templates/consolidated-audit.template.md` line 7; `PB:76` is the playbook line 76. K ids are the clusters of the reconciliation report.

## 1. Short answer

1. The playbook should not be adopted as a document. It is a second rulebook of 2,244 words with no evidence behind it, and it breaks several of its own rules (section 5). Pasted at session start, as its line 6 proposes, it works against the guide's own lesson at 05:34 and 05:54-58.
2. Six of its ideas are worth taking, because each one replaces text or artifacts the guide already has and each maps to a problem the reconciliation confirmed (section 4).
3. Most other elements are either already in the guide (often in a safer form), or are product-design advice for backend systems, or add review sessions.
4. The playbook does not address several confirmed problems at all: one step at a time for a "small team" (K34), batch staleness (K21), no resume path after a stop (K35), no hotfix path (K36), the evidence claims (K46-K49) and the tooling defects (K08-K11).

## 2. How each element was judged

The test is the guide's own: prose rules lose force as they multiply (05:34), and a rule that gains a check loses its explanation (05:54-58). So an element was accepted only in one of three uses:

- Mechanism: it becomes a check, a path protection or a template slot.
- Replacement: it is one sentence that replaces existing guide sentences or artifacts, with a net decrease.
- Editing test: it is used while writing the next version and leaves no text in the guide.

Anything that could only be added prose was marked skip.

Verdicts: adopt (as is), adapt (the reason says how), skip. "Addresses" names a confirmed cluster or a guide line. Where I found no verified problem, it says "none found".

## 3. What I checked myself

| Check | Result |
| --- | --- |
| `cat README.md 0*.md \| wc -c` in the guide | 76,118 bytes (matches the reconciliation's figure) |
| Playbook size | 2,244 words, 16,805 bytes; "never" 17 times, "every" 17 times, "zero" 12 times; 0 links or citations |
| Playbook numbers without a source | "30%-40%" (PB:93), "~30-40%" (PB:105), "2-3" (PB:82), "55/45" (PB:56) |
| Chapter text that restates a template (bytes by line range) | 03:33-44 state-file sections 586; 03:55-62 handoff sections 295; 03:80-86 restart protocol 1,483; 04:21-33 skeleton table 1,761; 04:50-60 failure comment 327; 02:107-111 five questions 702; 06:35-38 audit contents 419; 06:23-25 the one-line instruction 308. Sum 5,881 bytes |
| Drift between such copies | 04:52-60 against template:142-152 (K29, confirmed by reading: different Action line, two lines missing). 06:25 against setup:26: "Post a comment in PR summarizing your assessment and work performed" against "Post a comment summarizing your assessment and the work performed", although both say the line is the same every time. 06:33 "dashboard" against audit:3 "UI". 03:85-86 against restart-checklist:32-33 (K27). 02:105 against planning-assumption-audit.md:3 (K30) |
| Lines in README and chapters that name the source project, ESP32 or "the project" | 52 lines, 15,986 bytes including the rule text on those lines; six "From the source project" callouts |
| Scope gate and a weakened test (scratch repo, copy of `templates/scope-gate.py`) | Test file in the allowed list and its assertion weakened: PASS, exit 0 (K17 reproduced). Test file left out of the allowed list: FAIL, exit 1. New test file added and listed, existing test untouched: PASS |
| Adopter `Docs/operator/R8r-method-return.md:7` | "R8 took six producer sessions, and its audit loop had no exit." |
| Adopter step prompts `prompts/phase7/v7.7*agent-prompt*` | 11 files; nine are between 46,260 and 306,737 bytes |
| Adopter `Docs/development-process-guide.md:85` | The stop rule was relaxed after adoption: a known tooling defect "gets that recovery once", and a checkpoint stops when it "fails a second time after the one repair" |
| Adopter `AGENTS.md` | 12,264 bytes; 17 references to incidents or decisions (PLAN-, BUG-, PR #, FINDING-, SEC-) inside the rules |
| Adopter sizes | `CURRENT-STATE.md` 69,750 bytes; decision log 128,003 bytes, 147 dated rows |

Not checked: whether any playbook element works in practice. The playbook gives no data and none of it has been run on the guide or the adopter. Every "addresses" below is a match between an element and a confirmed problem, not a measured effect.

## 4. Top picks

Ranked by confirmed problems solved per word added. Each replaces something.

1. **IV.3 Goodhart on process governance (PB:98).** Use its closing sentence as a deletion test for every per-step text: a required text with no mechanical check and no named reader goes. It replaces the self-certified parts of the step: the agent's PASS verdict (audit:5-7), its grades of its own decisions (audit:20-23), the one-line judgment (audit:33), the batch numbers the agent cannot observe (audit:35-41, K55), the ticked copy of section 7 in the PR body (template:126-127) and the third copy of the dispositions (template:129-130, K18). Section 0 commitment 6 gives the same result from the other side (K13).
2. **III.3 first bullet, isolation of checks from implementation (PB:74), with the "flag, never weaken" clause of I.1 (PB:26).** One line in section 3 of the prompt: prompt-supplied checks and existing tests are not in the MAY list; new tests go in new files. It replaces the prose "does not adjust the check to fit" (00:10) and the proposed prose "never by weakening a test" (reconciled change 13) with the path check the scope gate already performs (probe above). It adds no role and no session.
3. **Section 0 commitment 7, reversibility (PB:18).** Stop when a prompt assumption is false or the next action cannot be undone; otherwise fix inside scope and record it. It replaces "Execute them literally" (template:14), the stop on the agent's own post-edit counts (template:84-88, K19) and part of 04:64. The adopter already moved this way (process guide:85). It needs pick 2 to stay consistent with 00:26.
4. **IV.2 stopping rule (PB:95), without its percentages.** At most two audit rounds on a bundle or document; stop when no high finding is open; then run it. It replaces the open-ended FAIL line (audit:7), supplies the cap that 05:9 promises and does not give (K24), and, in my opinion, lets the freeze rule (05:60-64) shrink to one sentence. The reconciliation reached the same limit independently (change 8: "at most once").
5. **III.2 fourth source, one home for each number, and IV.2 ownership boundary (PB:71, PB:91).** Each number, list and template text lives in one file; chapters say why and link. It replaces up to 5,881 bytes of chapter text that restates templates and has already drifted in five places (K27, K29, K30 and two more found here). Applied to prompts, it is the guide's own 04:93 and 05:79: the prompt owns intent, scope and checks, the code owns code.
6. **II.1 litmus tests 1 and 2 (PB:49-50), as editing tests only.** Each normative list in the guide gets one criterion instead of project examples: the tier table (02:56-60), the "non-trivial step" list (06:33), the decision-log scope (K33). Incidents move to `examples/`. It replaces project-specific text, which is the main obstacle to the README:5 claim of a project-agnostic guide, and adds no rule.

Opinion: picks 2 and 3 together are the justified form of "more freedom for the coding agent". The agent is free in how it implements because the checks are out of its reach and the irreversible actions still wait for the operator. Without pick 2, pick 3 weakens the one non-negotiable rule.

## 5. Main risks of adopting the playbook wholesale

1. **A second rulebook.** 2,244 words of absolute rules, loaded at session start (PB:6), next to `AGENTS.md` and the prompt, with no precedence line (05:48). The guide's own record says compliance with any one rule falls as the total rises (05:34).
2. **No evidence.** The playbook cites nothing and names no project. Its numbers (30-40 %, 2-3, 55/45) have no source, which breaks its own commitment 2 (PB:13). The guide's README:14 separates observed, default and mandatory statements; the playbook states everything as law.
3. **It does not follow itself.** It bans "such as" lists in normative rules (PB:50) and uses one at PB:98, and sub-case lists at PB:15, PB:41, PB:84. It bans counts in names (PB:57) and names its parts "Three", "Four-Source", "Five-Gate", "Two-Wave", "Two-Round", "seven". It bans blanket assurances (PB:15) and says "fails reliably" (PB:55), "collapses immediately" (PB:91), "degrades instantly" (PB:98). Rules their author could not keep while writing 109 lines are unlikely to be kept by a session.
4. **More sessions, not fewer.** Fresh-reviewer wave 2 (PB:85), a blind round 2 (PB:94), a fixed-point re-run (PB:56), a five-gate check with a holdout set for every rule change (PB:76), and three locked stages in sequence (PB:74). Taken literally these raise the verification-to-production ratio the guide tries to keep at 2:1 (06:75) and lengthen the sequential chain Carbon criticised.
5. **Conflicts and off-topic content.** Incident amnesia (PB:51) removes the provenance README:14 depends on. Hint-free review (PB:82) conflicts with 01:18 and Block B. "Verify every symbol ... in the current turn" (PB:12) conflicts with 04:87. Part I.2, I.3 and III.2 are design advice for stateful backend systems (sharding, multi-region, snapshots, quotas): a different project type from the ESP32 examples, and equally out of place in a project-agnostic method.

## 6. Every element

Use column: M = mechanism, R = replacement, E = editing test, none = skip.

| # | Element | Verdict | Use | Addresses | Already in guide | Cost and what it lets the guide delete | Reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.1 Primary-source truth only (PB:12) | skip | - | none found: the rule is not missing | 02:72-82, 02:90-95, 03:94-98, 04:84, 05:42, 07:17 | +42 words; deletes nothing | The guide states this in at least six places. A lean version keeps one of its own statements. "Every ... in the current turn" conflicts with 04:87 |
| 2 | 0.2 Explicit counting, derived numbers (PB:13) | adapt | R | K49, K51, K56 | 04:85 and 05:43, for prompt constants only | About 15 words; 04:85 and 05:43 merge into one statement | Extend the existing "pin every number" rule to counts and figures in plans and in the guide itself |
| 3 | 0.3 Preview, mutate, read back, diff (PB:14) | skip | - | K59 only, already fixed | 04:69, template:84-88, template:100-109 | +43 words no check can confirm | A harness habit. Builds, tests and the PR diff already confirm the result |
| 4 | 0.4 Bounded claims (PB:15) | adapt | M | K13, K57 | 02:92, 06:29, 06:40, for planning and reviews | One "Not checked:" line in the PR skeleton; can replace audit:5-7 | A slot, not a rule: the agent lists what was and was not checked instead of a PASS verdict |
| 5 | 0.5 Subtract first (PB:16) | skip | - | none found | 05:79, 05:7, 05:54-56, 04:87, 02:91 | +31 words | Already the closing rule of chapter 5 |
| 6 | 0.6 The author never grades itself (PB:17) | adapt | R | K13, K55, K04 | 02:25, 05:30, 05:47 for the producer; the opposite at 06:33-37 | One role-neutral sentence replaces two; deletes audit:5-7, :20-23, :33, :35-41 | Make F-8 role-neutral. The agent reports facts and dispositions; it does not grade them |
| 7 | 0.7 Reversible: autonomous; irreversible: human (PB:18) | adapt | R | K19, K35, K48; 04:74, 05:13 | 00:13, 04:114-117, 02:60; the opposite default at template:14, 02:21 | Rewrites template:14 and 04:64; deletes template:84-88. Changes a rule README:14 calls mandatory | Stop when an assumption is false or the next action cannot be undone; else fix in scope and record. Needs element 22 |
| 8 | I.1 Evidence, proposals, committed truth (PB:23-26) | adapt | M | K17, K22, K41 | 03:74, 04:116, 02:3 | No own text; folds into element 22 | The three-tier model is system design. Keep only: a lower-trust agent may flag, never edit, checks, prompts, log rows, others' PR text |
| 9 | I.2 One-way doors and trigger-gated complexity (PB:28-35) | adapt | E | 02:54-60, K14, K15 | 00:3, 00:16-24, 02:60, lint-rules-starter.md:34 | Replaces the Examples column at 02:56-60; no net words | "Can it be undone" is a tier test any project can apply. The table rows are distributed-systems items |
| 10 | I.3 Cross-boundary and lifecycle invariants (PB:37-41) | adapt | E | K02, K41; 04:74 | 05:29 (F-7) | One line that replaces F-7's wording | Bullets 1-2 are backend design. Bullet 3 as a test for each gate: does the gated party write the gate's input |
| 11 | II.1 test 1: closed contract or open world (PB:49) | adapt | E | K33; 06:33; 02:56-60 | no (02:54 only warns) | No guide text; removes example lists | Each normative list gets one criterion that classifies cases the author did not foresee |
| 12 | II.1 test 2: uniting mechanism (PB:50) | adapt | E | README:5 against 52 project-naming lines; template:73-75 | 05:54, for linted rules only; `examples/` exists | No added text; incident text moves to `examples/` | Extend 05:54 to every rule: one line of mechanism in the chapter, the story in examples |
| 13 | II.1 test 3: incident amnesia (PB:51) | adapt | E | K52, K33; adopter AGENTS.md has 17 incident references | 05:54 in part; conflicts with README:14 for chapters | None; deletes text in agent-facing files | Apply to templates, AGENTS.md and the contract. Keep provenance in examples and CHANGELOG |
| 14 | II.2 bullet 1: physical input blinding (PB:55) | adapt | R | K16, K06 | 02:25, 05:47; the opposite at setup:32 | Rewords setup:32; no step | Reviewers read the prompt's criteria and the diff first, raw outputs second, no agent narrative. Evidence of anchoring is weak (K16 low) |
| 15 | II.2 bullet 2: hysteresis and fixed point (PB:56) | adapt | R | K24, K54 | 03:74 records a reversal and does not limit it; 05:62 | About 15 words at 03:74 or audit:7; the fixed-point pass would add a session | Reopen a decision or a closed finding only on new primary evidence or a rule breach. Skip the re-run |
| 16 | II.2 bullet 3: budgets and stable naming (PB:57) | adapt | M | K52, K53; K51; CHANGELOG.md:37 | 05:54-58 for linted rules; budgets in prose at 03:15-17 | A size check enforces the budget (reconciled change 10); dropping counts from headings removes words | Add-one, cut-one follows from a checked cap. Remove counts from headings such as "Five roles", "Twelve" |
| 17 | III.1 Exhaustive accounting, neighbor sweep (PB:61-64) | adapt | E | 01:21; K59; K27, K29, K30 | 06:56 for issues only | One kept, moved, retired table for the v2 to v3 rewrite; no standing rule | A lean rewrite deletes rules, and 01:21 warns that shortening drops constraints first. Use once |
| 18 | III.2 source 1: behavioral invariants ledger (PB:68) | adapt | R | K23 | 05:54, 05:58, 04:28 | The producer contract becomes one table, each MUST with its check; no ledger file | Skip the ledger and requirement ids (README:83 scopes them out). Opinion: the contract format is the useful part |
| 19 | III.2 source 2: interface contracts (PB:69) | skip | - | none found | 04:93, 02:59, README:79-81 | Adds a test taxonomy | Product test strategy, depends on project type. 00:9 already asks for executable criteria |
| 20 | III.2 source 3: adversarial and compositional checks (PB:70) | adapt | R | K01, K09, K11, K02 | lint-rules-starter.md:32 for lint rules; 05:29 | One sentence, generalising lint-rules-starter.md:32 to every gate | "A gate without a failing case is untested." Skip the product-security part |
| 21 | III.2 source 4: single-source numbers, executable claims (PB:71) | adapt | E | K29, K27, K30, K56, K49 | 04:85, 05:43; L8 planned | No text; deletes up to 5,881 bytes of chapter restatement | One home per number, list and template text; chapters link |
| 22 | III.3 bullet 1: contracts, checks, implementation isolation (PB:74) | adapt | M | K17, K02; enables K19 | 00:7-10, 02:47, 04:64; the scope gate | One line in template section 3; no role, no session | Keep the two stages the guide has. Add only the path protection of supplied checks and existing tests |
| 23 | III.3 bullet 2: upgrade the method (PB:75) | skip | - | none found | 05:77-79, 06:57-59, lint-rules-starter.md:34 | A process change per escape | The guide's form waits for recurrence. The playbook's fires on every escape, which 05:34 names as the cause of rule growth |
| 24 | III.3 bullet 3: five-gate anti-overfitting firewall (PB:76) | skip | - | K55, weakly | lint-rules-starter.md:32, 04:95, 05:75 | Five prose checks per rule change and a holdout set | A prose ritual by the playbook's own IV.3. One project gives no holdout |
| 25 | IV.1 Blind parallel orchestration, two waves, fenced critics (PB:80-86) | skip | - | K16 | 06:13-27 (review, then assess), 05:47, 02:25 | Wave 2 by fresh reviewers adds sessions per step | Review then assess exists. Hint-free review conflicts with 01:18. No data either way; a trial candidate (04:95). The fence is element 14 |
| 26 | IV.2 ownership boundary (PB:91) | adapt | E | K52 (prompts of 46 to 307 KB), 05:28, 07:16, K29 | 04:93, 05:54, 04:87 | No text; can delete the code-in-prompt branch (04:91, 05:46, planning-assumption-audit.md:38-41) if the author agrees | Prompt owns intent, scope and checks; code owns code; chapters do not restate templates |
| 27 | IV.2 two rounds and the stopping rule (PB:92-95) | adapt | R | K24, K54; 05:9 | 05:62 (reactive); reconciled change 8 | About 25 words at audit:7; 05:60-64 shrinks | At most two rounds; stop when no high finding is open; then run it. Drop the unsourced percentages |
| 28 | IV.3 Goodhart on process governance (PB:98) | adopt | R | K13, K18, K55, K04; 01:43 | 05:7-9, 05:54, for producer rules only | No new artifact; deletes self-certified per-step texts | The same thesis as chapter 5, applied to the agent's deliverables. Its last sentence can stand as written |
| 29 | Six-step execution loop (PB:100-109) | skip | - | none beyond its parts | 02:27-48, 00:5-14 | 177 words; steps 2 and 6 add blind cycles | A second loop beside 02:31-43 gives two procedures and no precedence. Its useful steps are elements 7, 22, 26, 27 |

Counts: 1 adopt, 20 adapt, 8 skip. Of the 20 "adapt", 8 are editing tests that leave no text in the guide, 4 are mechanisms, 8 are replacements.

Warning on the 20: taking all of them as text would itself be rule growth. Only the six picks of section 4 are recommended for the next version. The others are free only as editing tests.

## 7. Notes on the less obvious verdicts

- **Element 7 changes a mandatory rule.** README:14 lists "checkpoints stop the agent" as mandatory. The adapted form keeps the stop for the two cases it was built for: the prompt's picture of the repository is wrong (section 2 gate, 04:64), and an action that cannot be undone. It removes the stop only for checks of the agent's own fresh edits. Evidence that the unconditional form costs time: 04:74 and 05:13 (the agent ran the canonical tool and stopped on the scope check), K48 (both steps under stop-don't-fix stopped on wrong gates), K19, and the adopter's own relaxation. This is a design decision for the author, not a correction.
- **Element 22 and the sequence.** The playbook words this as three locked stages. The guide already has two (criteria before code, 00:7-9). Adding a third stage or a "verification writer" role would lengthen the chain. Only the path protection is recommended. K02 (the agent writes its own allowed list) must be closed for it to hold; reconciled change 4 does that.
- **Elements 12 and 13 against README:14.** The guide's credibility rests on labelled provenance, and the reconciliation could confirm or correct K46-K49 only because the provenance was written down. So incidents should move, not disappear: chapters keep the rule, `examples/` and CHANGELOG keep the history. Agent-facing files keep neither.
- **Element 14.** External reviewers need the raw outputs in the PR body to check criteria (Block B items 1, 3, 7). What can be withheld is the agent's own assessment text. K16 was rated low and the correlation values are assumed, so this is a cheap wording change, not a priority.
- **Element 25.** The playbook says reviewers should get no hints. The guide's table says agents find defects "when given a focused specific checklist and a diff" (01:18). Neither gives data. Fewer reviewers with distinct lenses might cut the 30-60 minutes of orchestration (01:54), but that is untested; by the guide's own 04:95 it is a trial, not a rule.
- **Element 26 and pick 5.** Removing the prescriptive style is consistent with 05:79 ("a fix that removes it is better than a check that watches for it") and with Carbon's recommendation 7. The guide keeps the style for high-risk steps "where an agent's freedom is itself the risk" (04:91) and asks for a trial (04:95). The adopter's prompt sizes show the cost side only. Whether escapes rise without it is not known.

## 8. What the playbook does not help with

Confirmed clusters with no matching playbook element: K34 (one step at a time; state-file and changelog collisions), K21 and K22 (batch staleness, next-step handoff), K35 (resume after a stop), K36 (hotfix path; PB:98 names "slows urgent fixes" as a symptom only), K46-K50 (evidence claims in the guide), K08-K11 (starter linter and tests), K26, K31, K32 (template gaps). The playbook's "parallel" (PB:80-82) means parallel review workers, not parallel development steps.

## 9. Limits

- One pass, one reader. No second checker reviewed this file.
- "Addresses" is a mapping judged by reading, not a measured effect.
- Adopter facts come from one adoption in the author's own project.
- I did not tokenise the playbook; sizes are in words and bytes.
- I did not read other branches or `/home/user/Planning-Workflow`.
- Probe files are under `/tmp/claude-0/s/983388445139/scratchpad/wf/playbook-fit/`.
