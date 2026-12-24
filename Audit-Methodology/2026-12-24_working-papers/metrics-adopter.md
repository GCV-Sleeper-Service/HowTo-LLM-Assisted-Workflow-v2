# metrics:adopter - measurements on ESP32-GW-multi-sensor

Scope: numbers only. No causal claims. Measured on `/home/user/ESP32-GW-multi-sensor`, `main` = `4f7384f` (2026-12-21 20:08 -0800). Working tree clean before and after (`git status --short` empty). One `git fetch --deepen=600 origin main` was run as the task allowed; history is now complete (576 commits reachable from `main`, `git rev-parse --is-shallow-repository` = false). PR data from `gh api` REST (`pulls?state=all`, `issues?state=all`), saved in the scratch folder `/tmp/claude-0/s/983388445139/scratchpad/wf/metrics-adopter/`.

Conventions used below:
- "bytes" = git blob size (`git cat-file -s <rev>:<path>` or `git ls-tree -r -l`). KiB = bytes/1024, KB = bytes/1000.
- "lines +/-" = `git show --numstat -M` (rename detection on, so file moves are not counted as additions).
- "code paths" = `firmware/core/`, `dashboard/core/`, `dashboard/components/`, `src/`, `scripts/` (as the task defines them). Generated files (`dashboard/dashboard.h`, `dashboard.html`, `dashboard.js`, `sensor_history_multi.h`) are outside these paths and are not counted as code.
- Merge times are GitHub `merged_at` in UTC. The operator's commits are in -0700 (spring) and -0800 (autumn).

---

## A. Check of numeric claims

### A1. Carbon-1, PF-1 "Longitudinal outcome" (Carbon-1 lines 46-49)

| # | Claim | Measured | Verdict |
|---|---|---|---|
| 1 | `CURRENT-STATE.md` 7,943 bytes at `b64cd77` | 7,943 bytes, 130 lines (`git cat-file -s b64cd77:CURRENT-STATE.md`) | matches |
| 2 | `CURRENT-STATE.md` 69,750 bytes at `4f7384f` | 69,750 bytes, 277 lines, 11,076 words | matches |
| 3 | "~17.5 K tokens" | 69,750 / 4 = 17,438. This is a bytes/4 estimate. No tokenizer was run by me. | bytes match; token figure unverifiable (assumes 4 bytes per token) |
| 4 | `Docs/decisions/decision-log.md` 128,003 bytes "(~32 K tokens)" | 128,003 bytes, 170 lines. 128,003 / 4 = 32,001. | bytes match; token figure is the same bytes/4 estimate |
| 5 | "blew past their budgets by 8x-10x" | State file: 69,750 / 7,943 = 8.78. Decision log against the guide's "~3 K tokens" (03-state-and-continuity.md:16) at 4 bytes per token (12,000 bytes): 10.7. Against its own size at `b64cd77` (5,290 bytes, 53 lines): 24.2. | matches for the state file; about 10.7 for the decision log under the 4 bytes/token assumption |
| 6 | "single prompts reached 267-300 KB (v7.7.2.2, v7.7.3.1)" | `prompts/phase7/v7.7.3.1-agent-prompt-gpt-codex.md` 273,141 bytes = 266.7 KiB. `prompts/phase7/v7.7.2.2-agent-prompt-gpt-codex.md` 306,737 bytes = 299.5 KiB. | matches (unit is KiB; in decimal KB the range is 273-307) |
| 7 | "single consolidated audits reached 442-886 KB" | `prompts/phase7/v7.7.2.2-audit.md` 452,111 bytes = 441.5 KiB. `prompts/phase7/v7.7.1.4-audit.md` 907,185 bytes = 885.9 KiB. (`v7.7.1.3-audit.md` is 458,136 bytes.) These files are titled "Audit file - ... the producer audit of the bundle" (first line of `v7.7.1.4-audit.md`). The files named `*-consolidated-audit-and-lessons.md` for the same steps are 8,225 to 26,570 bytes. | sizes match (KiB); the label "consolidated audit" does not match the file kind |
| 8 | "`prompts/` + `Docs/` to 16.9 MB on disk" | Sum of blob sizes: prompts 12,133,157 bytes (427 files) + Docs 3,800,582 bytes (183 files) = 15,933,739 bytes = 15.93 MB = 15.20 MiB. `du -sck prompts Docs` (4 KiB blocks, includes directories) = 16,928 KiB. | matches only as `du` block usage (16,928 K). File content is 15.9 MB. |
| 9 | "587 KB of primary firmware + dashboard source code" | Reproduces exactly for one file set: `firmware/core/*.h` (9 files, 389,914 bytes) + `dashboard/dashboard.js` (197,306 bytes) = 587,220 bytes = 587.2 KB (decimal) = 573.5 KiB. `dashboard/dashboard.js` is listed as a generated bundle in the adopter's `AGENTS.md`. Other file sets: `firmware/core` + `dashboard/core` + `dashboard/components` = 648,886 bytes (45 files); adding `src` and `scripts` = 1,054,226 bytes (78 files). | matches for that file set; unit differs from rows 6-8 (decimal KB here, KiB there) |
| 10 | "`b64cd77` (May 2026)" and "`4f7384f` (Dec 2026, three months after v2.3.1 was published)" | `b64cd77` = 2026-05-10. `4f7384f` = 2026-12-21. Guide `CHANGELOG.md:3` says "v2.3.1 - 2026-09"; guide HEAD `450c446` is dated 2026-09-24. 88 days between those two dates. | matches |

Extra measurement (not in the claim): the adopter adopted the guide in `8062726` on 2026-11-14. At that commit `CURRENT-STATE.md` was 8,129 bytes and the decision log 6,876 bytes (55 lines). So the growth from 8 KB to 69.7 KB happened between 2026-11-14 and 2026-12-21 (see table A3), not gradually since May.

### A2. Claude-2 (`01-pitfalls-and-reasoning-shackles.md`), section 8

| Row | Claim | Measured | Verdict |
|---|---|---|---|
| 1 | State file 7,943 bytes at `b64cd77`; 69,750 bytes now; 8.8 times larger | 7,943; 69,750; ratio 8.78 | matches |
| 2 | Decision log 170 lines, 128,003 bytes; median line 431 characters, longest 9,732 | 170 lines, 128,003 bytes. Line lengths: median 433.5 characters (434 bytes); the lower of the two middle values is 431. Longest line 9,731 characters = 9,732 bytes. 149 lines start with `\|`. | matches (median differs by 3 depending on method; "9,732" is bytes) |
| 3 | Last five agent prompts 115,699 to 306,737 bytes; each step has a `checks.sh` of 119,340 to 270,945 bytes | Prompts v7.7.2.1 115,699; v7.7.2.2 306,737; v7.7.2.3 158,519; v7.7.3.1 273,141; v7.7.3.2 167,100. `checks.sh`: 119,340; 199,934; 219,680; 252,642; 270,945. | matches |
| 4 | `development-process-guide.md` 399 lines, `planner-start-here.md` 134 | `Docs/development-process-guide.md` 399 lines (39,428 bytes); `Docs/planner-start-here.md` 134 lines (13,537 bytes) | matches |
| 4b | "I did not establish which one the project treats as the contract." | A file named `prompts/producer-contract.md` exists at `4f7384f`: 94 lines, 28,970 bytes (about 308 bytes per line), added in `d7740b5` (2026-11-21, PR #241). I did not read it to establish its role. | additional measurement |
| 5 | Rule ids L1 to L11 in `scripts/lint-prompts.sh` | `grep -oE '\bL[0-9]+\b'` finds exactly L1 to L11 (427 lines, 18,743 bytes) | matches |

Note on row 3: guide `07-pitfalls.md:16` reads "Prompts over ~20 KB with fenced source blocks". The condition "with fenced source blocks" is part of the guide's signal. Counted fence lines (`grep -c '^ *```'`) in the last five agent prompts: 50, 92, 74, 76, 58.

### A3. Timeline of the two state files (bytes at each commit)

Command: `git cat-file -s <h>:CURRENT-STATE.md`, `git cat-file -s <h>:Docs/decisions/decision-log.md`, `git show <h>:Docs/decisions/decision-log.md | wc -l`.

| Commit | Date | Event | CURRENT-STATE.md | decision-log.md | log lines |
|---|---|---|---|---|---|
| ed3f77b | 2026-05-08 | v7.7.1.1 (#226) | 7,878 | 5,290 | 53 |
| b64cd77 | 2026-05-10 | last commit before adoption | 7,943 | 5,290 | 53 |
| 8062726 | 2026-11-14 | adoption (#234) | 8,129 | 6,876 | 55 |
| 92d1260 | 2026-11-22 | last setup PR before first step (#245) | 25,390 | 39,226 | 90 |
| a33a5cc | 2026-11-23 | v7.7.1.2 | 27,277 | 43,240 | 91 |
| aa77d9e | 2026-11-27 | v7.7.1.3 | 30,410 | 55,177 | 94 |
| c96d16b | 2026-12-05 | v7.7.1.4 | 32,847 | 64,910 | 95 |
| a17ea31 | 2026-12-08 | v7.7.1.5 | 32,840 | 67,272 | 102 |
| c7fc568 | 2026-12-11 | v7.7.2.1 | 38,914 | 80,649 | 129 |
| cdaac28 | 2026-12-14 | v7.7.2.2 | 46,736 | 91,816 | 138 |
| 3f57bc8 | 2026-12-14 | v7.7.2.3 | 50,219 | 97,591 | 144 |
| 238f4bd | 2026-12-17 | v7.7.3.1 | 54,403 | 111,299 | 157 |
| c4c1502 | 2026-12-20 | v7.7.3.2 | 68,650 | 124,652 | 168 |
| 4f7384f | 2026-12-21 | R16b (#321) | 69,750 | 128,003 | 170 |

---

## B. Cadence and PR mix

### B1. Period from adoption (`8062726`, PR #234, merged 2026-11-14T10:13:47Z) to `4f7384f` (PR #321, merged 2026-12-22T04:08:26Z)

Length: 37.75 days. First-parent commits on `main` in `8062726^..4f7384f`: 26. Every one is a single-parent squash commit that carries a PR number. `gh api pulls?state=all` returns the same 26 merged PRs with base `main`, plus one PR closed without merge (#238 "test: CI fast path (do not merge)"). No direct commit to `main` in the period. Issue numbers 234 to 321: 27 PRs and 61 issues (40 open, 21 closed at the time of the query).

Code steps merged (title starts with a version; each touches `firmware/core`, `dashboard/`, `src/`, `VERSION`):

| # | Version | PR | Created (UTC) | Merged (UTC) | PR open, days | Days since previous code-step merge |
|---|---|---|---|---|---|---|
| 1 | v7.7.1.2 | #246 | 2026-11-22T22:16:59Z | 2026-11-24T02:19:30Z | 1.17 | 9.67 (since the adoption merge) |
| 2 | v7.7.1.3 | #247 | 2026-11-25T19:30:02Z | 2026-11-27T21:20:47Z | 2.08 | 3.79 |
| 3 | v7.7.1.4 | #249 | 2026-12-04T01:58:49Z | 2026-12-05T09:14:59Z | 1.30 | 7.50 |
| 4 | v7.7.1.5 | #251 | 2026-12-08T20:15:01Z | 2026-12-08T22:28:21Z | 0.09 | 3.55 |
| 5 | v7.7.2.1 | #256 | 2026-12-11T07:14:29Z | 2026-12-11T16:25:39Z | 0.38 | 2.75 |
| 6 | v7.7.2.2 | #261 | 2026-12-13T09:56:04Z | 2026-12-14T10:55:54Z | 1.04 | 2.77 |
| 7 | v7.7.2.3 | #262 | 2026-12-14T21:04:38Z | 2026-12-15T07:56:29Z | 0.45 | 0.88 |
| 8 | v7.7.3.1 | #272 | 2026-12-16T20:56:21Z | 2026-12-17T09:17:10Z | 0.51 | 2.06 |
| 9 | v7.7.3.2 | #319 | 2026-12-20T09:25:42Z | 2026-12-21T07:46:48Z | 0.93 | 3.94 |

Gaps between consecutive code-step merges (8 gaps, steps 1 to 9): mean 3.40 days, median 3.16, min 0.88, max 7.50. First to last code-step merge: 27.23 days. Adoption merge to last code-step merge: 36.90 days. Computed the way the guide computes its figure (calendar days divided by steps): 36.90 / 9 = 4.1 days per step counted from adoption; 27.23 / 9 = 3.0 counted from the first step's merge. PR open-to-merge: mean 0.88 days, median 0.93, max 2.08.

Classification of the 26 merged PRs by changed paths (`git show --numstat --no-renames`):

| Class | Count | PRs |
|---|---|---|
| Code step (versioned; firmware/core, dashboard, src, VERSION) | 9 | #246 #247 #249 #251 #256 #261 #262 #272 #319 |
| Scripts-only fix, no version, no firmware (7 files under `scripts/`: `sensor_manifest_lib.py`, `history_backup.py`, `change_sensor_number.py`, `provision.sh`, `preflight.sh`, `render_sensor_config.py`, `bump-version.sh`; 4 test files) | 1 | #321 |
| Tooling (CI workflows, prompt lint, scope gate, review runner, their tests) | 3 | #237 #239 #240 |
| Prompt, planning or documentation only | 13 | #234 #235 #236 #241 #243 #244 #245 #252 #253 #255 #257 #267 #297 |

Borderline cases, stated so the reader can reclassify:
- #237 also changes `scripts/generate-header.sh`, `scripts/preflight.sh`, `scripts/stress-test-httpd-stack.sh` and regenerates `dashboard/dashboard.h` (+2,453/-2,455). On a strict reading of the path rule it is a code PR. I kept it as tooling (its title says tooling; no `firmware/core` or dashboard source change).
- Three "documentation only" PRs touch one small non-document file each: #234 `.github/workflows/ci.yml` (+1/-10), #235 `.gitignore` (+2), #253 `secrets/secrets-example.yaml` (+4/-1). Five touch `.gemini/styleguide.md` or `.github/*.md` (markdown).

Ratios of non-code-step PRs to code-step PRs:
- Versioned code steps only: 17 : 9 = 1.89.
- Counting #321 as a code step (path rule): 16 : 10 = 1.60.
- Strictest path rule (also #237 as code): 15 : 11 = 1.36.

### B2. Pre-adoption comparison stretch

The guide gives no dates for its cadence figure. `README.md:64` says "one merged step per ~1.4 calendar days" and `01-before-you-start.md:43` says "over 25 days of runtime-firmware work, one merged step per 1.4 calendar days". The window 2026-04-13 to 2026-05-08 comes from the task text. The history does allow the comparison.

Window used: commits on `main` with committer date 2026-04-13 00:00 to 2026-05-08 23:59 in -0700 (`git log --first-parent --since=2026-04-13T00:00:00-07:00 --until=2026-05-09T00:00:00-07:00 main`).

Versioned code steps merged in the window: 18 (PRs #176 #177 #178 #179 #180 #181 #182 #183 #184 #191 #192 #193 #195 #200 #201 #202 #225 #226; v7.6.7.0 through v7.7.1.1). First merge 2026-04-14T06:22:53Z, last 2026-05-09T05:09:42Z: 24.95 days. 25 / 18 = 1.39 days per step, which reproduces the guide's "~1.4".

Gaps between consecutive code-step merges (17 gaps): mean 1.47 days, median 0.40, min 0.07, max 14.68 (between #195 on 2026-04-21 and #200 on 2026-05-05). Without that one gap the other 16 gaps sum to 10.27 days. PR open-to-merge: mean 0.95 days, median 0.18, max 12.45 (#200).

PR mix in the window is not comparable one to one, because before adoption most prompt and documentation work was pushed straight to `main`:
- 87 first-parent commits on `main` in the window.
- 21 are PR merges: 18 code steps and 3 documentation PRs (#194, #197, #198). PR-only ratio 3 : 18 = 0.17.
- 66 are direct commits: 54 touch only `prompts/`, `Docs/` or `*.md`; 9 touch only other files (`.gitignore`, `.vscode`, `.codex`); 1 touches both; 2 titled as prompt updates also touch one non-document file (`dashboard/dashboard.h`, a board YAML).
- By commits rather than PRs: 69 non-code-step commits to 18 code-step commits = 3.83. After adoption the same figure equals the PR figure (17 : 9 = 1.89), because there are no direct commits.

### B3. Volume, both periods (lines, `git diff --numstat -M` against the first parent, summed over all first-parent commits)

| Measure | Pre window (04-13 to 05-08, 25 days) | Post adoption (`8062726^..4f7384f`, 37.75 days) |
|---|---|---|
| Versioned code steps | 18 | 9 |
| Commits on main / of which PR merges | 87 / 21 | 26 / 26 |
| Code paths, lines added | 2,145 | 7,550 |
| Code paths, lines deleted | 747 | 1,972 |
| Code paths, added + deleted | 2,892 | 9,522 |
| of which firmware/core (+/-) | 890 / 309 | 4,854 / 1,033 |
| of which dashboard/core + components (+/-) | 753 / 295 | 639 / 461 |
| of which scripts (+/-) | 457 / 95 | 2,038 / 459 |
| of which src (+/-) | 45 / 48 | 19 / 19 |
| tests/, lines added | 636 | 5,393 |
| prompts/, lines added | 26,901 | 86,822 |
| Docs/, lines added | 8,293 | 9,213 |
| prompts + Docs added | 35,194 | 96,035 |
| (prompts + Docs added) / (code added + deleted) | 12.2 | 10.1 |
| Code added + deleted per versioned step | 161 | 1,058 (965 if #321 and the three tooling PRs are left out: 8,681 / 9) |
| Code added + deleted per calendar day | 116 | 252 |
| prompts + Docs lines added per versioned step | 1,955 | 10,671 |

Same comparison in net bytes of the tree (`git ls-tree -r -l`, end minus start):

| Path set | Pre: `6caa9d6` to `ed3f77b` | Post: `b64cd77` to `4f7384f` |
|---|---|---|
| prompts/ | 2,555,773 to 3,623,789 (+1,068,016) | 3,974,650 to 12,133,157 (+8,158,507) |
| Docs/ | 2,351,433 to 2,743,457 (+392,024) | 2,897,614 to 3,800,582 (+902,968) |
| code paths | 711,030 to 762,249 (+51,219) | 775,892 to 1,054,226 (+278,334) |
| tests/ | 243,012 to 245,880 (+2,868) | 245,880 to 555,754 (+309,874) |
| (prompts + Docs net bytes) / (code net bytes) | 28.5 | 32.6 |
| prompts + Docs net bytes per versioned step | 81,113 | 1,006,831 |

Caveat on line counts: prompt lines are long and vary (v7.7.2.2 agent prompt: 306,737 bytes in 4,767 lines, 64 bytes per line; v7.7.3.2: 167,100 bytes in 703 lines, 238 bytes per line). Bytes are the steadier unit.

---

## C. Per code step since adoption

### C1. Bundle file sizes in bytes

Paths: `prompts/phase7/v<ver>-agent-prompt-gpt-codex.md`, `v<ver>-checks.sh`, `v<ver>-audit.md`, `v<ver>-review.md`, `v<ver>-PR<n>-consolidated-audit-and-lessons.md`; `prompts/handoff/phase7/session-handoff-v<ver>.md`; `Docs/session-log-<date>-v<ver>.md`. Sizes at `4f7384f`. For the first five columns I also measured the size at each step's own merge commit: identical in every cell, so none of these files changed after its step merged. "-" means no file of that name exists.

| Step | PR | Agent prompt | checks.sh | audit.md | review.md | Consolidated audit | Handoff | Session log | Sum of the 5 bundle files |
|---|---|---|---|---|---|---|---|---|---|
| v7.7.1.0 (pre-adoption, for reference) | #225 | 24,466 | - | - | - | 8,508 | 5,797 | not measured | 32,974 |
| v7.7.1.1 (pre-adoption, for reference) | #226 | 32,902 | - | - | - | 16,022 | 11,954 | not measured | 48,924 |
| v7.7.1.2 | #246 | 46,260 | 48,523 | - | 12,025 | 23,592 | 4,833 | 17,228 | 130,400 |
| v7.7.1.3 | #247 | 92,132 | 97,734 | 458,136 | 20,550 | 26,211 | 7,963 | 29,620 | 694,763 |
| v7.7.1.4 | #249 | 244,187 | 119,007 | 907,185 | 25,377 | 26,570 | 13,219 | 34,182 | 1,322,326 |
| v7.7.1.5 | #251 | 46,773 | 90,762 | - | 18,997 | 8,563 | 6,316 | 4,394 | 165,095 |
| v7.7.2.1 | #256 | 115,699 | 119,340 | 167,173 | 21,263 | 22,624 | 8,174 | 12,985 | 446,099 |
| v7.7.2.2 | #261 | 306,737 | 199,934 | 452,111 | 32,680 | 18,532 | 19,023 | 26,651 | 1,009,994 |
| v7.7.2.3 | #262 | 158,519 | 219,680 | 164,998 | 27,355 | 17,399 | 11,835 | 26,100 | 587,951 |
| v7.7.3.1 | #272 | 273,141 | 252,642 | 13,924 | 40,687 | 8,225 | 22,228 | 11,848 | 588,619 |
| v7.7.3.2 | #319 | 167,100 | 270,945 | 13,416 | 42,677 | 14,458 | 17,002 | 36,436 | 508,596 |

Line counts of the agent prompts and check files (`wc -l`), with fence lines in the prompt:

| Step | Prompt lines | Prompt fence lines | checks.sh lines |
|---|---|---|---|
| v7.7.1.0 | 575 | 36 | - |
| v7.7.1.1 | 812 | 36 | - |
| v7.7.1.2 | 509 | 42 | 804 |
| v7.7.1.3 | 913 | 48 | 1,461 |
| v7.7.1.4 | 3,084 | 82 | 1,699 |
| v7.7.1.5 | 384 | 36 | 1,384 |
| v7.7.2.1 | 1,256 | 50 | 1,803 |
| v7.7.2.2 | 4,767 | 92 | 2,785 |
| v7.7.2.3 | 1,875 | 74 | 3,045 |
| v7.7.3.1 | 2,944 | 76 | 3,459 |
| v7.7.3.2 | 703 | 58 | 3,855 |

### C2. Code lines of the step's merge commit against prompts/ and Docs/ lines added since the previous step

"Interval" = every PR merged after the previous code step up to and including this step's own merge commit. For v7.7.1.2 the interval starts at the adoption commit `8062726` (the 22 commits of 2026-05-08 to 05-10 between v7.7.1.1 and adoption are left out; they add 5,900 prompt lines and 2,443 Docs lines).

| Step | Code + / - (all code paths) | firmware/core + / - | dashboard core+components + / - | scripts + / - | tests + | Other PRs in interval | prompts/ lines added in interval (other PRs + own PR) | Docs/ lines added in interval (other + own) | (prompts + Docs added) / (code + and -) |
|---|---|---|---|---|---|---|---|---|---|
| v7.7.1.2 | 301 / 6 | 223 / 2 | 1 / 1 | 75 / 1 | 15 | 10 (#234 to #245) | 17,268 (16,805 + 463) | 2,967 (2,647 + 320) | 65.9 |
| v7.7.1.3 | 318 / 9 | 312 / 4 | 1 / 1 | 2 / 1 | 16 | 0 | 6,247 (0 + 6,247) | 620 | 21.0 |
| v7.7.1.4 | 764 / 28 | 760 / 24 | 1 / 1 | 1 / 1 | 15 | 0 | 11,898 (0 + 11,898) | 724 | 15.9 |
| v7.7.1.5 | 27 / 13 | 2 / 2 | 1 / 1 | 22 / 8 | 15 | 0 | 2,189 (0 + 2,189) | 320 | 62.7 |
| v7.7.2.1 | 360 / 140 | 349 / 130 | 1 / 1 | 8 / 7 | 15 | 3 (#252 #253 #255) | 9,522 (7,262 + 2,260) | 1,200 (673 + 527) | 21.4 |
| v7.7.2.2 | 2,019 / 134 | 2,014 / 128 | 1 / 1 | 2 / 3 | 15 | 1 (#257) | 13,154 (1,729 + 11,425) | 906 (250 + 656) | 6.5 |
| v7.7.2.3 | 658 / 93 | 378 / 63 | 94 / 21 | 184 / 7 | 133 | 0 | 6,873 (0 + 6,873) | 519 | 9.8 |
| v7.7.3.1 | 1,757 / 1,429 | 744 / 662 | 339 / 400 | 672 / 365 | 1,046 | 1 (#267) | 9,169 (8,514 + 655) | 677 (530 + 147) | 3.1 |
| v7.7.3.2 | 550 / 75 | 72 / 18 | 200 / 34 | 276 / 21 | 2,718 | 1 (#297) | 8,133 (2,890 + 5,243) | 1,110 (298 + 812) | 14.8 |
| after the last step: #321 | 189 / 36 (scripts only) | 0 | 0 | 189 / 36 | 491 | 0 | 2,369 | 170 | 11.3 |

Checks on the table: the last two columns' numerators sum to 96,035 (the period total in B3). Code added + deleted over the 9 steps = 8,681; with #321 = 8,906; with the three tooling PRs (616 lines under `scripts/`) = 9,522.

Every code step's merge commit also rewrites generated dashboard files (`dashboard/dashboard.h`, `dashboard.html`, `dashboard.js`, `sensor_history_multi.h`): between +228/-7 (v7.7.1.2) and +4,174/-2,288 (v7.7.2.2) lines. These are not in the code columns.

---

## Limits

- Sizes and counts only. I did not read prompt, audit or state-file content, except the first line of two files to tell the two kinds of audit file apart, and file lists of commits to classify them.
- Token figures in the audits are bytes/4 estimates. I ran no tokenizer.
- Line counts depend on rename detection (`-M`, git default 50 percent). With `--no-renames`, PR #236 alone shows +14,024/-13,243 in `Docs/` (an archive move); with `-M` the whole 10-PR setup stretch adds 2,647 Docs lines.
- The classification in B1 is mine. The borderline PRs are listed so it can be redone.
- The pre-adoption window dates are taken from the task text, not from the guide. The guide states only "25 days" and "1.4".
- `du` figures depend on the file system's block size (4 KiB here).

## Commands

```
# history
git -C /home/user/ESP32-GW-multi-sensor fetch --deepen=600 origin main      # run once
git log --first-parent --format='%h|%cI|%s' 8062726^..4f7384f

# A
git cat-file -s b64cd77:CURRENT-STATE.md ; git cat-file -s 4f7384f:CURRENT-STATE.md
git show 4f7384f:Docs/decisions/decision-log.md | wc -lc      # plus a python line-length median
git ls-tree -r -l 4f7384f -- prompts | awk '{print $4"\t"$5}' | sort -k1,1nr | head -60
git ls-tree -r -l 4f7384f -- prompts Docs | awk '{s+=$4;n++} END{print n,s}'
du -sck prompts Docs
git ls-tree -r -l 4f7384f -- firmware/core dashboard/core dashboard/components ...   # candidate sets for "587 KB"
git show 4f7384f:Docs/development-process-guide.md | wc -lc ; same for Docs/planner-start-here.md, prompts/producer-contract.md
git show 4f7384f:scripts/lint-prompts.sh | grep -oE '\bL[0-9]+\b' | sort -V | uniq -c

# B
gh api 'repos/GCV-Sleeper-Service/ESP32-GW-multi-sensor/pulls?state=all&per_page=100&page=N' \
   --jq '.[] | [.number,.state,.created_at,.merged_at,.closed_at,.base.ref,.user.login,.title] | @tsv'     # N = 1..3
gh api 'repos/GCV-Sleeper-Service/ESP32-GW-multi-sensor/issues?state=all&per_page=100&page=N&sort=created&direction=desc' ...
git show --numstat --format= --no-renames <h>            # per-commit path classification
git log --first-parent --since=2026-04-13T00:00:00-07:00 --until=2026-05-09T00:00:00-07:00 main
git diff --numstat -M <first-parent> <h>                 # summed per period (scratch: period.py, classify2.py)

# C
git cat-file -s <rev>:prompts/phase7/v<ver>-{agent-prompt-gpt-codex.md,checks.sh,audit.md,review.md,PR<n>-consolidated-audit-and-lessons.md}
git show --numstat --format= -M <merge commit>           # scratch: steps.py
```

Scratch scripts and raw outputs: `/tmp/claude-0/s/983388445139/scratchpad/wf/metrics-adopter/` (`classify.py`, `classify2.py`, `steps.py`, `period.py`, `pulls.tsv`, `issues.tsv`, `pre.txt`, `stepfiles.txt`).
