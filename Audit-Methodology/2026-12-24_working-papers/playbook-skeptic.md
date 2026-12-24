# Playbook skeptic report

Subject: `/home/user/audit-work/inputs/Software_Agent_Boot_Playbook.md` (109 lines, 2,244 words, read in full).
Question: which of its elements survive an adversarial reading as rules for a lean methodology used by one architect-engineer or a small team with coding agents.
Line references `L<n>` are lines of that file. Measurements were run on a scratch copy at
`/tmp/claude-0/s/983388445139/scratchpad/wf/playbook-skeptic/in/pb.md` with `grep`, `wc` and one small Python script.
The `already_in_guide` column is out of scope for this task (n/a); nothing here compares the playbook to the guide.

## 1. What was checked and what was not

Checked (by reading the file and by commands):
- Every numbered element: section 0 commitments 1 to 7, Part I 1 to 3, Part II 1 to 2, Part III 1 to 3, Part IV 1 to 3, the execution loop. 19 elements.
- Whether the playbook keeps its own rules (examples, count-based names, uncited figures, blanket statements).
- Whether any scoping word that bounds cost is defined (`non-trivial`, `high-stakes`, severities).
- Whether the document offers any source, data or executable check.

Not checked:
- Whether the playbook's empirical claims are true in practice (for example that leaving prior conclusions in context "fails reliably", L55). No experiment was run. They are marked unverifiable from the document.
- Who wrote the playbook, when, and on what project experience. The file does not say.

## 2. Measurements (commands run on the scratch copy)

| Measure | Result |
|---|---|
| Size | 109 lines, 2,244 words (`wc`) |
| Code fences | 0 (`grep -c '```'`). The document ships no executable check. |
| URLs, citations, data, named incidents | 0 matches for `http`, `source:`, `study`, `measured`, `n=` and similar |
| Word `never` (whole word, any case) | 14: L12 x1, L13 x2, L14 x1, L15 x1, L17 x2, L26 x1, L41 x1, L57 x1, L71 x1, L85 x1, L86 x1, L89 x1 |
| Word `zero` | 12: L12 x1, L45 x1, L56 x2, L63 x1, L76 x1, L82 x3, L91 x1, L95 x2 |
| Word `every` | 17: L10, L12, L29, L48, L49, L51, L63, L64 x2, L68, L69, L70, L71 x2, L85, L100, L104 |
| Hard percentages | `100%` L63, `0%` L76, `30%–40%` L93, `~30–40%` L105, `55/45` L56, `2–3` L82 |
| Definitions of `non-trivial`, `high-stakes`, `high-leverage` | none (used at L14, L17, L100; L105; L98) |
| Severity vocabularies | three, none defined: "high-severity" / "low-severity" L85, "critical/high-severity" L95, "`P0/P1`" L109 |
| "Measurable triggers" (L31) | no trigger or metric is given anywhere in the file |
| Sentence length (rough split) | 84 sentences, median 21 words, 14 over 30 words, 4 over 40, longest 74 (L76) |

## 3. Internal contradictions and self-violations

Each item quotes the rule and the place that breaks it. "Tension" means the two can be reconciled only by reading one of them less literally than it is written.

C1. The rule against examples is broken by the document that states it.
- Rule, L50: "Replace comma-separated sub-case lists and *"for example / such as"* illustrations in normative rules with the **single underlying mechanism**". L45 heading: "Zero Salience Magnets".
- Breaks: L15 `("verified", "safe", "complete", "no issues")`; L41 `("isolated", "sand-boxed", "immutable", "atomic")`; L57 "(`03-...`, `init_22_items`)"; L84 "(consistency, omitted contracts, adversarial abuse, quantitative math, operational failure)"; L98 "such as requiring an agent to fill out a self-certified "Red-Team Checklist" paragraph before merging".
- The exemption at L49 (literal members only for "a finite contract closed by your own system") does not cover these: all five are open-domain illustrations. The playbook is in scope of its own rule because L6 offers it as an agent boot prompt and L46 names "specifications, prompts, and engineering rules".

C2. The naming rule is broken by the document's own names.
- Rule, L57: "Name files, modules, and concepts by durable semantic role rather than sequence numbers or item counts".
- Breaks: "seven foundational commitments" L10, "Three Intensional Litmus Tests" L48, "Four-Source Verification Derivation" L66, "Five-Gate Anti-Overfitting Firewall" L76, "Two-Wave" L80/L83/L105, "Two-Round" L92. L75 refers back to "the four derivation sources", so adding a fifth source forces edits at L66, L67 and L75. That is the rename churn L57 says the rule prevents.

C3. The rule on figures is broken by the 30 to 40 percent figure.
- Rule, L13: "Never state a calculated figure unless read verbatim from an authoritative source or computed explicitly in the current turn."
- Breaks: "`30%–40%`" L93, "~30–40%" L105, "`55/45`" L56, "`2–3`" L82. The file has no source and no computation for any of them.
- The figure also changes status inside the file: L93 says "expect to red-team away `30%–40%`" (an expectation), L105 says "cut ~30–40% speculative bloat" (an instruction inside the per-task loop).

C4. The rule against blanket statements is broken by the document's own claims.
- Rule, L15: "Never issue blanket assurances".
- Breaks: "fails reliably" L55, "reliably catches two bounded residual classes" L94, "collapses immediately" L91, "degrades instantly" L98, "review rounds never terminate" L89. None states what was observed or where.

C5. The Goodhart rule (Part IV 3) is contradicted by prose gates elsewhere.
- Rule, L98: "Any process rule that gates progress on **prose rituals** [...] degrades instantly into boilerplate theater" and "Automate only mechanically falsifiable checks".
- Prose that an agent must produce, with no mechanical test given: L6 "Confirm your posture briefly and await instructions" (a self-certified statement at session start); L63 "an explicit, independently reviewed justification (`RETIRED`)"; L76 five gates before accepting a rule, of which gate 2 "Substantive Delta (real decision improvement, not cosmetic reshuffling)" is a judgement; L15 "State what was checked, state what was *not* checked" (self-reported; it does not gate progress, so this one is a weaker case).
- The file contains no executable check at all (0 code fences), so by its own L98 standard nothing in it is yet automated.

C6. The number of reviewers and what they may see is not consistent.
- L82: "`2–3` non-overlapping analytical dimensions". L84 then lists five failure modes for Wave 1.
- L82: hand each worker the complete artifact with "zero diff priming". L86: critics see "only the objective diff, current files, and deleted-clause report". Both are in Part IV 1 and L84 says the reviewers attack "the design or change". Tension: a change review cannot both exclude and consist of the diff.

C7. "Two-Wave" (L83 to L85) and "Two-Round" (L92 to L95) are never related to each other.
- L83 says "1 Bounded Cycle". L92 to L95 describe two rounds, where the Round 1 culling (L93) reads like Wave 2 (L85). The loop uses both: step 2 "1 blind Two-Wave cycle" (L105) and step 6 "1 blind post-stage check" (L109). A reader cannot derive the number of passes from the text.

C8. Commitment 1 cannot be met as written, and it pulls against two other rules.
- L12: "Verify every symbol, behavior, constraint, count, and status directly against live primary artifacts or real execution output in the current turn." Literal compliance means re-verifying everything on each turn.
- Tension with L18 "Move fast and autonomously".
- Tension with L56, which forbids overturning "an established design decision or synthesized state" without new evidence. L12 calls prior summaries "never evidence"; L56 protects prior synthesized state by default.
- The loop already softens it: L104 says only "Read primary artifacts directly".

C9. "Incident Amnesia" against the method-gap loop. Tension.
- L51: "Strip every trace of *how* a defect was discovered".
- L75: when a defect escapes, "Ask *why* the four derivation sources failed to catch it upfront, and tighten the derivation process".
- L75 adds process after each defect; L51 removes the record of why. The file does not say where the reason is kept (L50 covers worked examples and anti-pattern lists only). A later reader cannot check whether a rule is still needed. Opinion: L75 without a place for the reason is the mechanism by which process documents grow after every incident.

C10. Speed claims against sequence. Tension.
- L74: "Lock interfaces first, write failing/pending verification checks second, and implement third." Three ordered phases per change, with the implementer mechanically barred from the second.
- L98 criticises rules that "slow urgent fixes". L18 says "Move fast". The playbook applies "Subtract-First" (L16) to product design only, not to its own process.

C11. Length budget without a number, in a document offered as a boot prompt.
- L57: "Treat specification and instruction length as a hard budget". No budget is stated. The document itself is 2,244 words and L6 says to load it at session start for "all design, coding, review, and verification work".

## 4. What a reader cannot verify

Unverifiable from the document (no source, no data, no incident, no test):
- L46: examples "narrow attention onto the named example while blinding both humans and agents to sibling cases".
- L54: "Context windows degrade long before they hit token limits".
- L55: telling a reviewer to ignore visible conclusions "fails reliably".
- L67: "Tests written *after* implementation mirror the author's blindspots."
- L85: "Fresh reviewers frequently hallucinate plausible-sounding edge cases."
- L93: the 30 to 40 percent figure. L94: Round 2 "reliably catches two bounded residual classes".
- L91: once the ownership boundary is explicit, "noise collapses immediately".

Opinion: several of these are plausible and match common practice (anchoring, test-after bias). Plausible is not confirmed. The playbook's own L51 rule removes exactly the evidence that would let a reader check them.

## 5. Cost model if followed literally

Derived from the text only.
- Every non-trivial task (loop, L100 to L109): step 6 "Run 1 blind post-stage check" has no "high-stakes" qualifier (step 2 has one). Read literally, each non-trivial task needs at least one extra clean-context pass, plus a pass to verify what it reports (L85, L95).
- High-stakes decision: Wave 1 with 2 to 3 fresh reviewers (L82), a counter-falsification pass over every Wave 1 claim (L85), edits, a blind Round 2 (L94), verification of Round 2 findings (L95). Minimum 3 fresh contexts and 5 passes. "High-stakes" is not defined, so the bound depends on judgement.
- Every edit (L14): stage, apply, read back, diff.
- Every migration, split, refactor or summary of an authoritative artifact (L62 to L64): a clause ledger at 100 percent, an independent review of each retirement, a grep of every reference.
- Every invariant (L68): one identifier in "a single traceability ledger" and one check. A single shared ledger file is a merge hotspot for parallel work (opinion).
- Every prose estimate (L71): an executable formula check.
- Every rule or prompt change that fixes a case (L76): five gates, including a holdout set that development may not see.

## 6. Element verdicts

Verdict key: sound, sound_with_limits, reject. "Checkable" means a second party can test compliance from artifacts without trusting the agent's statement.

| # | Element | Verdict | Claims to prevent | Cost per task if literal | Reason |
|---|---|---|---|---|---|
| 0.1 | Primary-source truth only (L12) | sound_with_limits | Stale summaries and memory treated as fact | Re-verify each relied-on fact each turn; unbounded if "every" is literal | Core is sound. "every [...] in the current turn" cannot be met. Checkable only for claims that reach the output. Tension with L18 and L56 (C8). |
| 0.2 | Explicit counting, derived numbers (L13) | sound_with_limits | Invented counts and arithmetic | A list or the command next to each number | Cheap and checkable in the output. Literal enumeration fails for large counts; showing the command should satisfy it. Broken by the playbook's own 30 to 40 percent (C3). |
| 0.3 | Preview, mutate, read back, diff (L14) | sound_with_limits | Silent tool truncation or wrong writes | One extra read and diff per edit | Worth it for generators, formatters, bulk scripts. Redundant per single edit when the tool reports failure and the diff is reviewed before commit. "non-trivial" undefined. Visible only in a transcript. |
| 0.4 | Bounded claims (L15) | sound_with_limits | Blanket "verified" or "safe" | A few lines per report: checked, not checked | Useful and nearly free. Self-reported, so not mechanical; a reviewer can rerun the listed checks. Banned-word list is an example list (C1). Playbook breaks it (C4). |
| 0.5 | Subtract-first (L16) | sound_with_limits | Added components and knobs | None | Prose heuristic, not checkable. Fits a lean goal. The playbook does not apply it to its own process (C10). |
| 0.6 | Author never grades itself (L17) | sound_with_limits | Confirmation bias in shared context | One separate context or reviewer per non-trivial design, refactor or audit | Sound if a predefined deterministic check counts as the independent grader; the text does not say so. "non-trivial" undefined. Adds a pass each time otherwise. |
| 0.7 | Autonomy on reversible work, human on irreversible (L18) | sound | Irreversible damage; needless stops | One stop per irreversible action; none otherwise | Clear criterion, speeds up reversible work. Becomes checkable once a project lists its irreversible actions. Not specific to a system type. |
| I.1 | Evidence, proposals, ground truth (L23 to L26) | sound_with_limits | Trusted state overwritten by noisy interpretation | Workflow reading: none extra. Design reading: staging and replay architecture | Workflow half (agent output is a proposal until a check confirms it) is general. "recomputable views" and "monotonic conservation" are design advice for data-ingestion systems. |
| I.2 | One-way doors vs trigger-gated complexity (L29 to L35) | sound_with_limits | Premature complexity; late structural rewrites | One classification per design choice | Principle is general. The table is distributed-systems content (sharding, multi-region). "Measurable Triggers" promised, none given. Not checkable as written. |
| I.3 | Cross-boundary and lifecycle invariants (L38 to L41) | reject | Bugs at retry, rollback, restore seams | Design review effort on each stateful feature | Product-design advice for stateful server systems (quotas, snapshots, revocation), not a development-process rule. Third bullet restates 0.1 and 0.4. Keep out of a general methodology. |
| II.1 | Intensional laws, no examples, incident amnesia (L46 to L51) | sound_with_limits | Rules overfitted to one case; special-case patches | Rewrite pass on each rule; examples moved to tests | "One criterion for open domains" survives. "Zero" examples and "strip every trace" are absolutes the playbook itself breaks five times (C1). Amnesia removes the reason a rule exists (C9). Effect claim unverifiable. |
| II.2 | Blinding, hysteresis, fixed point, budget, naming (L54 to L57) | sound_with_limits | Anchoring, flip-flop rewrites, instruction bloat, rename churn | Fixed-point test: one extra pass per pass. Others: near zero | Five rules in one element. Blinding and hysteresis are checkable (inputs given; evidence cited). Fixed-point "zero structural churn" cannot be guaranteed with a stochastic model. Budget has no number (C11). Naming broken (C2). |
| III.1 | Exhaustive accounting, neighbor sweep (L62 to L64) | sound_with_limits | Silent drops during migration or split | Clause ledger plus independent review per retirement; one grep per edit | MOVED/RETIRED ledger is checkable and justified for rare migrations of normative text. "100%" on every refactor or summary is disproportionate. Neighbor grep is cheap and checkable. |
| III.2 | Four-source verification derivation (L67 to L71) | sound_with_limits | Tests that mirror the author's blind spots | ID and ledger row per invariant; conformance test per interface; formula check per prose number | Single-source constants and negative tests survive. "Every" five times; a full traceability ledger is heavy for a small team and a merge hotspot. Count in the name (C2). |
| III.3 | Role separation, method-gap loop, five-gate firewall (L74 to L76) | sound_with_limits | Agents weakening tests; overfitted rule changes | Three ordered phases per change; holdout set and baseline run per rule change | Mechanical protection of checks from the implementer is checkable and is the best enforceable item. Strict sequence is a per-change waterfall (C10). Five gates fit prompt or heuristic tuning only. |
| IV.1 | Blind parallel orchestration, two-wave falsification (L81 to L86) | sound_with_limits | Parallelized agreement; reviewer false alarms; persuasion by PR narrative | 2 to 3 fresh reviewers plus one counter-falsification pass per decision | Wave 2 (prove reviewer findings against primary sources before acting) survives and saves work. Adds agents. Reviewer count and diff rule inconsistent (C6). "high-stakes" undefined. |
| IV.2 | Ownership boundary, two rounds, stopping rule (L89 to L95) | sound_with_limits | Review rounds that never end; prose duplicating code | One boundary statement per document; at most two review rounds | Boundary and stopping rule are checkable in part and cut work. 30 to 40 percent unsupported (C3). Severity undefined in three vocabularies. Applies to prose design documents, not code. |
| IV.3 | Goodhart's law on process governance (L98) | sound | Self-certified checklists as theater | None; removes steps | Gives a usable test for any gate: can it be mechanically falsified. Its first sentence is an absolute. The playbook breaks it elsewhere (C5), which does not weaken the test. |
| Loop | Compact agent execution loop (L100 to L109) | reject | Six failure modes, one per step | Six ordered steps; at least one fresh-context check on every non-trivial task | Steps 3 and 4 are project setup, not per-task. Step 6 is unconditional. Step 2 turns the 30 to 40 percent into a quota. Mixes document audit with coding. Steps 1 and 5 survive alone. |

## 7. Top picks (what survives best)

1. 0.7 Autonomy on reversible work, human sign-off on irreversible actions. Needs a short project list of irreversible actions to be checkable.
2. IV.3 The Goodhart test: a gate must be mechanically falsifiable, otherwise it is not a gate.
3. 0.4 Bounded claims: report what was checked and what was not.
4. 0.2 Counts and figures come with the list or the command.
5. IV.2, two parts only: the statement of what prose owns versus what executable artifacts own, and the stopping rule for review rounds. Without the 30 to 40 percent figure.
6. III.3, first bullet only: the implementer cannot edit the checks, enforced mechanically.

Runners-up, as sub-parts: IV.1 Wave 2 (verify reviewer findings before acting on them); II.2 physical blinding and the hysteresis rule (no overturn without new evidence or a rule breach); III.1 MOVED/RETIRED accounting, limited to migrations and splits of normative text.

## 8. Main risks of adopting the playbook

1. Pass and agent inflation. Literal reading requires at least one fresh-context check on every non-trivial task (L109) and, on a "high-stakes" decision, 2 to 3 reviewers, a counter-pass and a blind second round (L82 to L95). The words that bound this ("non-trivial", "high-stakes") are undefined.
2. Importing self-contradiction. The document breaks its own rules on examples (C1), naming (C2), figures (C3), blanket claims (C4) and prose gates (C5). Adopted whole as a "constitution" (L2, L6), it brings those contradictions with it.
3. Unverifiable basis. Zero sources, data or incidents. The 30 to 40 percent figure appears as an expectation at L93 and as an instruction at L105; used as a quota it can cause valid findings to be cut.
4. Absolutes that cannot be met (14 "never", 12 "zero", 17 "every", "100%", "0%"). An agent held to them either stalls or produces compliance statements, which is the failure L98 describes.
5. Domain content presented as general. Part I and the five-gate firewall (L76) address stateful data and distributed systems and prompt or heuristic tuning. They are not development-process rules for arbitrary software.
6. Sequential structure. Contracts, then checks, then implementation (L74), a single traceability ledger (L68) and a six-step ordered loop (L100 to L109) add ordering dependencies per change. Opinion: for a small team this is the waterfall shape the lean goal wants to avoid.

## 9. Bottom line

The playbook is a list of principles in prose. It contains no executable check, no defined threshold and no evidence. Used as a source of single rules it has six items worth taking (section 7). Used whole, as a session boot prompt or as a per-task loop, it adds passes and agents, and it contradicts itself in at least five confirmed places.
