# Amendment critic, consistency lens: A1 to A9 against the v3 direction

Date: 2026-12-24. Read-only work. Guide at `450c446`, adopter at `4f7384f`.

References: `v3:NN` is a line of `AUDITS/2026-12-24_v3-direction.md`. `02:92` is line 92 of the guide's chapter file 02. `anatomy` is `/home/user/audit-work/out2/checks-anatomy.md`, `deviations` is `/home/user/audit-work/out2/adopter-deviations.md` (both written this round by other specialists).

## 1. What I read and what I checked myself

Read in full: `2026-12-24_v3-direction.md` (178 lines); guide `README.md:10-30`, chapter 00, `02:50-115`, `04:60-118`, chapter 05, chapter 06, chapter 07, `CHANGELOG.md:1-30`; reconciled recommendations, changes 1, 8, 9 and 10.

Commands I ran (all read-only):

| Check | Command | Result |
|---|---|---|
| Lines of the nine per-step check files | `wc -l prompts/phase7/v7.7.*-checks.sh` in the adopter | 804, 1461, 1699, 1384, 1803, 2785, 3045, 3459, 3855; total 20,295 |
| Code lines changed per step merge | `git show --numstat --format= -M <merge> -- firmware/core dashboard/core dashboard/components src scripts`, added plus deleted | 307, 327, 792, 40, 500, 2153, 751, 3186, 625 (same as `anatomy` section 2) |
| Wider denominator, two steps | same command plus `firmware/local_components tests` | v7.7.3.1: 4,331 lines, ratio 0.80. v7.7.1.5: 70 lines, ratio 19.77 |
| Size of the guide's gates and their tests | `wc -l -c templates/scope-gate.py templates/lint-prompts-starter.sh tests/run-tests.sh` | 78, 65 and 98 lines |
| The v2.3.1 fix | `git show --stat 450c446` | template +3 -2 lines, tests +25 lines |
| Adopter decision log | `grep` on `Docs/decisions/decision-log.md` | header line 3 "One-line index of architectural decisions"; 8 rows from line 50 on contain "HowTo"; one match for "exception to HowTo"; 18 rows say "exception(s) to PLAN-012" |
| Caps and their exceptions | rows at `decision-log.md:100`, `:125`, `:150` | PLAN-057 sets "at most 2 producer sessions for MEDIUM and 3 for HIGH"; PLAN-082 and PLAN-107 allow changes "after ... budget of two producer sessions" |
| Feedback path | `prompts/handoff/phase7/method-return-2026-12-08.md:7`, `:38`; `decision-log.md:105` | "its audit loop had no exit"; "the HowTo, whose candidates are decided at R17"; the reality check "runs at Phase 7's closure" |
| Binding files | `git show <commit>:<path> \| wc -c` for four files | 31,236 bytes at `8062726`, 94,199 at `4f7384f` |
| UI and firmware coupling | `AGENTS.md:23`, `firmware/core/config.h:31`, `playwright.config.js:93` | `dashboard/dashboard.h` is generated and embedded in the firmware; browser tests run against `node tests/mock-server/server.js` |
| What a check file does | `prompts/phase7/v7.7.3.2-checks.sh:2-8` | "It also writes the scope list, copies the supplied files and inserts the decision rows ... writes the fixed lines of CURRENT-STATE.md and of the plan of record, posts the one Codex request" |
| Size of the draft | `wc` on the nine amendment texts and on `v3:41-48` | amendments 2,874 characters, 527 words; the kernel 1,445 bytes, 262 words |

Not re-checked by me, taken from this round's reports and marked where used: the classification of 15 stops (7 wrong checks), the 117 decision-log rows by class, the 8,462 lines of host tests in prompts, "amended after dispatch in 5 of 9 steps", the exceptions PLAN-088 and PLAN-095 to 097.

## 2. Result in one table

| Id | Verdict | Main problem |
|---|---|---|
| A1 | sound if changed | The last sentence removes "defined beforehand" for revertible work, which kernel 1, step 1 and A5 keep. The weakening is not stated. |
| A2 | sound if changed | "A file and line" contradicts the guide's own anchor rule. The scope is every statement, which no check can cover. Same rule already has three homes. |
| A3 | sound if changed | (c) is not measurable as written and fails at the small end. Its remedy "split" makes the measured ratio worse. (a) adds a review the step does not have. |
| A4 | sound if changed | One read against the v3 direction's one read plus one re-read. Does not bound review rounds. Prose cap of the kind the adopter set aside. |
| A5 | sound if changed | A second definition of done. Conflicts with step 6 on declined high findings. "Only when a class recurs" is wrong for what cannot be undone. |
| A6 | sound if changed | "Removing needs only silence" removes exactly the guards whose normal state is silence. |
| A7 | sound if changed | The interface file has no owner. The step still needs the one shared target. Nothing checks "only". |
| A8 | sound if changed | The deviation line has no home. The adopter's record shows that projects do not see their own deviations. Two of the five numbers are not in git. |
| A9 | sound if changed | Names a kernel of three where section 3 has eight. Per-rule labels are a rule register. "Re-tested" has no test and no owner. |

None is rejected. Every one of them answers a requirement of the author. None can go in as drafted without contradicting the v3 direction or another amendment.

A general point first, because it affects all nine. The draft uses the word "check" 16 times in four meanings: anything that can fail, a review included (A1); an acceptance command in the task (A5, first sentence); a script written for one step (A3c); a gate that runs on every step (A6). The v3 direction refused a glossary because "most of the terms they untangle are gone" (`v3:152`). Three of the contradictions in section 5 below come from this one word. Opinion: three fixed words remove them without a glossary. "Test" is in the project's suite and stays. "Acceptance check" is in the task and serves one step. "Gate" runs on every step.

## 3. Each amendment

### A1 Trust rule

Contradictions.

- A1's last sentence, "Checks written in advance are for what cannot be undone", against kernel 1, "a check that was defined beforehand" (`v3:41`), against step 1, where a standard-tier task holds "acceptance checks as commands" (`v3:54`), against A5, "its acceptance checks pass", and against the guide: "a check you defined in advance" (`00:26`), "Write down what "done" means before anyone touches code" (`00:7`), "You **must know** what the expected output of every step is" (`README.md:26`). Read literally, A1 says a standard step needs no acceptance check written before the work. Read kindly, "checks written in advance" means the per-step check file of the adopter. The sentence does not say which.
- "How much checking is set by what a mistake would cost and how soon it would show" gives two measures. Kernel 6 gives one: "Risk is set by reversibility" (`v3:46`), and decision 7 keeps two tiers because "Reversibility has two outcomes" (`v3:138`). "How soon it would show" has no consequence in A1's next two sentences, which use reversibility only. It is prose without effect.
- A1, kernel 1 and the third item of A9 ("a check that could fail stands between a proposal and anything built on it") are three wordings of one rule, beside `README.md:22-26` and `00:26`. Kernel 7 says each fact has one home (`v3:47`).

Does it weaken the non-negotiable rule, and is that said? Partly, and no.

- Not weakened: "checked before it is built on". `README.md:26` already accepts "a build, a test, a grep count, a measurement from the running system, a review" as the check. A1's "build, tests, one independent review" is inside that list.
- Weakened: "defined in advance" and "you must know the expected output". For revertible work A1 lets the check be whatever the project already has. The existing tests were written before this change, but they do not test the new behaviour. New behaviour is then confirmed by tests the agent writes in its branch (the stated exception of kernel 2, `v3:42`) and by one reviewer. That is a real change of the rule the author marked with "can't stress the above rule strongly enough" (`README.md:24`).
- The draft does not say so. The v3 direction did say it for the other mandatory constraint: "This changes one of the three constraints README:14 calls mandatory" (`v3:108`). A1 needs the same sentence.

Second rule needed? Yes if the last sentence stays: a rule that puts acceptance checks back at the standard tier.

Checkable? "Something that could have failed has checked it" is checked by step 5 (`v3:58`). The proportion sentence is prose.

Replaces: kernel 1 (`v3:41`), `README.md:22-26` and `00:26`. The draft does not say this. If it is added beside them, the total grows.

Smallest change. State that A1 is the new text of kernel 1. Last sentence becomes: "Checks beyond the task's acceptance checks are written in advance only for what cannot be undone." Delete "and how soon it would show". Add one open sentence: "For revertible work this drops the requirement that every check be defined before the work; the acceptance checks of the task stay."

### A2 Grounding rule

Contradictions.

- "A file and line" against `04:86`, "Anchor by symbol, not line number", and `05:44`, "A `file:line` reference without a re-verify command next to it is a defect". A line number in a record that names its commit is fine. A line number in a task or plan is the defect the guide lists as F-5 (`05:27`).
- A2 "generalises guide 02:92 and 04:78-87". The v3 direction keeps both "in substance" (`v3:94`), and `05:42-44` holds the same rule a third time. A2 would be a fourth home unless it replaces them.

Checkable? Not as written. "A statement about the code, the running system or the project" in any document cannot be found by a tool, and a rule on every statement makes every record longer. Two places are checkable and already exist: the precondition block of the task, which is commands (`v3:54`), and a review finding, which can be required to name file and symbol. A further gap: A2 asks for a source, and nobody is asked to open it. A model can invent a citation as easily as a fact. For task preconditions step 5 runs them outside the agent's session. For plans, audits and reviews nothing does.

Replaces: `02:92`, `04:84-87`, `05:42-44`, if said. Then the total falls.

Smallest change. Narrow the scope to statements that a decision or a later step rests on. Word the source as "a command, or a file and symbol at a named commit". Say which three passages it replaces.

### A3 Check economy

(a) "it is reviewed like code". Code gets at least one independent reviewer (`v3:59`). The checks of a step sit in the task. A standard-tier task gets no independent read (`v3:54`; the read is a high-tier item, `v3:62`), and A4 caps reads at one. So (a) either adds a review to every standard task or means nothing. It also points the wrong way for the author's second requirement: the adopter's answer to "a check can be wrong" was a rule that every gate gets a negative test (contract rule 9.2), and the adopter records "BLOCK TESTS PASS 287 of 287" for the check file of one step (both from `anatomy`, key facts; not re-checked by me, and the link between the two is my reading). Opinion: the first half of (a) is the useful part. Delete the second half.

(b) Consistent with step 5 and with `README.md:26`. Two notes. "A check worth keeping is added to the test suite in the same change" contradicts A5 and A6, which allow a new check "only when a class recurs". The suite files a test goes into must be in the task's path list (kernel 4, `v3:44`); the draft does not say that.

(c) Is "smaller than the change they check" measurable? Not yet. Four things are open.

1. The paragraph sets the number and leaves it open. First sentence: "smaller than the change", which is a ratio below 1. Last sentence: "The project sets the number." One of the two has to go.
2. No unit and no denominator. On the adopter the same step changes sides with the denominator: v7.7.3.1 has 3,459 check lines against 3,186 changed lines in the code paths (1.09, over budget) and against 4,331 lines when `firmware/local_components/` and `tests/` are counted (0.80, inside budget). Both are my recounts.
3. It does not say whether tests added to the project's suite count as "checks written for a step". If they do, the boundary case fails: a one-line fix with a three-line regression test is three times over budget, and the prescribed remedy is "split or simplify it; do not add checks". A one-line fix cannot be split, and the test is what (b) asks for. The guide's own last release is this case: v2.3.1 changed the template by +3 -2 lines and added 25 lines of tests (`git show --stat 450c446`), which `CHANGELOG.md:9` reports as the right thing to have done.
4. A ratio has no floor. Any fixed cost per step dominates a small step. On the adopter the smallest step, v7.7.1.5 with 40 changed code lines, has the highest ratio, 34.60. The two largest, 2,153 and 3,186 lines, have the lowest, 1.29 and 1.09.

Point 4 also shows that one of the two remedies is backwards. "The step is too large: split" lowers the denominator of each part. On the adopter's numbers a smaller step has a worse ratio, not a better one. A budget written as a ratio rewards large steps, which is the opposite of what kernel 6 and section 7 want. Only "the task is over-specified: simplify" follows from the measurement.

(c) against the v3 direction: section 12 refuses "diff-size budgets and new KPI rows. None was observed" (`v3:155`). A check budget is a size budget, and A8 adds the matching number. The basis of the refusal has changed, since the check size is now observed in 9 of 9 steps. The amended text has to say that it lifts this refusal for one number, otherwise the document contradicts itself.

(c) is otherwise in line with kernel 8, "Size limits are checks" (`v3:48`). As a gate that stops an agent it would be one more gate that can stop correct work; 7 of the adopter's 15 stops were wrong checks (`anatomy` section 5.1, not re-checked). As a size check at planning time it stops nobody in the middle of a step.

(d) Consistent with reconciled change 1 (tests of the shipped gate in `tests/run-tests.sh`) and with step 5, where the gate "runs from the copy on `main`" (`v3:58`). The guide meets it today: 98 test lines for 143 lines of gate and linter. It replaces nothing in the guide, which has no rule that tests each gate per step. It answers a rule of the adopter (contract 9.2). It is a prohibition with no check of its own.

Replaces: nothing in the v3 direction as drafted. Candidates: `02:64` ("The tier is the only lever"), the row "Verification-to-production ratio" of `06:75` and `07:36`.

Smallest change. In (c) count only one-use checks; tests in the project's suite are exempt. Make the gate an absolute size limit on the task file, in the size check that reconciled change 10 already proposes, with the number set by the project. Report the ratio at closure as one of A8's numbers and do not gate on it. Delete "or the step is too large: split". In (a) delete "it is reviewed like code". Keep (b) and (d).

### A4 Stopping rules

Contradictions.

- "A task gets one independent read at most" against the v3 direction in three places: "one independent read of the task before dispatch, with one re-read at most" (`v3:62`), "One re-read at most; then run it" (`v3:91`), "at most one re-read of a task" (`v3:126`). One against two.
- In the v3 direction the read is a high-tier item. A4 says "a task", any tier. Read with A3a it moves toward a read at every tier, which is the path the adopter took (PLAN-043, "one internal sub-agent round at every tier", quoted in `deviations`; not re-checked).
- A4 "makes the guide's freeze rule ... standing". The freeze rule also stops "methodology rewrites" and "rewrites of the producer prompt" (`05:62`) and is listed as kept (`v3:94`). A4 takes over the audit part only. Kept beside A4 it is a second home; replaced by A4 it loses two of its three parts. The draft does not say which.

What it does not cover. Review rounds on the change request. "Review findings are assessed once" bounds the assessment, not the number of rounds; the guide records "one PR took four rounds" (`06:87`). Changes to a task after dispatch are also unbounded (5 of 9 adopter steps, `anatomy`; not re-checked).

Checkable? No. It is a prose cap. The adopter's record shows what happens to prose caps: the freeze was adopted on day one (`decision-log.md:50`) and 18 later rows are "exception(s) to PLAN-012" (my grep); the session caps of 2026-12-08 (`decision-log.md:100`) were set aside by 2026-12-11 (`:125`) and again on 2026-12-16 (`:150`). The guide predicts this at `05:34`. A4 can be made countable without a new tool: an exception to a stopping rule is a deviation line under A8, and the count of such lines is visible at closure.

Replaces: the row "Open-ended audit of prompts" (`v3:91`) and `05:60-64`, if said.

Smallest change. Take the wording of `v3:62` (high tier: one read, one re-read) and drop A4's first sentence as a separate statement. Keep "An audit is not audited." Say whether a fix made after review gets a new review round; today nothing bounds that. Count each exception as a deviation line.

### A5 Good enough

Contradictions.

- A5 is a second definition of done. Steps 5 to 7 already define it: checks on the head, review, "The human merges a head on which step 5 passed" (`v3:58-60`). A5 names only "acceptance checks"; step 5 names "the scope gate, the build, the tests and the acceptance checks". Two definitions that differ will be read as two rules.
- "No high finding is open" against step 6: "The agent assesses the findings and lists every high finding it declines first; the operator decides those" (`v3:59`). Under step 6 a high finding can stay unfixed by the operator's decision. Under A5 it is unclear whether that finding is "open".
- "Adds a check only when a class recurs" against A1's last sentence and kernel 6. For a class that cannot be undone, waiting for the second loss is the wrong rule, and A1 itself says such checks are written in advance.
- The same clause against A3b, as noted.
- The clause duplicates a rule the v3 direction keeps: "lint for a rule only after its class has recurred" (`v3:94`).

Checkable? "Acceptance checks pass": yes, step 5. "No high finding is open": only if findings carry a severity the platform can list. "Counts escaped defects by severity": needs a tracker label and a definition of "escaped"; the guide has the two counts at `05:72-73` without a definition, and the adopter's state file shows the related ratio as "not recorded" (`CURRENT-STATE.md:272`, quoted in `deviations`; not re-checked).

Replaces: `02:11-13` (done means the code and every deliverable) and the text of step 7, if said.

Smallest change. Make A5 the text of step 7: "A step is done when step 5 passed on the head and every high finding is fixed or decided by the operator. Defects found later are fixed by a new step." Move the last sentence to A6 and give it the exception for what cannot be undone.

### A6 Gates earn their keep

Does "removing needs only silence" conflict with rare, severe failures? Yes.

- A guard against a rare failure is silent in most phases whether it works or not. A failure that happens in 5 % of steps is absent from a 9-step phase with probability 0.95^9 = 0.63; at 2 % it is 0.83 (my arithmetic). One phase of silence is weak evidence that the class is gone.
- A guard can be silent because it works. An agent that knows the scope gate runs stays in scope.
- The checks that fit this description are the ones the kernel is built on: the scope gate and the results produced outside the agent's session (kernel 2, `v3:42`), the rollback "run once before any production target changes" (`v3:62`, `04:117`), the credentials rule (`04:103`; a P0 class in the adopter's `AGENTS.md`). A6 as drafted would remove them after one quiet phase. That contradicts kernel 2 and A1's last sentence, and A9 calls the kernel permanent.
- The guide took this incentive out once already. The KPI row for checkpoint saves reads "Record and investigate; no minimum" (`06:73`), changed in v2.3: "the checkpoint-save KPI no longer sets a minimum" (`CHANGELOG.md:19`). A6 gives every gate a minimum of one catch per phase.
- A6 also reverses `05:56`, "the number of prose rules goes down from phase to phase, while the number of lint rules goes up". Under A6 a lint rule whose class stopped coming back is removed. The reversal may be right, and it has to be stated.

What the evidence supports instead. The adopter's problem was not silent checks. It was checks that stopped correct work: 7 of 15 stops (`anatomy` section 5.1, not re-checked). The criterion the evidence supports is the false stop, not silence.

Second rule needed? Yes, two. What happens when the class of a removed gate returns: A5 and A6 say "a recurrence" is needed, and it is unclear whether the return counts. And "run on a sample" needs a rule for which steps.

Checkable? "When did it last fail for a real reason" needs a record of each failure and its kind. A8's "stops by kind" is that record, so A6 depends on A8. Lint failures on drafts before dispatch are recorded nowhere.

Cost is not in the rule. A silent check that CI runs in seconds costs nothing to keep. A silent check that needs a human action or a per-step script costs something every step.

Replaces: items 3 and 4 of the closure list (`06:58-59`), which only add, and `05:56`. The draft says "at phase closure" and does not name what it replaces.

Smallest change. "At closure, for every gate: how often did it stop correct work, and how often did it catch a defect? A gate with more false stops than catches is fixed or removed. A silent gate stays if CI runs it without a human action, or if it guards what cannot be undone; otherwise it is removed. It comes back on the first escape of its class." Delete "or run on a sample". Merge "adding needs a recurrence" into kernel 8.

### A7 Parallel by component

Contradictions and gaps.

- An interface file is a shared file. Kernel 4: "Shared files change at planning or at closure. A step edits a shared file only when it changes the fact that file records" (`v3:44`). A step that changes the interface edits it under that last clause, and every step on the other side then waits for that step. A7 does not say that an interface change lands first, as its own change. Without that sentence the UI still waits for the firmware step.
- Step 4 asks for evidence from the running system "at any tier" (`v3:57`), and section 7 lists "a target that only one build can occupy" under what "stays serial, by necessity" (`v3:114`). On the adopter the dashboard is compiled into the firmware image (`AGENTS.md:23`; `firmware/core/config.h:31`), so a UI step that must show running-system evidence needs the board and a firmware build. A7 makes the code independent. It does not make the step independent.
- "Only" is not checked. `v3:112`: "Nothing in v3 compares the lists mechanically." A7 adds a second level of ownership (component above step) and no check for either.
- "Interface file" assumes the interface is one file. A type definition, an API description, a schema or a set of recorded responses all fit; a prose description would not be a check (kernel 1).

What already exists. The adopter's browser tests run against a mock server with recorded responses (`playwright.config.js:93`, `tests/mock-server/`), in CI (`.github/workflows/browser-tests.yml:87`). That is an interface file in use: the UI is checked without a board.

Checkable? The dependency is, as a precondition of the task (`v3:54`). The independence is not.

Replaces: the first paragraph of section 7 (`v3:112`), if said. It adds the terms "component" and "interface file".

Smallest change. Put it in place of `v3:112`. Add: "A change to an interface merges first, as its own change. A step may take its evidence against the recorded interface; evidence from the running system is taken when the parts are integrated." The last clause changes step 4 and is opinion; without it the author's example (UI independent of firmware) does not hold on the source project.

### A8 Feedback from adopting projects

Contradictions and gaps.

- No home for the deviation line. The natural home is the decision log, and the v3 direction applies reconciled change 10 "as written" (`v3:160`), which rewrites the log's header to "process rules are edited where they are stated" and deletes the process row. A new file is what section 12 refuses (`v3:152`).
- "As one line". The adopter's log is headed "One-line index of architectural decisions" (`decision-log.md:3`), and its rows grew to a median of 704 bytes with 40 rows over 1,000 (`deviations`; not re-checked). A one-line rule without the row check does not hold.
- A project does not see its own deviations. Of the rows since adoption, 8 name the guide and one calls itself an "exception to HowTo" (`decision-log.md:87`; my grep). `deviations` lists six guide rules changed in practice and a verification chain the guide does not have. A rule that says "record each deviation" relies on the noticing that failed.
- "From git and the platform". Steps merged, days per step and bytes per line are computable. "Stops by kind" needs the stop comment to carry a kind. "Escaped defects" needs a label in the tracker. "By kind" and, with A5, "by severity" are several numbers each, so "at most five numbers" does not hold for its own list.
- "Bytes of task and checks per line of code changed" needs a fixed denominator, for the reason given under A3c.
- "Plus operator hours if they were logged". The v3 direction says the missing operator time is why no claim about speed can be made (`v3:34-35`), and the guide says "Capture timestamps when they happen, not reconstructed at closure" (`06:77`). An optional number will again be missing.
- "A deviation with a reason becomes a change to the guide or a labelled option." Both outcomes grow the guide. Kernel 8 needs a third: declined with a reason, as the v3 direction does for recommendations (`v3:77`).
- Timing and route. The adopter tied the same feedback to phase closure (`decision-log.md:105`) and held its candidates for the guide "until R17" (`method-return-2026-12-08.md:38`); 40 days and nine code steps after adoption it has not run (`deviations`; that no closure has happened is not re-checked by me). A8 ties it to closure again. The draft also does not say how the lines reach the maintainer when the project is private.
- Section 12 refuses "new KPI rows" (`v3:155`), and the row at `v3:86` already says "Per-phase numbers the operator computes from git and the platform". A8 is consistent with `v3:86` if it replaces the three lists of numbers the guide has: five at `05:68-73`, six at `06:68-75`, three at `07:34-38`.

Checkable? The numbers are. The deviation record is not, for the reason above. A fixed list at closure is: for each kernel statement and each step element, "as written, changed or dropped". That is 15 lines and does not depend on noticing.

Replaces: `05:66-75`, `06:66-77`, `07:32-38` and closure item 4 (`06:59`), if said.

Smallest change. Home: the project's own instruction file, as a tag on the rule that deviates, where the rule is stated anyway. Add the outcome "declined with a reason". Name the three lists it replaces. Trigger: closure or a set number of merged steps, whichever comes first. Make operator time one number the operator gives at merge, labelled an estimate, or say openly that v3 will not be able to claim speed.

### A9 Capability-dependent statements

Contradictions.

- "The kernel holds only rules that do not depend on model capability: a human decides what cannot be undone, state is in the repository, a check that could fail stands between a proposal and anything built on it." That is three rules. Section 3 has "Eight statements" (`v3:39`). The draft does not say whether the kernel shrinks to three or whether the eight pass the test. They do not all pass: kernel 5 contains "after one repair" (`v3:45`), a number that depends on what the agent can do.
- The human merge is not among the three. In the v3 direction it is step 7 (`v3:60`), "Merge: never" for the agent (`v3:102`), and serial "by necessity" (`v3:114`). Under A9 it becomes a labelled rule that is re-tested when the model changes, and under A1 the merge of revertible work is itself revertible. Together A1 and A9 open the way to automatic merges at the standard tier. That may be intended. It is not said.
- "Every rule outside the kernel is labelled observed or proposed, with its date." `README.md:14` has three kinds: observed, recommended default, mandatory constraint. A9 has two and drops the middle one without saying so. A date and a label on every rule is the content of a rule register, which section 12 refuses as a file (`v3:152`). The v3 direction already labels what has not run: "v3 labels the corresponding element "proposed"" (`v3:147`). A9's first sentence adds dates to that and extends it to every rule.
- "Is re-tested when a project changes model." No test is named and no owner. The adopter bound a venue, model or tool in 20 decision rows in 40 days (`deviations`; not re-checked). A re-test of every capability statement at each change is the kind of standing audit the author's second requirement rules out.

Checkable? The label could be linted. The re-test cannot.

A smaller route to the same end. The statement audit of this round proposes to reword or drop the capability claims (S03, S05, S06, S07, S10, S12 in `/home/user/audit-work/out2/statements.md`). If the method text makes no claim about what AI can or cannot do, there is nothing to label and nothing to re-test, and the numbers that do depend on capability (repairs before a stop, reads of a task, file-size thresholds) are project settings, which the drop table already says for most of them (`v3:82`, `v3:85`, `v3:88`).

Replaces: `README.md:14` and `v3:147`, if said.

Smallest change. One sentence: "The method text makes no claim about what AI can or cannot do. Such observations are in `examples/` with the model and the date. Numbers that depend on capability are project settings." Delete the rest. Decide the status of the human merge openly in section 3.

## 4. Does the total grow

The nine drafts are 2,874 characters and 527 words. The kernel they amend is 1,445 bytes and 262 words (`v3:41-48`). Added as a block beside the kernel, they triple it. Kernel 8 says "Nothing is added to the method without its check, or without removing something" (`v3:48`).

| Id | Replaces, if the text says so | Adds |
|---|---|---|
| A1 | kernel 1; `README.md:22-26`; `00:26` | nothing |
| A2 | `02:92`; `04:84-87`; `05:42-44` | nothing |
| A3 | `02:64`; the ratio rows of `06:75` and `07:36` | a size number for the task file in the size check of reconciled change 10; one closure number |
| A4 | row `v3:91`; `05:60-64` | nothing |
| A5 | `02:11-13`; step 7 | nothing |
| A6 | closure items 3 and 4 (`06:58-59`); `05:56` | one closure question |
| A7 | first paragraph of section 7 (`v3:112`) | the terms "component" and "interface file" |
| A8 | `05:66-75`; `06:66-77`; `07:32-38`; closure item 4 | a tag on deviating rules in the project's instruction file |
| A9 | `README.md:14`; `v3:147` | nothing, in the one-sentence form |

As drafted, no amendment names the text it replaces. The lead's statement that each "is meant to replace existing text" is an intention outside the text. Rule 1 of the reconciled recommendations ("Replace or delete text; add no section") and its byte count before and after would make it checkable.

Opinion: A1, A5 and A7 fit as new wording of kernel 1, step 7 and section 7. A4 and the last sentences of A5 and A6 fit into kernel 8. A2 fits as the one home of three guide passages. That leaves A3, A6 and A8 as new text, each with a number or a question that a tool or a closure step can answer.

## 5. Contradictions, listed

1. A1, "Checks written in advance are for what cannot be undone", against kernel 1 "defined beforehand" (`v3:41`), step 1 "acceptance checks as commands" at the standard tier (`v3:54`) and A5 "its acceptance checks pass".
2. A6, "removing one needs only silence", against A1's last sentence and kernel 2 (`v3:42`, `v3:62`): a guard against a rare failure that cannot be undone is silent when it works.
3. A5 and A6, "adds a check only when a class recurs", against A3b, "A check worth keeping is added to the test suite in the same change". The word "check" has four meanings in the nine drafts.
4. A3c first sentence, "smaller than the change they check", against its last, "The project sets the number", and against `v3:155`, which refuses budgets and new KPI rows because "None was observed".
5. A3c remedy, "the step is too large: split", against the measurement it rests on: the adopter's ratio is 34.60 at 40 changed lines and 1.09 at 3,186, so splitting raises it.
6. A4, "one independent read at most", against `v3:62`, `v3:91` and `v3:126` (one read and one re-read, high tier); and A3a, "reviewed like code", against section 4, where a standard-tier task gets no independent read.
7. A9, a kernel of three rules, against section 3's eight (`v3:39`) and against the human merge at `v3:60`, `v3:102` and `v3:114`. With A1 the merge of revertible work is no longer kernel, and the draft does not say so.
8. A7, components that depend "only through an interface file", against `v3:57` (running-system evidence at any tier) and `v3:114` (one target, one build).

Smaller ones, in section 3: A2 "a file and line" against `04:86` and `05:44`; A5 "no high finding is open" against `v3:59`; A6 against `06:73` "no minimum" and `05:56`; A8's home against reconciled change 10; A8 "at most five numbers" against its own list.

## 6. What the four requirements ask for and the texts still do not cover

1. Requirement 1, invented facts outside code. A2 asks for a source, and nobody is named to open it. A1's "something that could have failed" names no check for a plan, an explanation or an audit. "Good enough" is defined for code (A5) and not for these.
2. Requirement 2, what a check may do and how large a task may be. The adopter's check files also act: they write the scope list and lines of the state file, send deletes to boards and post a comment (`v7.7.3.2-checks.sh:2-8`). Six prompts carried 8,462 lines of tests as text (`anatomy`; not re-checked). A3 bounds neither actions in checks nor the size of the task.
3. Requirement 2, the project's own rules. Kernel 8 limits the guide. The growth happened in the adopter: its four binding files went from 31,236 to 94,199 bytes (my recount), more than the guide's README and chapters (76,118), and its check-file rule is its own (PLAN-031, `decision-log.md:73`). No amendment gives the project's instruction files a size check or a one-in, one-out rule.
4. Requirement 2, endless rounds after dispatch. A4 bounds reads before dispatch. Nothing bounds review rounds on the change request or changes to a task after dispatch.
5. Requirement 3, parallel work in practice. No mechanical comparison of path lists (`v3:112`), no rule for the one shared target, and no point at which integration evidence is taken.
6. Requirements 3 and 4, measuring speed and getting the feedback out. Operator time stays optional, so "faster" stays unmeasured (`v3:34-35`). The feedback waits for closure, which on the adopter has not come in 40 days (`deviations`; not re-checked), and no route is named from a private project to the maintainer.

## 7. Limits

- One reader, one pass. The contradictions are readings of draft sentences; the lead may have meant the kinder reading in several cases (A1's last sentence, A9's list of three). Where two readings exist I gave both.
- The proposed wordings in section 3 are opinion and have not been tried on a project. Three of them add something: a task-size number (A3), evidence against a recorded interface (A7), a trigger other than closure (A8).
- I did not re-run the classification behind "7 of 15 stops were wrong checks" or the decision-log classes. My argument on A6 uses the first; if it is wrong, the criterion "false stops against catches" loses its evidence and the arithmetic on silence remains.
- The probability figures assume independent steps and a constant rate. They illustrate that one silent phase is weak evidence; they are not measurements.
