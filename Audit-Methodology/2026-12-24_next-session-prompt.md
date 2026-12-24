# Prompt for the next session

Paste the text below into a new session that has the three repositories attached
(`HowTo-LLM-Assisted-Workflow-v2`, `ESP32-GW-multi-sensor`, `Planning-Workflow`).

---

Continue the methodology work on branch `claude/brave-gauss-98p4a3` of
`GCV-Sleeper-Service/HowTo-LLM-Assisted-Workflow-v2`, folder `Audit-Methodology/`.
Save everything you produce there, on that branch. Do not change the guide's text,
templates or tests, and read only `main` of the other two repositories unless I say otherwise.

Read first, in this order:

1. `2026-12-24_v3-direction.md`: the proposal for v3, its eight decisions (section 10),
   its three trials (section 11) and its open points (section 14). Then
   `2026-12-24_v3-direction-addendum.md`: my four requirements, what was found on the
   source project about check scripts, rule growth and feedback, and nine proposed
   changes to the direction.
2. `2026-12-24_comparison-of-all-audits.md`: where the six audits and the reconciliation
   agree and disagree, and the measurements on the source project before and after
   adoption (section 6).
3. `2026-12-23_reconciliation-report.md`: clusters K01-K60, which the other files cite.
4. `2026-12-24_working-papers/metrics-adopter.md`, `checks-anatomy.md`,
   `adopter-deviations.md` and the four `inventory-*.md` files, for the numbers and
   their commands.

My answers to the eight decisions of the v3 direction (given 2026-12-24): parallel steps
yes, and your recommendation on each of the other seven. They are on hold until this
reality check is done. The nine changes of the addendum are proposals I have not yet
accepted: <fill in>.

The task of this session: analyse how adopting the guide, together with
`Planning-Workflow`, brought the production repository (`ESP32-GW-multi-sensor`) to
where it is now, and how to fix it. Known starting facts, all measured on `main`
at `4f7384f`: 9 code steps in 38 days after adoption against 18 in 25 days before;
steps about six times larger; agent prompts of 46 to 307 KB; per-step check scripts
of 48 to 271 KB that grow from step to step; producer audits of prompts up to
907 KB; 17 merged PRs that are not code steps for 9 that are; a state file of
69,750 bytes; a decision log of 128,003 bytes. Operator time was never recorded.
Per-step check scripts total 20,295 lines for 8,681 changed code lines; 7 of 15 recorded
stops were a wrong check with correct code; 74 of the 117 decision-log rows since adoption
are process rules. `Planning-Workflow` has not been read by any audit so far; it holds
the tests of the check files and the list of candidates for the guide.

Verify before you state anything, mark what you could not check, do not invent,
and ask me when in doubt.
