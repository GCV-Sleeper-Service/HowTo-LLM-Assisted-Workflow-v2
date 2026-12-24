# Check-script anatomy: the per-step `checks.sh` files of ESP32-GW-multi-sensor

Date: 2026-12-24. Read-only work. ADOPTER = `/home/user/ESP32-GW-multi-sensor` at `4f7384f` (working tree clean, `git status --short` empty). GUIDE = `/home/user/HowTo-LLM-Assisted-Workflow-v2` at `450c446`. Paths below are relative to ADOPTER unless they start with GUIDE.

Scope: numbers and quotes. Where a classification is mine, it says so and gives the rule. I did not read `/home/user/Planning-Workflow` or any other branch. I did not run any check file.

Scratch (scripts and raw outputs): `/tmp/claude-0/s/983388445139/scratchpad/wf3/checks/` (`classify.py`, `purpose-map.json`, `reuse.py`, `tests_count.sh`, `out-7.7.1.2.txt`, `out-7.7.2.2.txt`, `out-7.7.3.2.txt`, `reuse-out.txt`, `ratios.txt`, `all9.txt`).

---

## 0. What a check file is, in the files' own words

- `prompts/phase7/v7.7.1.2-checks.sh:2-3`: "v7.7.1.2 check file: every gate and checkpoint of prompts/phase7/v7.7.1.2-agent-prompt-gpt-codex.md, so that the agent types no check (PLAN-031)."
- `prompts/phase7/v7.7.1.2-checks.sh:5`: "Written 2026-11-22 by the planning session for R5b (PLAN-044), corrected the same day for PLAN-045; do not edit it."
- `prompts/phase7/v7.7.1.2-checks.sh:12`: "Each block ends with one PASS line, or prints \"⛔ CHECKPOINT FAILED - <block>: <reason>\" and exits 1."
- `prompts/phase7/v7.7.3.2-checks.sh:3-8` lists what the file does besides checking: it "writes the scope list, copies the supplied files and inserts the decision rows, runs the host tests under tests/host/, the script's tests, the mock's grammar test and the browser tests, checks the vendor files of Patch 7 and their recipe, reads the four boards of the step, sends the key counts, the imports of the script and the two deletes of trip173 to the boards named below, holds one stalled event stream on .184 and .173, runs the stress script, writes the fixed lines of CURRENT-STATE.md and of the plan of record, posts the one Codex request (PLAN-078), and writes the inputs of reviews A and B with the staged GitHub data (PLAN-086)."

So the file is one bash program with named blocks (`bash <file> <block> [args]`). It holds checks, and it also holds actions (copy, insert, write document lines, send requests to boards, post one GitHub comment).

All nine files are bash with embedded Python programs in heredocs (14 to 29 `<<'PYEOF'` heredocs per file; command: `grep -oE "<<-? *['\"]?[A-Za-z_]+['\"]?"` per file).

---

## 1. Dissection of three check files (v7.7.1.2, v7.7.2.2, v7.7.3.2)

Method: `classify.py` (full text in the appendix). It gives three views of the same lines. Every line falls in exactly one class in each view; the totals equal `wc -l` and the file size in bytes.

- View 1, line rule: each physical line is classified by what the line itself does. Rules are in the script's header (appendix). Short form: comment or blank; top-level configuration or dispatch; inside a function a line is "behaviour" if it runs a build, a test or a device call directly (`esphome compile|upload|clean`, `bash|python3 scripts/...`, `npx`, `node tests/`, `g++`, `curl`, `python3 -m unittest`) or calls a function of the file that does; "process" if it runs `gh`, `scripts/scope-gate.py` or `scripts/lint-prompts.sh` or calls a function that does; "text shape" if it holds `fail` or a text tool (`grep`, `sha256sum`, `cmp`, `diff`, `git diff|show|...`, `test`, `[ ]`); else plumbing. A Python heredoc is "behaviour" if the program holds `urllib.request`, `http.client` or `socket.`; "process" if it runs `gh`; else "text".
- View 2, function reach: every line of a function takes the reach of the whole function (does it, or anything it calls, reach a build, test or device call).
- View 3, purpose group: each block gets one of six purpose groups from a hand-made map (`purpose-map.json`, in the appendix; my reading of each block's own header comment); helper functions follow the blocks that call them.

Limits of the method, stated once:
1. View 1 undercounts behaviour: a line such as `[ "$code" = "200" ] || fail ...` that judges a board's answer fetched on the line before counts as "text shape", because the line itself only compares strings. View 2 overcounts behaviour: a block that calls one build command counts whole. The true share of lines that serve a behaviour check lies between the two. View 3 is the most readable but rests on my map.
2. "Text shape" in view 1 is "text processing", not only "grep of product source": it includes the Python programs that compare board exports, parse the PR body and write document lines.
3. "Self-test" finds only what the file names so (`neg_check`). The tests of the check files themselves are not in ADOPTER (see 1.4).
4. Function calls through a variable (`map=cs_map`) or inside a message string are not detected; 3 helpers of v7.7.3.2 show as "called by no block" for that reason (`cs_map`, `pl_map`, `rowids`; 73 lines).

### 1.1 View 1 (line rule): lines and bytes per class

v7.7.1.2 (804 lines, 48,523 bytes):

| class | lines | % lines | bytes | % bytes |
|---|---|---|---|---|
| comments and blank lines | 42 | 5.2 | 2004 | 4.1 |
| - shell comment or blank (A) | 39 | 4.9 | 1687 | 3.5 |
| - python comment or blank (PA) | 3 | 0.4 | 317 | 0.7 |
| helpers and plumbing | 201 | 25.0 | 7287 | 15.0 |
| - top-level configuration (B1) | 27 | 3.4 | 1169 | 2.4 |
| - dispatch (B2) | 14 | 1.7 | 578 | 1.2 |
| - function plumbing (B3) | 160 | 19.9 | 5540 | 11.4 |
| assertions on text shape | 470 | 58.5 | 34315 | 70.7 |
| - shell text-shape line (C) | 192 | 23.9 | 19747 | 40.7 |
| - python program, text only (PT) | 278 | 34.6 | 14568 | 30.0 |
| assertions on behaviour | 32 | 4.0 | 1686 | 3.5 |
| - shell behaviour line (D) | 16 | 2.0 | 843 | 1.7 |
| - python program with HTTP/TCP to a board (PD) | 16 | 2.0 | 843 | 1.7 |
| self-tests of checks | 0 | 0.0 | 0 | 0.0 |
| fixtures or expected text | 46 | 5.7 | 2059 | 4.2 |
| - non-python heredoc body (F1) | 38 | 4.7 | 1202 | 2.5 |
| - expected SHA-256 line (F2) | 8 | 1.0 | 857 | 1.8 |
| other: GitHub and process | 13 | 1.6 | 1172 | 2.4 |
| - shell GitHub/process line (G) | 13 | 1.6 | 1172 | 2.4 |
| - python program that runs gh (PG) | 0 | 0.0 | 0 | 0.0 |
| total | 804 | 100.0 | 48523 | 100.0 |

v7.7.2.2 (2,785 lines, 199,934 bytes):

| class | lines | % lines | bytes | % bytes |
|---|---|---|---|---|
| comments and blank lines | 176 | 6.3 | 15343 | 7.7 |
| - shell comment or blank (A) | 108 | 3.9 | 8745 | 4.4 |
| - python comment or blank (PA) | 68 | 2.4 | 6598 | 3.3 |
| helpers and plumbing | 579 | 20.8 | 26019 | 13.0 |
| - top-level configuration (B1) | 55 | 2.0 | 3779 | 1.9 |
| - dispatch (B2) | 27 | 1.0 | 1158 | 0.6 |
| - function plumbing (B3) | 497 | 17.8 | 21082 | 10.5 |
| assertions on text shape | 1581 | 56.8 | 126833 | 63.4 |
| - shell text-shape line (C) | 416 | 14.9 | 46076 | 23.0 |
| - python program, text only (PT) | 1165 | 41.8 | 80757 | 40.4 |
| assertions on behaviour | 194 | 7.0 | 13889 | 6.9 |
| - shell behaviour line (D) | 62 | 2.2 | 6274 | 3.1 |
| - python program with HTTP/TCP to a board (PD) | 132 | 4.7 | 7615 | 3.8 |
| self-tests of checks | 0 | 0.0 | 0 | 0.0 |
| fixtures or expected text | 44 | 1.6 | 1785 | 0.9 |
| - non-python heredoc body (F1) | 38 | 1.4 | 1151 | 0.6 |
| - expected SHA-256 line (F2) | 6 | 0.2 | 634 | 0.3 |
| other: GitHub and process | 211 | 7.6 | 16065 | 8.0 |
| - shell GitHub/process line (G) | 28 | 1.0 | 2265 | 1.1 |
| - python program that runs gh (PG) | 183 | 6.6 | 13800 | 6.9 |
| total | 2785 | 100.0 | 199934 | 100.0 |

v7.7.3.2 (3,855 lines, 270,945 bytes):

| class | lines | % lines | bytes | % bytes |
|---|---|---|---|---|
| comments and blank lines | 253 | 6.6 | 21882 | 8.1 |
| - shell comment or blank (A) | 189 | 4.9 | 17096 | 6.3 |
| - python comment or blank (PA) | 64 | 1.7 | 4786 | 1.8 |
| helpers and plumbing | 973 | 25.2 | 48705 | 18.0 |
| - top-level configuration (B1) | 123 | 3.2 | 11569 | 4.3 |
| - dispatch (B2) | 35 | 0.9 | 1390 | 0.5 |
| - function plumbing (B3) | 815 | 21.1 | 35746 | 13.2 |
| assertions on text shape | 1682 | 43.6 | 138183 | 51.0 |
| - shell text-shape line (C) | 592 | 15.4 | 67503 | 24.9 |
| - python program, text only (PT) | 1090 | 28.3 | 70680 | 26.1 |
| assertions on behaviour | 464 | 12.0 | 28271 | 10.4 |
| - shell behaviour line (D) | 120 | 3.1 | 10319 | 3.8 |
| - python program with HTTP/TCP to a board (PD) | 344 | 8.9 | 17952 | 6.6 |
| self-tests of checks | 25 | 0.6 | 2460 | 0.9 |
| fixtures or expected text | 242 | 6.3 | 14866 | 5.5 |
| - non-python heredoc body (F1) | 210 | 5.4 | 11562 | 4.3 |
| - expected SHA-256 line (F2) | 32 | 0.8 | 3304 | 1.2 |
| other: GitHub and process | 216 | 5.6 | 16578 | 6.1 |
| - shell GitHub/process line (G) | 33 | 0.9 | 2778 | 1.0 |
| - python program that runs gh (PG) | 183 | 4.7 | 13800 | 5.1 |
| total | 3855 | 100.0 | 270945 | 100.0 |

### 1.2 View 2 (function reach)

| class | v7.7.1.2 lines (%) | v7.7.1.2 bytes (%) | v7.7.2.2 lines (%) | v7.7.2.2 bytes (%) | v7.7.3.2 lines (%) | v7.7.3.2 bytes (%) |
|---|---|---|---|---|---|---|
| top level (configuration, dispatch, comments between functions) | 88 (10.9) | 4291 (8.8) | 174 (6.2) | 11850 (5.9) | 348 (9.0) | 30094 (11.1) |
| function reads or writes text only | 259 (32.2) | 13333 (27.5) | 1140 (40.9) | 77950 (39.0) | 1275 (33.1) | 78979 (29.1) |
| function reaches a build, test or device call | 242 (30.1) | 16546 (34.1) | 724 (26.0) | 55006 (27.5) | 1453 (37.7) | 103618 (38.2) |
| function reaches GitHub or process tools only | 215 (26.7) | 14353 (29.6) | 747 (26.8) | 55128 (27.6) | 779 (20.2) | 58254 (21.5) |

### 1.3 View 3 (purpose group of the block; helpers follow their callers)

v7.7.1.2:

| group | blocks | lines | % lines | bytes | % bytes | shell fail sites |
|---|---|---|---|---|---|---|
| setup: preconditions, scope list, supplied files, inserts | 4 | 155 | 19.3 | 9236 | 19.0 | 56 |
| product source text (grep, hash or compare of source files) | 3 | 96 | 11.9 | 6871 | 14.2 | 24 |
| build, version, host tests, browser tests, image size | 2 | 54 | 6.7 | 3625 | 7.5 | 15 |
| boards (HTTP reads, exports, imports, waits) | 2 | 62 | 7.7 | 4193 | 8.6 | 16 |
| documents: state file, plan of record, session log, record, lessons | 1 | 52 | 6.5 | 4113 | 8.5 | 19 |
| PR and review process: pre-PR gate, screens, review rounds, PR body | 3 | 196 | 24.4 | 11656 | 24.0 | 22 |
| helpers called from blocks of more than one group | - | 101 | 12.6 | 4538 | 9.4 | 4 |
| top level: configuration, dispatch, comments between functions | - | 88 | 10.9 | 4291 | 8.8 | 0 |
shared helpers: assembly_ok, cnt, contains, fail, fence, first, line_of, new_paths, por_ok, removed_ok, scope_list, sha, supplied
uncalled helpers:

v7.7.2.2:

| group | blocks | lines | % lines | bytes | % bytes | shell fail sites |
|---|---|---|---|---|---|---|
| setup: preconditions, scope list, supplied files, inserts | 4 | 132 | 4.7 | 6724 | 3.4 | 41 |
| product source text (grep, hash or compare of source files) | 2 | 27 | 1.0 | 2288 | 1.1 | 7 |
| build, version, host tests, browser tests, image size | 4 | 89 | 3.2 | 7827 | 3.9 | 41 |
| boards (HTTP reads, exports, imports, waits) | 5 | 957 | 34.4 | 69583 | 34.8 | 138 |
| documents: state file, plan of record, session log, record, lessons | 3 | 73 | 2.6 | 6224 | 3.1 | 25 |
| PR and review process: pre-PR gate, screens, review rounds, PR body | 8 | 839 | 30.1 | 60954 | 30.5 | 68 |
| helpers called from blocks of more than one group | - | 494 | 17.7 | 34484 | 17.2 | 11 |
| top level: configuration, dispatch, comments between functions | - | 174 | 6.2 | 11850 | 5.9 | 0 |
shared helpers: bumped, cs_run, defines, docs_D, docs_py, edits, edits_py, ev_time, fail, fence, fw_id, h4_cut_py, host_build, keep, new_paths, por_run, same_as_prod, scope_list, secrets_py, sha, share
uncalled helpers:

v7.7.3.2:

| group | blocks | lines | % lines | bytes | % bytes | shell fail sites |
|---|---|---|---|---|---|---|
| setup: preconditions, scope list, supplied files, inserts | 3 | 264 | 6.8 | 15976 | 5.9 | 45 |
| product source text (grep, hash or compare of source files) | 3 | 408 | 10.6 | 28651 | 10.6 | 33 |
| build, version, host tests, browser tests, image size | 6 | 185 | 4.8 | 15821 | 5.8 | 64 |
| boards (HTTP reads, exports, imports, waits) | 11 | 1241 | 32.2 | 84575 | 31.2 | 155 |
| documents: state file, plan of record, session log, record, lessons | 4 | 94 | 2.4 | 6944 | 2.6 | 30 |
| PR and review process: pre-PR gate, screens, review rounds, PR body | 9 | 911 | 23.6 | 66901 | 24.7 | 79 |
| helpers called from blocks of more than one group | - | 331 | 8.6 | 18985 | 7.0 | 13 |
| helpers that no block calls | - | 73 | 1.9 | 2998 | 1.1 | 0 |
| top level: configuration, dispatch, comments between functions | - | 348 | 9.0 | 30094 | 11.1 | 0 |
shared helpers: copied_ok, copy_sha, defines, docs_py, docs_run, fail, fence, fw_head_id, fw_id, fw_inputs, fwid, keep, kept_id, kept_section, lesson_check, new_paths, operator_line, rows_want, same_as_prod, scope_list, secrets_py, session_log, sha, share, slots, thousands, verify
uncalled helpers: cs_map, pl_map, rowids

Reading of view 3, numbers only: in v7.7.3.2, blocks whose purpose is the product's source text, builds and tests together hold 593 lines (15.4 %: 408 + 185); blocks that talk to the boards hold 1,241 lines (32.2 %); blocks for the PR and review process hold 911 lines (23.6 %); setup and documents hold 358 lines (9.3 %: 264 + 94); shared helpers, uncalled helpers and top level hold 752 lines (19.5 %). In v7.7.2.2 the PR and review process group is 839 lines (30.1 %) and the board group 957 lines (34.4 %).

### 1.4 Counts of checks

| | v7.7.1.2 | v7.7.2.2 | v7.7.3.2 |
|---|---|---|---|
| Block names in the dispatch `case "$NAME"` (what the agent or operator can call) | 15 | 26 | 34 |
| Functions in the file (blocks `b_*` + helpers) | 29 (15 + 14) | 70 (26 + 44) | 120 (36 + 84) |
| Shell `fail "..."` call sites (each is one distinct stop condition with its own message) | 157 | 332 | 420 |
| Embedded Python programs (`PYEOF` heredocs) | 14 | 23 | 29 |
| `sys.exit(` in the embedded Python (includes success exits; with a message or tuple argument) | 25 (11) | 175 (83) | 131 (45) |
| Other heredocs (scope list, anchor tables, expected text) | 1 | 1 | 4 |
| Lines classed as self-test inside the file | 0 | 0 | 25 (`neg_check`, 19 negative runs of `scripts/patch-esphome-httpd-stack.sh --check` on broken copies; `v7.7.3.2-checks.sh:586-611`, `:659-669`) |

All nine files, view 1 summary (same script, no map):

| step | lines | comments+blank | plumbing | text shape | behaviour | self-test | fixtures | GitHub/process | blocks | fail sites | py heredocs |
|---|---|---|---|---|---|---|---|---|---|---|---|
| v7.7.1.2 | 804 | 42 (5.2%) | 201 (25.0%) | 470 (58.5%) | 32 (4.0%) | 0 (0.0%) | 46 (5.7%) | 13 (1.6%) | 15 | 157 | 14 |
| v7.7.1.3 | 1461 | 68 (4.7%) | 286 (19.6%) | 841 (57.6%) | 50 (3.4%) | 0 (0.0%) | 57 (3.9%) | 159 (10.9%) | 19 | 214 | 19 |
| v7.7.1.4 | 1699 | 75 (4.4%) | 380 (22.4%) | 837 (49.3%) | 192 (11.3%) | 0 (0.0%) | 47 (2.8%) | 168 (9.9%) | 19 | 233 | 22 |
| v7.7.1.5 | 1384 | 65 (4.7%) | 291 (21.0%) | 698 (50.4%) | 112 (8.1%) | 0 (0.0%) | 48 (3.5%) | 170 (12.3%) | 18 | 171 | 20 |
| v7.7.2.1 | 1803 | 77 (4.3%) | 318 (17.6%) | 1106 (61.3%) | 85 (4.7%) | 0 (0.0%) | 40 (2.2%) | 177 (9.8%) | 20 | 197 | 26 |
| v7.7.2.2 | 2785 | 176 (6.3%) | 579 (20.8%) | 1581 (56.8%) | 194 (7.0%) | 0 (0.0%) | 44 (1.6%) | 211 (7.6%) | 26 | 332 | 23 |
| v7.7.2.3 | 3045 | 175 (5.7%) | 597 (19.6%) | 1626 (53.4%) | 267 (8.8%) | 0 (0.0%) | 169 (5.6%) | 211 (6.9%) | 25 | 354 | 24 |
| v7.7.3.1 | 3459 | 199 (5.8%) | 756 (21.9%) | 1777 (51.4%) | 242 (7.0%) | 0 (0.0%) | 274 (7.9%) | 211 (6.1%) | 29 | 378 | 28 |
| v7.7.3.2 | 3855 | 253 (6.6%) | 973 (25.2%) | 1682 (43.6%) | 464 (12.0%) | 25 (0.6%) | 242 (6.3%) | 216 (5.6%) | 34 | 420 | 29 |

Note on v7.7.3.1: its one non-Python, non-`EOF` heredoc is 78 lines of C++ (`<<'CPPEOF'`, from line 1140), which the rule counts under "fixtures".

Self-tests of the check file itself are reported by the adopter's audit files but are not in ADOPTER:
- `prompts/phase7/v7.7.3.2-audit.md:13`: "The check file's blocks against a fake board (`steps/R16/fakeboard16.py`) and a staged checkout, with a negative test for each gate, the three gate gaps of #298 among them, and with broken variants of the blocks: the board blocks, `BLOCK TESTS PASS 287 of 287`, and 33 broken variants of them, each killed after a control run of the unchanged block; ... the other blocks, `CODE BLOCK TESTS PASS 231 of 231`, 124 of them negative cases, and 13 broken variants of them".
- `prompts/phase7/v7.7.3.1-audit.md:18`: "The block tests: 342 (256 before)."; `:22`: "Block tests 354".
- `git ls-files | grep -iE 'fakeboard|block-?tests'` in ADOPTER returns nothing. `prompts/phase7/v7.7.3.2-audit.md:7` places the specification in "`steps/R16/spec.md` of the planning repository". The size of that test harness is therefore not established here.

So for v7.7.3.2 the adopter's own record gives 518 tests of the check file's blocks (287 + 231) plus 46 broken variants (33 + 13), for a check file with 34 block names and 420 shell stop conditions.

### 1.5 Per-block table (lines, bytes, shell stop conditions)

"reach" is view 2. Columns A+PA to G+PG are view 1 line classes (comment or blank; plumbing; text; behaviour; self-test; fixture; process).

v7.7.1.2:

| block | lines | bytes | fail sites | reach | A+PA | B3 | C+PT | D+PD | E | F1 | G+PG |
|---|---|---|---|---|---|---|---|---|---|---|---|
| sec2 | 46 | 4357 | 33 | process | 0 | 7 | 38 | 0 | 0 | 0 | 1 |
| scope | 47 | 1683 | 3 | text | 0 | 6 | 3 | 0 | 0 | 38 | 0 |
| copy | 25 | 1346 | 7 | text | 0 | 13 | 12 | 0 | 0 | 0 | 0 |
| insert | 37 | 1850 | 13 | text | 0 | 10 | 27 | 0 | 0 | 0 | 0 |
| A | 21 | 1907 | 12 | behaviour | 0 | 5 | 15 | 1 | 0 | 0 | 0 |
| B | 26 | 1833 | 7 | behaviour | 0 | 14 | 11 | 1 | 0 | 0 | 0 |
| C | 49 | 3131 | 5 | behaviour | 0 | 3 | 44 | 2 | 0 | 0 | 0 |
| D | 24 | 2025 | 12 | behaviour | 0 | 7 | 15 | 2 | 0 | 0 | 0 |
| measure | 30 | 1600 | 3 | behaviour | 0 | 9 | 20 | 1 | 0 | 0 | 0 |
| dev | 29 | 2142 | 10 | behaviour | 0 | 13 | 14 | 2 | 0 | 0 | 0 |
| wroom24 | 14 | 1032 | 6 | behaviour | 0 | 7 | 6 | 1 | 0 | 0 | 0 |
| E | 52 | 4113 | 19 | text | 0 | 9 | 43 | 0 | 0 | 0 | 0 |
| prepr | 27 | 1660 | 11 | behaviour | 0 | 7 | 12 | 5 | 0 | 0 | 3 |
| inline | 84 | 4616 | 5 | process | 3 | 12 | 65 | 0 | 0 | 0 | 4 |
| body | 85 | 5380 | 6 | process | 0 | 5 | 75 | 0 | 0 | 0 | 5 |

blocks: 596 lines, 38675 bytes; helpers: 120 lines, 5557 bytes; top level: 88 lines, 4291 bytes

v7.7.2.2:

| block | lines | bytes | fail sites | reach | A+PA | B3 | C+PT | D+PD | E | F1 | G+PG |
|---|---|---|---|---|---|---|---|---|---|---|---|
| sec2 | 41 | 3012 | 24 | process | 1 | 13 | 26 | 0 | 0 | 0 | 1 |
| scope | 47 | 1632 | 3 | text | 0 | 6 | 3 | 0 | 0 | 38 | 0 |
| copy | 27 | 1338 | 9 | text | 0 | 13 | 14 | 0 | 0 | 0 | 0 |
| insert | 6 | 272 | 2 | text | 0 | 4 | 2 | 0 | 0 | 0 | 0 |
| host | 7 | 226 | 0 | behaviour | 0 | 5 | 1 | 1 | 0 | 0 | 0 |
| A | 8 | 501 | 2 | behaviour | 0 | 4 | 2 | 2 | 0 | 0 | 0 |
| B | 19 | 1787 | 5 | behaviour | 2 | 7 | 8 | 2 | 0 | 0 | 0 |
| state | 6 | 357 | 2 | text | 0 | 4 | 2 | 0 | 0 | 0 | 0 |
| plan | 7 | 425 | 3 | text | 0 | 4 | 3 | 0 | 0 | 0 | 0 |
| image | 26 | 2306 | 11 | text | 1 | 10 | 15 | 0 | 0 | 0 | 0 |
| C | 18 | 1442 | 9 | behaviour | 0 | 7 | 7 | 4 | 0 | 0 | 0 |
| dev | 146 | 11754 | 49 | behaviour | 0 | 71 | 61 | 14 | 0 | 0 | 0 |
| cycle | 75 | 5569 | 19 | behaviour | 0 | 21 | 48 | 6 | 0 | 0 | 0 |
| rollback | 108 | 9177 | 41 | behaviour | 6 | 44 | 46 | 12 | 0 | 0 | 0 |
| c6day | 29 | 2938 | 10 | behaviour | 0 | 17 | 10 | 2 | 0 | 0 | 0 |
| proxy | 48 | 2619 | 4 | behaviour | 2 | 6 | 38 | 2 | 0 | 0 | 0 |
| screen | 30 | 1702 | 5 | text | 0 | 10 | 20 | 0 | 0 | 0 | 0 |
| D | 60 | 5442 | 20 | text | 1 | 16 | 43 | 0 | 0 | 0 | 0 |
| prepr | 28 | 2184 | 12 | behaviour | 1 | 8 | 14 | 2 | 0 | 0 | 3 |
| gate | 38 | 3853 | 21 | behaviour | 0 | 13 | 17 | 8 | 0 | 0 | 0 |
| inline | 82 | 4515 | 5 | process | 3 | 12 | 63 | 0 | 0 | 0 | 4 |
| codexask | 65 | 5723 | 10 | process | 1 | 9 | 50 | 0 | 0 | 0 | 5 |
| codex | 91 | 6435 | 7 | process | 3 | 9 | 74 | 0 | 0 | 0 | 5 |
| body | 216 | 17161 | 14 | process | 3 | 14 | 192 | 0 | 0 | 0 | 7 |
| reviewa | 10 | 553 | 3 | process | 1 | 5 | 3 | 0 | 0 | 0 | 1 |
| reviewb | 114 | 8057 | 5 | process | 3 | 10 | 8 | 0 | 0 | 0 | 93 |

blocks: 1352 lines, 100980 bytes; helpers: 1259 lines, 87104 bytes; top level: 174 lines, 11850 bytes

v7.7.3.2:

| block | lines | bytes | fail sites | reach | A+PA | B3 | C+PT | D+PD | E | F1 | G+PG |
|---|---|---|---|---|---|---|---|---|---|---|---|
| copy | 33 | 1846 | 13 | text | 0 | 14 | 19 | 0 | 0 | 0 | 0 |
| host | 24 | 2163 | 7 | behaviour | 0 | 10 | 12 | 2 | 0 | 0 | 0 |
| format | 75 | 5312 | 5 | text | 4 | 6 | 65 | 0 | 0 | 0 | 0 |
| A | 16 | 1202 | 5 | behaviour | 0 | 10 | 4 | 2 | 0 | 0 | 0 |
| patch | 152 | 11292 | 17 | behaviour | 4 | 29 | 107 | 2 | 10 | 0 | 0 |
| B | 40 | 3319 | 9 | behaviour | 4 | 19 | 13 | 4 | 0 | 0 | 0 |
| py | 13 | 960 | 2 | behaviour | 0 | 5 | 6 | 2 | 0 | 0 | 0 |
| C | 24 | 1790 | 9 | behaviour | 0 | 13 | 9 | 2 | 0 | 0 | 0 |
| state | 10 | 827 | 5 | text | 0 | 5 | 5 | 0 | 0 | 0 | 0 |
| plan | 9 | 628 | 4 | text | 0 | 5 | 4 | 0 | 0 | 0 | 0 |
| sec2 | 48 | 3791 | 27 | behaviour | 0 | 17 | 27 | 3 | 0 | 0 | 1 |
| scope | 80 | 2918 | 4 | text | 0 | 6 | 4 | 0 | 0 | 70 | 0 |
| D | 62 | 4877 | 18 | behaviour | 0 | 21 | 40 | 1 | 0 | 0 | 0 |
| prepr | 27 | 1993 | 11 | behaviour | 1 | 7 | 13 | 3 | 0 | 0 | 3 |
| gate | 45 | 4449 | 24 | behaviour | 0 | 17 | 18 | 10 | 0 | 0 | 0 |
| image | 28 | 2376 | 11 | text | 0 | 13 | 15 | 0 | 0 | 0 | 0 |
| dev | 110 | 10359 | 36 | behaviour | 0 | 46 | 48 | 16 | 0 | 0 | 0 |
| window | 19 | 1350 | 4 | behaviour | 0 | 12 | 6 | 1 | 0 | 0 | 0 |
| live | 24 | 1805 | 7 | behaviour | 0 | 10 | 9 | 5 | 0 | 0 | 0 |
| count | 31 | 2115 | 7 | behaviour | 0 | 13 | 11 | 7 | 0 | 0 | 0 |
| stall | 150 | 6471 | 3 | behaviour | 28 | 8 | 6 | 108 | 0 | 0 | 0 |
| stream | 18 | 1232 | 6 | behaviour | 0 | 8 | 6 | 4 | 0 | 0 | 0 |
| stress | 34 | 3081 | 11 | behaviour | 0 | 14 | 17 | 3 | 0 | 0 | 0 |
| bundle | 49 | 3801 | 9 | behaviour | 0 | 21 | 19 | 9 | 0 | 0 | 0 |
| trip173 | 87 | 7792 | 19 | behaviour | 0 | 40 | 30 | 17 | 0 | 0 | 0 |
| saved | 57 | 4131 | 8 | behaviour | 0 | 34 | 18 | 5 | 0 | 0 | 0 |
| proxy | 59 | 3786 | 7 | behaviour | 2 | 10 | 41 | 6 | 0 | 0 | 0 |
| D298 | 9 | 305 | 1 | text | 0 | 8 | 1 | 0 | 0 | 0 | 0 |
| body298 | 12 | 906 | 5 | process | 0 | 4 | 6 | 0 | 0 | 0 | 2 |
| screen | 30 | 1702 | 5 | text | 0 | 10 | 20 | 0 | 0 | 0 | 0 |
| inline | 82 | 4515 | 5 | process | 3 | 12 | 63 | 0 | 0 | 0 | 4 |
| codexask | 68 | 6214 | 12 | process | 1 | 9 | 53 | 0 | 0 | 0 | 5 |
| codex | 102 | 7623 | 7 | process | 6 | 9 | 82 | 0 | 0 | 0 | 5 |
| body | 237 | 19179 | 16 | process | 3 | 17 | 208 | 0 | 0 | 0 | 9 |
| reviewa | 10 | 553 | 3 | process | 1 | 5 | 3 | 0 | 0 | 0 | 1 |
| reviewb | 114 | 8057 | 5 | process | 3 | 10 | 8 | 0 | 0 | 0 | 93 |

blocks: 1988 lines, 144720 bytes; helpers: 1519 lines, 96131 bytes; top level: 348 lines, 30094 bytes

---

## 2. Ratios for all nine steps

Code lines = lines added plus deleted by the step's merge commit in `firmware/core/`, `dashboard/core/`, `dashboard/components/`, `src/`, `scripts/` (the definition of `AUDITS/2026-12-24_working-papers/metrics-adopter.md`, section C2; generated files excluded). I recomputed them with `git show --numstat --format= -M <merge commit>` and got the same numbers for all nine steps. Sizes: `wc -lc`.

| step | code lines + | code lines - | code + and - | checks.sh lines | checks lines / code lines | checks.sh bytes | checks bytes / code line | prompt bytes | prompt bytes / code line | prompt lines | checks lines new vs previous file | new checks lines / code lines | tests/ lines added in the step |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v7.7.1.2 | 301 | 6 | 307 | 804 | 2.62 | 48523 | 158 | 46260 | 151 | 509 | 784 (first file, non-blank) | 2.55 | 15 |
| v7.7.1.3 | 318 | 9 | 327 | 1461 | 4.47 | 97734 | 299 | 92132 | 282 | 913 | 953 | 2.91 | 16 |
| v7.7.1.4 | 764 | 28 | 792 | 1699 | 2.15 | 119007 | 150 | 244187 | 308 | 3084 | 761 | 0.96 | 15 |
| v7.7.1.5 | 27 | 13 | 40 | 1384 | 34.60 | 90762 | 2269 | 46773 | 1169 | 384 | 643 | 16.07 | 15 |
| v7.7.2.1 | 360 | 140 | 500 | 1803 | 3.61 | 119340 | 239 | 115699 | 231 | 1256 | 896 | 1.79 | 15 |
| v7.7.2.2 | 2019 | 134 | 2153 | 2785 | 1.29 | 199934 | 93 | 306737 | 142 | 4767 | 1615 | 0.75 | 15 |
| v7.7.2.3 | 658 | 93 | 751 | 3045 | 4.05 | 219680 | 293 | 158519 | 211 | 1875 | 1379 | 1.84 | 133 |
| v7.7.3.1 | 1757 | 1429 | 3186 | 3459 | 1.09 | 252642 | 79 | 273141 | 86 | 2944 | 1681 | 0.53 | 1046 |
| v7.7.3.2 | 550 | 75 | 625 | 3855 | 6.17 | 270945 | 434 | 167100 | 267 | 703 | 1989 | 3.18 | 2718 |
| all nine | 6754 | 1927 | 8681 | 20295 | 2.34 | 1418567 | 163 | 1450548 | 167 | - | 10701 | 1.23 | 3988 |

Summary lines printed by the script:

- ratio checks lines / code lines: min 1.09 max 34.60 median 3.61; steps with ratio > 1: 9 of 9
- prompt bytes per code line: min 86 max 1169 median 231
- checks lines / code lines added only: 2.67, 4.59, 2.22, 51.26, 5.01, 1.38, 4.63, 1.97, 7.01

Sensitivity to the denominator. The "code paths" leave out `firmware/local_components/` and `tests/`. With code paths + `firmware/local_components/` + `tests/` (added + deleted, same `--numstat`):

| Step | code paths | local_components +/- | tests +/- | wider total | checks.sh lines / wider total |
|---|---|---|---|---|---|
| v7.7.1.2 | 307 | 0 / 0 | 15 / 15 | 337 | 2.39 |
| v7.7.1.3 | 327 | 0 / 0 | 16 / 16 | 359 | 4.07 |
| v7.7.1.4 | 792 | 0 / 0 | 15 / 15 | 822 | 2.07 |
| v7.7.1.5 | 40 | 0 / 0 | 15 / 15 | 70 | 19.77 |
| v7.7.2.1 | 500 | 0 / 0 | 15 / 15 | 530 | 3.40 |
| v7.7.2.2 | 2,153 | 0 / 0 | 15 / 15 | 2,183 | 1.28 |
| v7.7.2.3 | 751 | 80 / 1 | 133 / 15 | 980 | 3.11 |
| v7.7.3.1 | 3,186 | 58 / 23 | 1,046 / 18 | 4,331 | 0.80 |
| v7.7.3.2 | 625 | 91 / 8 | 2,718 / 52 | 3,494 | 1.10 |

Facts that follow from the tables:
- With the task's denominator, the check file has more lines than the step changed code lines in 9 of 9 steps: ratio 1.09 to 34.60, median 3.61; over all nine steps 20,295 check lines to 8,681 code lines (2.34).
- Counting only the lines of each check file that are new against the previous step's file (section 3), the nine steps wrote 10,701 new check lines for 8,681 code lines (1.23). In 6 of 9 steps the new check lines alone exceed the code lines.
- Agent prompt: 86 to 1,169 bytes of prompt per changed code line, median 231; over all nine 1,450,548 bytes to 8,681 lines (167).
- The agent prompts of six steps also carry a host test as fenced C++ that the check file extracts and builds in a temporary folder: H1 404 lines (v7.7.1.3), H2 1,773 (v7.7.1.4), H3 799 (v7.7.2.1), H4 2,008 (v7.7.2.2), H5 1,246 (v7.7.2.3), H6 2,172 plus H6CUT 60 (v7.7.3.1). Sum 8,462 lines. (Script in the scratch session: it finds the line `Supplied text H<n> — ` or `**Supplied test H4**` and counts the lines of the next fence; e.g. `prompts/phase7/v7.7.3.1-agent-prompt-gpt-codex.md:335`, `prompts/phase7/v7.7.2.2-agent-prompt-gpt-codex.md:2149`; the build is at `prompts/phase7/v7.7.2.2-checks.sh:484-486`.)

Extra measurement, not asked: the per-step files are 9 of 23 tracked check files. `git ls-files | grep -E 'checks\.sh$'` lists 14 more under `prompts/handoff/phase7/` for documentation, tooling and script PRs: 298 to 2,087 lines each, 13,153 lines and 1,048,929 bytes together. All 23: 33,448 lines, 2,467,496 bytes. The check file of PR #321 (`prompts/handoff/phase7/script-fixes-2026-12-21-checks.sh`, 1,610 lines) belongs to a PR that changed 189 + 36 code lines (metrics-adopter.md C2): 7.2 check lines per code line.

---

## 3. Reuse between steps, and life after the merge

Method: `reuse.py` (appendix). "Exact carried" = non-blank lines of the file that also occur in the previous step's file, counted as a multiset. "New" = non-blank lines minus carried. `diff` columns are the `>` and `<` lines of a plain `diff previous current`. Version strings are normalised in a second pass (`7.7.x.y`, `v77xy`); it changes the result by at most 8 lines per file.

| file | lines | non-blank | exact carried from previous | % | new vs previous (non-blank minus carried) | carried after version normalisation | % | diff '>' lines | diff '<' lines | in any earlier file (set) | % | bytes of carried lines | % of bytes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v7.7.1.2-checks.sh | 804 | 784 | - | - | - | - | - | - | - | - | - | - | - |
| v7.7.1.3-checks.sh | 1461 | 1438 | 485 | 33.7 | 953 | 487 | 33.9 | 978 | 321 | 525 | 36.5 | 23369 | 23.9 |
| v7.7.1.4-checks.sh | 1699 | 1676 | 915 | 54.6 | 761 | 917 | 54.7 | 780 | 542 | 994 | 59.3 | 51583 | 43.4 |
| v7.7.1.5-checks.sh | 1384 | 1365 | 722 | 52.9 | 643 | 724 | 53.0 | 733 | 1048 | 745 | 54.6 | 41127 | 45.3 |
| v7.7.2.1-checks.sh | 1803 | 1780 | 884 | 49.7 | 896 | 889 | 49.9 | 972 | 553 | 987 | 55.4 | 51430 | 43.1 |
| v7.7.2.2-checks.sh | 2785 | 2749 | 1134 | 41.3 | 1615 | 1137 | 41.4 | 1674 | 692 | 1288 | 46.9 | 66217 | 33.1 |
| v7.7.2.3-checks.sh | 3045 | 3018 | 1639 | 54.3 | 1379 | 1644 | 54.5 | 1469 | 1209 | 1718 | 56.9 | 101066 | 46.0 |
| v7.7.3.1-checks.sh | 3459 | 3429 | 1748 | 51.0 | 1681 | 1756 | 51.2 | 1733 | 1319 | 1841 | 53.7 | 105317 | 41.7 |
| v7.7.3.2-checks.sh | 3855 | 3799 | 1810 | 47.6 | 1989 | 1811 | 47.7 | 2368 | 1972 | 2010 | 52.9 | 109276 | 40.3 |

Facts:
- From the second file on, 33.7 % to 54.6 % of a check file's non-blank lines are carried unchanged from the previous step's file (by bytes 23.9 % to 46.0 %). The rest, 643 to 1,989 lines per step, is new or changed text.
- Each file is a full copy: every file defines `fail`, `sha`, `fence`, `scope_list`, `new_paths` again (function lists in section 1; `grep -c '^fail() {'` gives 1 in each file). There is no shared library file: `grep -rn 'checks\.sh' scripts .github` returns nothing, and no check file sources another file (`grep -nE '^\s*(source|\.) ' prompts/phase7/v7.7.3.2-checks.sh` returns nothing; see commands).
- Blocks carried with few changes between v7.7.2.2 and v7.7.3.2 (same name, lines in each): `inline` 82 and 82, `screen` 30 and 30, `reviewa` 10 and 10, `reviewb` 114 and 114, `codexask` 65 and 68, `codex` 91 and 102, `body` 216 and 237, `scope` 47 and 80 (section 1.5). These are the PR and review process blocks.

After the merge:
- No workflow and no script refers to a per-step check file: `grep -rn 'checks\.sh' .github scripts tests` returns nothing. The five workflows are `browser-tests.yml`, `ci.yml`, `external-review.yml`, `pr-body-check.yml`, `prompt-lint.yml`. `prompt-lint.yml:35-39` lints files under `prompts/**` as text; it does not execute them.
- The files are mode 100644 (not executable) in git (`git ls-files -s`).
- None of the nine files changed after its step's merge commit (metrics-adopter.md C1: sizes at the merge commit and at `4f7384f` are identical; `git log --follow` shows each file's last commit is its step's merge commit).
- Each file is bound to one base commit and one branch by constants: e.g. `prompts/phase7/v7.7.3.2-checks.sh:27-32` (`SAVE=/root/v7732`, `BRANCH=feature/v7.7.3.2-multi-device-bundle`, `PROD=8826d63`, `VERSION_OLD=7.7.3.1`, `VERSION_WANT=7.7.3.2`) and its block `sec2` requires the branch and the base (`v7.7.1.2-checks.sh:118-122` shows the same pattern for the first file). I did not run a file to confirm that it cannot pass on `main` after the merge; that is a reading of the constants, not a test.
- Other references to the check files are documents: `grep -rl 'checks\.sh'` finds 48 files under `prompts/handoff`, 33 under `prompts/phase7`, 23 under `Docs/operator`, and `prompts/producer-contract.md`, `Docs/plan-of-record.md`, `CURRENT-STATE.md`, two session logs.

---

## 4. Where the requirement comes from

### 4.1 In the adopter

| Rule | Text (exact) | Where | Decision id, date |
|---|---|---|---|
| A check file for every prompt | "From R5 on, the planning session hands over every gate and checkpoint of a prompt as one check file with its SHA-256, and the agent runs that file and types no check (R3c closure, finding 2)" | `Docs/decisions/decision-log.md:73` | PLAN-031, 2026-11-16 |
| Its stated reason | "In PR #236 the agent typed a gate by hand, with wrong dates" | `prompts/handoff/phase7/tooling-2026-11-16.md:143` | PLAN-031 |
| Agent side | "13) Run every gate and checkpoint from the check file that the prompt names, exactly as the prompt says; never type a check by hand" and "Item 13 holds from R5 on (PLAN-031): the planning session hands over every check in one check file with its SHA-256." | `Docs/development-process-guide.md:86`, `:90` | PLAN-031 |
| Bundle content | "A bundle holds: the agent prompt, its check file, the review file, the operator page, the setup block, the supplied files, and for MEDIUM and HIGH the audit file." | `prompts/producer-contract.md:53` (rule 6.1) | PLAN-038, 2026-11-21 (`Docs/decisions/decision-log.md:80`); file added in `d7740b5`, PR #241 |
| Every gate is a block | "Every gate and checkpoint of the prompt is a block of its check file; the agent runs each by name and never types a check (PLAN-031). Each assertion comes from a sentence of the prompt; a check of a fenced text takes that text from the prompt by a tool; the check file holds no rule that the prompt does not state." | `prompts/producer-contract.md:77` (rule 8.1) | PLAN-031, PLAN-038 |
| Precondition and message | "A check stops when its precondition fails, and its failure message names the value that it tests." | `prompts/producer-contract.md:78` (rule 8.2) | PLAN-038 |
| The check file copies and inserts | "It is in the bundle with its SHA-256 in the gate record, and the check file copies it (`copy`) after a hash check; the agent never retypes it." | `prompts/producer-contract.md:57` (rule 6.5) | PLAN-038 (`Docs/decisions/decision-log.md:80`: "a long text ... reaches the agent as a supplied file with its SHA-256, copied by the check file") |
| Rehearsal | "Rehearsal: the producer applies the whole PR on a fresh worktree of `origin/main` exactly as the prompt writes it, runs every block of the check file, the real `scripts/lint-prompts.sh` and the real `scripts/preflight.sh`." | `prompts/producer-contract.md:87` (rule 9.1) | PLAN-038 |
| Negative tests of every gate | "Negative tests: each gate and checkpoint stops when its condition is broken. Every test of behaviour fails with no implementation and with one that refuses everything; a test that only reads the source is named so in the test file; each defect that an audit found, put back into the reference one at a time, makes a test fail." | `prompts/producer-contract.md:88` (rule 9.2) | first sentence present since `d7740b5` (2026-11-21, `git log -S`); PLAN-038 |
| Review rule for gates | "Gates, P1: a check or gate of a prompt or a check file that passes when its condition fails, such as a missing `fail` or `exit`, a precondition that is not tested, or a pattern that can never match. Safe path: the check prints `⛔ CHECKPOINT FAILED` and exits non-zero on the failed condition, and a negative test shows that it stops." | `AGENTS.md:162` | PLAN-073, 2026-12-10 (`Docs/decisions/decision-log.md:116`); commit `231cd31`, PR #255 |
| Review round through the check file | "The coding agent posts the request through the block of its check file that builds the fixed text (PLAN-078)" | `Docs/development-process-guide.md:129` | PLAN-078, 2026-12-11 (`decision-log.md:121`) |
| Negative tests run again at a gate fix | "one internal round on blind inputs, the rehearsal and the negative tests run again" | `Docs/decisions/decision-log.md:125` | PLAN-082, 2026-12-11 |

Decision rows that name the check file (`grep` on `Docs/decisions/decision-log.md`): PLAN-031 (2026-11-16), PLAN-038 and PLAN-042 (2026-11-21), PLAN-044 and PLAN-045 (2026-11-22), PLAN-046 (2026-11-24), PLAN-049 (2026-11-27), PLAN-078 (2026-12-11), PLAN-096 (2026-12-14). Adoption of the guide was 2026-11-14 (`8062726`); the check-file rule is two days younger and the negative-test rule seven days younger.

### 4.2 In the guide

- Per-step check file: no. `grep -rnEi 'check file|checks\.sh|check script'` over GUIDE's `*.md` finds nothing. The guide's bundle is three files: `GUIDE/04-writing-prompts.md:9-13`, "## 4.1 The bundle: three files per step/PR", "1. **Agent prompt**", "2. **Setup-and-review prompt**", "3. **Session handoff**". Checkpoints are written in the prompt: `GUIDE/templates/agent-prompt.template.md:84-87` shows one line, `test "$(grep -c '<symbol>' <file>)" -eq <n> || { echo "CHECKPOINT A FAILED"; exit 1; }`.
- Executable checks: yes, as a preference. `GUIDE/04-writing-prompts.md:66`: "Prefer the executable form where you can. `# Expected: 3` is a comment, and a comment cannot fail - it is just an information; `test \"$(grep -c 'authFetch' dashboard/core/history.js)\" -eq 3 || exit 1` can fail." And `GUIDE/00-minimum-workflow.md:9`: "**Write executable acceptance criteria.** Commands with expected outputs that can be measured: a build or a test with pass or fail outcome, a grep count."
- Negative test of each check: no. `grep -rnEi 'negative test|mutant|mutation|broken variant'` over GUIDE finds nothing. The nearest statements: `GUIDE/05-keeping-the-producer-honest.md:29`, failure class F-7, "\"The gate ran\" mistaken for \"the gate enforced\" | A check whose failure changes nothing instead of stopping"; and, for lint rules only, `GUIDE/templates/lint-rules-starter.md:32`: "Keep pass/fail fixtures per rule under `tests/lint-prompts/`; a rule without a failing fixture is untested."
- The guide does say what a checkpoint is for: `GUIDE/04-writing-prompts.md:64`: "a checkpoint is an assumption or safety gate - it tests whether the reality matches what the prompt assumed. A test the agent wrote or ran inside a task group is different."
- The guide has a cap in words, not in numbers: `GUIDE/05-keeping-the-producer-honest.md:9`: "a measure/cap on how much verification a step may cost"; `:46`: "Compile before dispatch. ... One compile replaces the declaration-order reading that every auditor would otherwise have to do."; and the freeze rule, `GUIDE/05-keeping-the-producer-honest.md:62` (section 5.5): "There is a point where one more methodology document costs more than it gives. You are there when a phase is held up by process rather than by code."

So the form (one check file per step, every gate a block, a negative test for every gate, rehearsal of every block) is the adopter's own rule set (PLAN-031, PLAN-038, PLAN-073). The guide asks for executable checkpoints in the prompt and names the failure class the adopter's rule answers (F-7); it does not ask for a check file or for negative tests of checks.

---

## 5. Defects: in the code, or in the checks

Sources: the nine session logs `Docs/session-log-2026-11-22-v7.7.1.2.md` to `Docs/session-log-2026-12-20-v7.7.3.2.md`, the nine `prompts/phase7/v<ver>-PR<n>-consolidated-audit-and-lessons.md` (section 2 and the metric rows of section 4), and the two small producer audit files `v7.7.3.1-audit.md` and `v7.7.3.2-audit.md`. The classes are mine: P = defect or question about product code (firmware, dashboard, scripts) or the agent's edit of it; K = defect in a check, a gate value, the prompt, or a supplied fixed text or supplied test (the code was right); O = other (documents, PR record, environment, a bot, a device result without an established cause).

### 5.1 Stops and failed gates during execution (15 events)

| # | Step | Event | Source | Class |
|---|---|---|---|---|
| 1 | v7.7.1.2 | `dev` stopped: "⛔ CHECKPOINT FAILED - dev: the higher free_heap, 43864 B, is more than 2,048 B below 52,080 B (CURRENT-STATE.md, v7.7.1.1 C3 value): STOP and report". The log classes it "One checkpoint stop on a stale baseline; one bundle defect reaching execution, zero agent errors". | `Docs/session-log-2026-11-22-v7.7.1.2.md:90`, `:161`; `v7.7.1.2-PR246-consolidated-audit-and-lessons.md:42`, `:81` | K (stale value in a gate) |
| 2 | v7.7.1.3 | Push rejected: a bot commit `2d247a8` had advanced the branch after an operator comment; reverted on operator decision. | `Docs/session-log-2026-11-25-v7.7.1.3.md:296-298` | O (bot) |
| 3 | v7.7.1.3 | "⛔ CHECKPOINT FAILED - F: 7.1 CURRENT-STATE.md line 3: '_Last verified: <date> ...' naming v7.7.1.3": the agent's date wording in a document did not start with the required prefix. | `Docs/session-log-2026-11-25-v7.7.1.3.md:316-319` | O (document wording against a format check) |
| 4 | v7.7.1.4 | "⛔ CHECKPOINT FAILED - wroom24: min_free_heap of .170 is 880 B, below the floor of 1,024 B (PLAN-046): STOP and report". The record: "1 device acceptance failure: .170's 880 B heap-floor stop; no firmware root cause established." | `Docs/session-log-2026-12-03-v7.7.1.4.md:394`; `v7.7.1.4-PR249-consolidated-audit-and-lessons.md:77` | O (device result, cause not established) |
| 5 | v7.7.1.5 | "Checkpoint B caught an extra final newline introduced by the edit tool in `scripts/device-test-v7.6.0.1.sh`." | `Docs/session-log-2026-12-08-v7.7.1.5.md:7` | P (the agent's edit of a script) |
| 6 | v7.7.2.1 | Stop before the production uploads: "The original gate kept the aggregator working-tree fingerprint `5c7aca19d000`. Checkpoint D expects the satellite head fingerprint `6e7698616124`". Amendment 1 amended the gate. | `Docs/session-log-2026-12-10-v7.7.2.1.md:126-127`; `v7.7.2.1-PR256-consolidated-audit-and-lessons.md:116` | K (two blocks of the check file disagreed) |
| 7 | v7.7.2.2 | "The original block returned `codex WAIT` twice. The operator supplied a checksum-verified planning tool to validate the requested-head receipt". | `Docs/session-log-2026-12-13-v7.7.2.2.md:272`; `v7.7.2.2-PR261-consolidated-audit-and-lessons.md:47` | K (a block could not pass on a correct state) |
| 8 | v7.7.2.3 | Stop before §2: the prompt's order of task creation and reply conflicted with `AGENTS.md` Rule 40. "The stop is right (high confidence). ... A producer defect". | `prompts/phase7/v7.7.2.3-audit.md:1390-1391` | K (prompt) |
| 9 | v7.7.2.3 | "The first H5 run reported `H5: the delete waits for the main loop without end`. ... The first implementation waited in 100 ms increments for a callback that had already claimed the work." | `Docs/session-log-2026-12-14-v7.7.2.3.md:19` | P (caught by the supplied host test) |
| 10 | v7.7.2.3 | "The first Amendment 1 Checkpoint D run rejected the capitalized word “Stress” in the last-verified line. The check expects lowercase “stress”." | `Docs/session-log-2026-12-14-v7.7.2.3.md:261` | O (document wording against a format check) |
| 11 | v7.7.3.1 | "Checkpoint H initially failed on the whole-history pending RAM clear because the cycle did not report every device as busy." One repair; "the rerun passed all 291 checks." | `Docs/session-log-2026-12-16-v7.7.3.1.md:48` | P (caught by the supplied host test) |
| 12 | v7.7.3.1 | "The sandbox denied the Playwright listener on loopback during preflight" | `Docs/session-log-2026-12-16-v7.7.3.1.md:49` | O (environment) |
| 13 | v7.7.3.1 | "the `.189` count gate stopped because its completion timestamp of 1797459654 was earlier than its request-clock reading of 1797459712. ... Correction 1 (#273) replaced the float-derived clock reference with host UTC bounds in the prompt and check file. Firmware remained `0c90e546acbb`." The record: "The clock read through a float caused a false stop at the .189 key count (#273)." | `Docs/session-log-2026-12-16-v7.7.3.1.md:50`; `v7.7.3.1-PR272-consolidated-audit-and-lessons.md:55` | K (false stop of a check) |
| 14 | v7.7.3.2 | "The §7 count discrepancy stopped work after the browser gate." The prompt said 34 browser tests per project; 42 passed. Amendment A1. | `Docs/session-log-2026-12-20-v7.7.3.2.md:9-11`; `v7.7.3.2-PR319-consolidated-audit-and-lessons.md:35`, `:96` | K (prompt) |
| 15 | v7.7.3.2 | The `3sensor` CI job failed in both runs on "the supplied backup round-trip assertion"; "Operator Amendment A2 (2026-12-20) authorized replacing the supplied spec and the check file's hash entry." | `Docs/session-log-2026-12-20-v7.7.3.2.md:305-307`; `v7.7.3.2-PR319-consolidated-audit-and-lessons.md:36`, `:96` | K (supplied test) |

Count: K 7 (events 1, 6, 7, 8, 13, 14, 15), P 3 (events 5, 9, 11), O 5 (events 2, 3, 4, 10, 12). Not counted as stops: the hourly-cycle waits (`Docs/session-log-2026-12-13-v7.7.2.2.md:255-257`: "No gate failure or recovery occurred") and the agent's own command repairs (`Docs/session-log-2026-11-22-v7.7.1.2.md:165-166`, `Docs/session-log-2026-12-03-v7.7.1.4.md:18`).

The check file or prompt was changed after dispatch in 5 of 9 steps: v7.7.1.4 ("Amended prompt SHA-256 ...; check file: cd1c05e0...", `Docs/session-log-2026-12-03-v7.7.1.4.md:386`; this amendment followed event 4, a device result, not a check defect), v7.7.2.1 (event 6), v7.7.2.3 (event 8; `v7.7.2.3-audit.md:1393`: "H5, its mutants, the check file, the setup file ... follow"), v7.7.3.1 (event 13; "Correction 1 changed the prompt and check file", `v7.7.3.1-PR272-...md:56`), v7.7.3.2 (event 15; "Amended check file SHA-256 `eef93f0d...`", which is the SHA-256 of the committed file, checked with `sha256sum`).

The adopter's own metric "Defects that escaped the prompt gates into agent execution" (section 4 of each consolidated audit), verbatim values: v7.7.1.2 "1: stale May C3 heap baseline" (`:81`); v7.7.1.3 "0 demonstrated prompt-contract defects" (`:96`); v7.7.1.4 "0 confirmed bundle defects" (`:76`); v7.7.1.5 "1 (closing delimiter is visually ambiguous in the supplied management password example)" (`:55`); v7.7.2.1 "1, the original aggregator image fingerprint recorded a board-specific generated header" (`:116`); v7.7.2.2 "Four confirmed firmware defects through Review B. The record also tracks live 503 and version-evidence gaps and three fixed-text discrepancies." (`:78`); v7.7.2.3 "5. The first dispatch's Rule 40 ordering, the amended fixed state row, the stress script's line-break handling, the decision-log row count, and the key-count iterator lifetime." (`:69`); v7.7.3.1 "1. The clock read through a float caused a false stop at the .189 key count (#273)." (`:55`); v7.7.3.2 "2 (MEDIUM: the browser count of §7 said 34, not 42, amendment A1; MEDIUM: the supplied backup spec read tests/fixtures/ while the mock served FIXTURE_SET's folder, amendment A2)" (`:96`).

The adopter's metric "Checkpoint saves" (same tables): 1, "1 workflow stop and 1 supplied-block failure", 0, 1, 1, 0, 1, 1, 2 for the nine steps in order (`:65`, `:80`, `:62`, `:43`, `:100`, `:62`, `:54`, `:43`, `:82`).

### 5.2 Review findings on the PR (section 2 of the nine consolidated audits)

Counted at the grain of each record (a table row or a named finding; "no findings" rows and questions left out; a finding repeated by a second reviewer counted once where the record merges them). The records differ in grain from step to step, so the counts are approximate; the source lines let the reader recount.

| Step | P: product code | K: check, gate, prompt, supplied fixed text or test | O: PR record, documents, evidence | Source |
|---|---|---|---|---|
| v7.7.1.2 | 3 (GEMINI-1 not warranted, COPILOT-1 fixed, A-L1 fixed) | 1 (GATE-1, the stop of 5.1 #1) | 2 (B-M1, A-L2) | `v7.7.1.2-PR246-...md:36-50` |
| v7.7.1.3 | 3 (G1 not warranted, C1 routed, C2 fixed) | 0 | 6 (A F1 to F3, B L1 to L3) | `v7.7.1.3-PR247-...md:25-57` |
| v7.7.1.4 | 1 (G-M1 not warranted) | 0 | 8 (C1, A-L1, A-L2, A-C1, B-M1, B-L1, B-L2, B-C1) | `v7.7.1.4-PR249-...md:28-44`, `:187-190` |
| v7.7.1.5 | 2 (Gemini suffix declined, A L4 deferred) | 1 (password example in a supplied text) | 6 | `v7.7.1.5-PR251-...md:24-32` |
| v7.7.2.1 | 9 (2 Gemini not warranted; 3 Copilot no change; C F1 routed; A L1 to L3) | 0 | 1 (A C1) | `v7.7.2.1-PR256-...md:27-50` |
| v7.7.2.2 | 4 (delete admission, clock clamp, partial delete, NF-4; all warranted and routed) | 3 (A M2 coverage gap, A L2 and L3 "both bundle mismatches") | 6 (A L1, A L5, NF-1, NF-2, NF-3, NF-5) | `v7.7.2.2-PR261-...md:30-31`, `:45` |
| v7.7.2.3 | 4 (iterator lifetime, High, fixed by Amendment 1; Codex P2; `<atomic>` include; line breaks in the stress script) | 2 (fixed Rule 40 state row; S9's row count in the review file) | 4 | `v7.7.2.3-PR262-...md:26-33` |
| v7.7.3.1 | 11 (inline 7, review A 2, review C 2; 2 of them "incorrect premises") | 3 (the patcher's check and the mock parser, "supplied files"; C low 2, "fixed prompt text") | 3; 1 not identified (A F3) | `v7.7.3.1-PR272-...md:18`, `:22-25`, `:30` |
| v7.7.3.2 | 5 (Copilot import counts; Gemini atomic; A L4 refuted; A L5; C L1 mock decoder) | 4 (§7 count; supplied backup spec; C M2; C L2 patch recipe) | 6 | `v7.7.3.2-PR319-...md:35-56` |
| Sum | 42 | 14 | 42 (+1 not identified) | |

Review findings whose stated subject is a block of the step's `checks.sh`: I found none in the section 2 text of the nine records. `grep -oiE 'check file|block `[a-z0-9]+`'` over those sections finds one "check file" (v7.7.1.3, in the account of event 2) and no block name. The K findings above concern gate values, the prompt, supplied tests and supplied texts. Defects of check-file blocks show up as execution stops (5.1: events 1, 6, 7, 13) and in the audits before dispatch (5.3).

Of the 42 P findings, the records mark at least 9 as not warranted, refuted, withdrawn or an incorrect premise (v7.7.1.2 GEMINI-1; v7.7.1.3 G1; v7.7.1.4 G-M1; v7.7.1.5 Gemini; v7.7.2.1 two Gemini; v7.7.3.1 two; v7.7.3.2 A L4). Of the 42 O findings nearly all are stale or missing lines in the PR body, the consolidated audit, the session log, the changelog or the state file.

### 5.3 Findings before dispatch, for the two steps whose producer audit file is small enough to read whole

v7.7.3.2 (`prompts/phase7/v7.7.3.2-audit.md:16-22`), 26 findings in three rounds:

| Round | Counts as the file gives them | Subject, from the file's own words |
|---|---|---|
| Internal round 1 | "0 CRITICAL, 0 HIGH, 2 MEDIUM, 5 LOW" | "The two MEDIUM findings were in the block `saved`, and each stopped a correct run on a healthy board." The five LOW: blocks `state` and `plan`; item 8.6 with `D`, `codexask` and `body <PR#> final`; issue numbers; backticks; wording of Task Group 4 ("no code change"). |
| External round (GPT Astra) | "0 CRITICAL, 4 HIGH, 2 MEDIUM, 8 LOW" | K1 HIGH block `trip173`; H1 HIGH the firmware id in "each block that reads it"; H2 HIGH `marks_clear`; H3 HIGH "the format gate"; M2 MEDIUM block `bundle`; M3 MEDIUM block `live`. LOW: H4 (panel), M1 (ping probe), M4 and M5 (host tests), M6 (bundle's log and kept lines), L-01 (the script's fake board), L1 and L2 (wording). |
| Internal round 2 | "0 CRITICAL, 0 HIGH, 0 MEDIUM, 5 LOW" | `trip173`; the format gate; item 8.4; the firmware id's check; "one case of the block tests". |

All 8 HIGH and MEDIUM findings of the v7.7.3.2 producer audit concern blocks or gates of the check file; none concerns product code. By my reading of the 18 LOW: 2 concern product reference code (H4, M1), 6 the check file, 4 tests or test doubles, 6 wording of prompt or documents.

v7.7.3.1 (`prompts/phase7/v7.7.3.1-audit.md:16-20`), the external round's findings as the file groups them: "The store (H1, H2, H4, M1, M2, M8, a later copy of an epoch under `room`)"; "The script and the panel (H2, L1 = R4-1, OBS-3.2-4, B12, H5)"; "The check file (K1, H5, H6, H7, M3, M5, M6 and D5, OBS-3.2-2, OBS-3.2-3, and the handler checks of §3.2-1)"; "The override (H3, H8, M4 (a), M7)"; "The documents (L2 = R4-2, L3, OBS-A1)". The check file is the largest group by ids (10 ids plus the handler checks; the store has 6 ids plus one item). The same file records the pre-dispatch gate's two MEDIUM findings, both outside product code: "EV-1 (MEDIUM): an upload across minute 10 stops the save of that hour ... so `dev after` would stop falsely" and "I1 (MEDIUM): agy's deny list had no rule for chains, pipes and substitutions after an allowed command" (`:26`).

The producer audit files of the other five steps with one are 164,998 to 907,185 bytes each; I did not classify their findings.

---

## 6. Did durable tests grow instead

Method: `tests_count.sh` (appendix) reads `tests/` at each revision from git objects.

| Measure | `8062726` (adoption, 2026-11-14) | `4f7384f` (2026-12-21) |
|---|---|---|
| Files under `tests/` | 103 | 142 |
| Bytes under `tests/` (`git ls-tree -r -l`) | 245,880 | 555,754 |
| Lines, all files | 8,829 | 14,046 |
| of which `tests/fixtures/` (CSV, JSON data) | 5,805 | 5,849 |
| of which `tests/browser/` | 2,435 | 3,601 |
| of which `tests/mock-server/` | 589 | 793 |
| of which `tests/host/` | 0 | 1,236 |
| of which `tests/scripts/` | 0 | 1,653 |
| of which `tests/external-review/`, `tests/lint-prompts/`, `tests/scope-gate/` (process tooling) | 0 | 914 (751 + 122 + 41) |
| Lines without fixtures | 3,024 | 8,197 |
| Playwright spec files; `test(` call sites | 12; 200 | 15; 236 |
| Python `def test_` | 0 | 128 (66 in `test_history_backup.py`, 24 + 4 + 3 in the three files of PR #321, 31 in `tests/external-review/`) |
| C++ host tests | 0 | 6 files (`tests/host/t16_*.cpp`, 66 `CHECK(` sites in 4 of them) |

Where the growth came from (commit that added each file, `git log --diff-filter=A`):
- `tests/browser/storage-delete.spec.js` 12 tests, `3f57bc8` (v7.7.2.3); `import-long.spec.js` 18 tests and `tests/scripts/test_history_backup.py`, `238f4bd` (v7.7.3.1); `backup-all.spec.js` 6 tests and all of `tests/host/`, `c4c1502` (v7.7.3.2); three `tests/scripts/` files, `4f7384f` (PR #321); `tests/external-review/`, `104b726` (tooling, 2026-11-20); `tests/lint-prompts/` and `tests/scope-gate/`, `1a7bf84` (tooling, 2026-11-16).
- Per step, `tests/` lines added (metrics-adopter.md C2): 15, 16, 15, 15, 15, 15, 133, 1,046, 2,718. In the first six steps the 15 or 16 lines are one-for-one replacements (`--numstat` shows +15 -15 or +16 -16).

Product test code added to `tests/` in the whole period (browser + mock-server + host + scripts, lines at `4f7384f` minus lines at `8062726`): 4,259. Check-file lines written in the same period: 20,295 in the nine per-step files (10,701 of them new against the previous file), 33,448 in all 23 check files.

Were per-step checks moved into `tests/`? I found one reference, and it is about supplied tests, not about blocks of a check file: `Docs/decisions/decision-log.md:162` (PLAN-119, 2026-12-18): "Its supplied test files stay on `main` as regression tests: `tests/host/` (a new kind of file: the import guard, the shared grammar, the 503 and the live answer, the ping fix, the BLE guard, the event stream; one runner, each test plain and with AddressSanitizer, UBSan and LeakSanitizer; no CI job yet)". So from v7.7.3.2 on, host tests are files in the repository. The host tests of the six earlier steps (H1 to H6, 8,462 lines, section 2) are not under `tests/`: `grep -rlE 'H[1-6] PASS|h[1-6]\.cpp' tests` finds nothing; they exist only as fenced text inside the agent prompts, and the check file of their step built them in a temporary folder. No reference shows a block of a `checks.sh` turned into a file under `tests/`.

Which durable tests run again after a merge: `scripts/preflight.sh:830` runs `python3 -m unittest discover -s tests/scripts -p 'test_*.py'`; the workflow `browser-tests.yml` runs the Playwright suite; `prompt-lint.yml:61` runs `bash tests/lint-prompts/run-fixtures.sh`. `tests/host/run-host-tests.sh` is not referenced by any workflow or by `scripts/preflight.sh` (`grep -n 'run-host-tests\|tests/host' .github/workflows/*.yml scripts/preflight.sh` returns nothing), which matches "no CI job yet" in PLAN-119.

---

## 7. Not established

1. The size and content of the test harness for the check files (block tests, fake boards, broken variants). The audit files give its counts; the files are in the planning repository, which I did not read.
2. How much producer time or how many planning sessions went into each check file as against the prompt and the reference code. The consolidated audits count producer sessions for the bundle as a whole.
3. Findings against the check file in the producer audits of v7.7.1.3, v7.7.1.4, v7.7.2.1, v7.7.2.2 and v7.7.2.3 (164,998 to 907,185 bytes each; not read).
4. Whether any check file would still run or pass on `main` after its merge. Read from its constants only; not executed.
5. The exact share of check lines that serve behaviour checks. View 1 gives a lower bound (4.0 %, 7.0 %, 12.0 % of lines) and view 2 an upper bound (30.1 %, 26.0 %, 37.7 %) for the three files.
6. The review-finding counts of 5.2 are at the grain of the records and partly my grouping; the original review comments are on GitHub and were not read.

---

## Appendix A. `classify.py`

```python
#!/usr/bin/env python3
"""Classify the lines of a per-step check script (bash with embedded python heredocs).

Usage: python3 -I classify.py <checks.sh> [--funcs]

Rules (applied per physical line, first match wins):

 Outside a heredoc:
  A   blank line, or a line whose first non-blank character is '#' (includes the shebang)
  X   a line inside a heredoc: see heredoc rules below
  For a code line at top level (not inside a function):
  F2  a line that begins with 64 hex digits and a space (expected SHA-256 list held in a quoted string)
  B1  configuration: constants, set, trap, case/esac of LABEL, cd  (every other top-level line before the dispatch)
  B2  the dispatch: from the last top-level line 'case "$NAME" in' to its 'esac'
  For a code line inside a function (the line is first cleaned: the text of fail "..." and echo "..." is removed,
  so that a command named only in a message does not count):
  E   self-test of a check: the line is inside the function neg_check, or calls neg_check
  D   behaviour: the line runs a build, a test or a device call directly:
        esphome compile|upload|clean ; bash|python3 <...>scripts/<x> or "$RUNNER|$HB|$PT|$ST|$RS|$TAGHB"
        (but not scope-gate.py and lint-prompts.sh, which are G) ; npx ; node tests/ ; node -e ; g++ (not in a
        'command -v' line) ; curl (not in a 'command -v' line) ; python3 -m unittest ;
        or it calls, in command position (line start, or after ; & | ( { ) $( then do else if while !), a function of the same file that does one of these in its body or in a
        python heredoc of its body (urllib.request, http.client, socket.), transitively.
  G   process: gh (api, pr, auth), scripts/scope-gate.py, scripts/lint-prompts.sh, or a call to a function that does
        (transitively), when the line is not D
  C   text shape: the line is not D or G and holds 'fail' or one of the text tools
        grep cnt contains first line_of removed_ok sha sha256sum cmp diff wc awk sed tail head cut jq
        same_as_prod copied_ok, 'git diff|show|status|rev-parse|merge-base|branch|log|cat-file|ls-files|fetch',
        'test ', '[ ' or '[[ '
  B3  everything else inside a function (local, assignments, if/fi/for/done/case, echo of a PASS line, braces)
  A line that continues the previous line (previous code line ends with a backslash) takes the class of that line.

 Heredoc (opened by <<'TAG' on a code line; the opening line itself is classified by the rules above):
  F1  body and closing line of a heredoc whose tag is not PYEOF (EOF, CPPEOF): fixture or expected text
  P*  body and closing line of a PYEOF heredoc (an embedded python program):
      PA  blank or comment line of the program
      PD  line of a program that holds urllib.request, http.client or socket.  (HTTP or TCP to a board)
      PG  line of a program that runs gh through subprocess, and is not PD
      PT  line of any other program (reads, compares or writes text and files)

 Roll-up used in the report:
  comments+blank = A + PA ; helpers+plumbing = B1 + B2 + B3 ; text shape = C + PT ; behaviour = D + PD ;
  self-test = E ; fixtures/expected text = F1 + F2 ; other (GitHub and process) = G + PG

 Second view (function reach): every line of a function, with its heredocs, takes the reach of the function:
  'behaviour' if the function, or a function it calls, runs a D primitive or a PD program; else 'process' if it
  reaches a G primitive or PG program; else 'text'. Top-level lines are 'top level'. Comment and blank lines count
  with their function here.
"""
import re
import sys
from collections import Counter, defaultdict

path = sys.argv[1]
show_funcs = "--funcs" in sys.argv
raw = open(path, encoding="utf-8").read()
lines = raw.split("\n")
if lines and lines[-1] == "":
    lines.pop()

FUNC = re.compile(r"^([A-Za-z_][A-Za-z0-9_]*)\(\) *\{")
ONELINE = re.compile(r";\s*\}\s*(#.*)?$")
HEREDOC = re.compile(r"(?<!<)<<-?\s*(['\"]?)([A-Za-z_]+)\1(?!<)")
HEX = re.compile(r"^[0-9a-f]{64} ")

PRIM_D = [
    re.compile(r"\besphome (compile|upload|clean)\b"),
    re.compile(r"\b(bash|python3)\s+(-I\s+)?\"?(\$\{?[A-Za-z_]+\}?/)*(scripts/(?!scope-gate\.py|lint-prompts\.sh)|\$\{?(RUNNER|HB|PT|ST|RS|TAGHB)\b)"),
    re.compile(r"\bnpx\b"),
    re.compile(r"\bnode (tests/|-e\b)"),
    re.compile(r"\bg\+\+\s"),
    re.compile(r"\bcurl\b"),
    re.compile(r"python3 -m unittest"),
]
PRIM_G = [
    re.compile(r"\bgh (api|pr|auth|run|issue)\b"),
    re.compile(r"scripts/scope-gate\.py"),
    re.compile(r"scripts/lint-prompts\.sh"),
]
PY_D = re.compile(r"urllib\.request|http\.client|socket\.")
PY_G = re.compile(r"\[\s*\"gh\"")
TEXT = re.compile(
    r"\bfail\b|\b(grep|cnt|contains|first|line_of|removed_ok|sha|sha256sum|cmp|diff|wc|awk|sed|tail|head|cut|jq|same_as_prod|copied_ok)\b"
    r"|\bgit (diff|show|status|rev-parse|merge-base|branch|log|cat-file|ls-files|fetch)\b|\btest \b|\[\[? "
)


def clean(s):
    s = re.sub(r'\bfail "(?:[^"\\]|\\.)*"', "fail", s)
    s = re.sub(r'\becho "(?:[^"\\]|\\.)*"', "echo", s)
    return s


# ---- pass 1: structure (function of each line, heredoc of each line) ----
n = len(lines)
func_of = [None] * n          # name of the enclosing function, or None
hd_of = [None] * n            # index of the heredoc (opening line number) that the line is a body line of
hd_tag = {}
funcs = {}                    # name -> (start, end) inclusive
cur = None
cur_start = None
i = 0
while i < n:
    l = lines[i]
    m = FUNC.match(l)
    if cur is None and m:
        if ONELINE.search(l):
            funcs[m.group(1)] = (i, i)
            func_of[i] = m.group(1)
            i += 1
            continue
        cur, cur_start = m.group(1), i
    func_of[i] = cur
    stripped = l.strip()
    is_comment = stripped.startswith("#") or stripped == ""
    hm = None if is_comment else HEREDOC.search(l)
    if hm:
        tag = hm.group(2)
        hd_tag[i] = tag
        j = i + 1
        while j < n and lines[j].strip() != tag:
            hd_of[j] = i
            func_of[j] = cur
            j += 1
        if j < n:
            hd_of[j] = i
            func_of[j] = cur
        i = j + 1
        continue
    if cur is not None and l.startswith("}"):
        funcs[cur] = (cur_start, i)
        cur = None
    i += 1
if cur is not None:
    sys.exit("unterminated function %s" % cur)

# heredoc program kinds
hd_kind = {}
for o, tag in hd_tag.items():
    body = [lines[k] for k in range(n) if hd_of[k] == o]
    if tag != "PYEOF":
        hd_kind[o] = "F1"
    elif any(PY_D.search(b) for b in body):
        hd_kind[o] = "PD"
    elif any(PY_G.search(b) for b in body):
        hd_kind[o] = "PG"
    else:
        hd_kind[o] = "PT"

# ---- direct reach of each function ----
direct = {f: set() for f in funcs}
for f, (a, b) in funcs.items():
    for k in range(a, b + 1):
        if hd_of[k] is not None:
            kd = hd_kind[hd_of[k]]
            if kd == "PD":
                direct[f].add("D")
            elif kd == "PG":
                direct[f].add("G")
            continue
        s = lines[k].strip()
        if s.startswith("#") or s == "":
            continue
        c = clean(lines[k])
        if "command -v" in c:
            continue
        if any(p.search(c) for p in PRIM_D):
            direct[f].add("D")
        if any(p.search(c) for p in PRIM_G):
            direct[f].add("G")


def call_re(name):
    return re.compile(r"(?:^|[;&|({)]|\$\(|\bthen\b|\bdo\b|\belse\b|\bif\b|\bwhile\b|!)\s*" + re.escape(name) + r"(?=\s|$|\)|;)")


CALL = {f: call_re(f) for f in funcs}
calls = {f: set() for f in funcs}
for f, (a, b) in funcs.items():
    for k in range(a, b + 1):
        if hd_of[k] is not None:
            continue
        s = lines[k].strip()
        if s.startswith("#") or s == "":
            continue
        c = clean(lines[k])
        if k == a:
            c = FUNC.sub("{", c)
        for g in funcs:
            if g != f and CALL[g].search(c):
                calls[f].add(g)
reach = {f: set(direct[f]) for f in funcs}
changed = True
while changed:
    changed = False
    for f in funcs:
        for g in calls[f]:
            add = reach[g] - reach[f]
            if add:
                reach[f] |= add
                changed = True
FN_D = {f for f in funcs if "D" in reach[f]}
FN_G = {f for f in funcs if "G" in reach[f]}

# ---- dispatch range ----
disp_start = None
for k in range(n):
    if func_of[k] is None and hd_of[k] is None and lines[k].startswith('case "$NAME" in') and not lines[k].rstrip().endswith("esac"):
        disp_start = k
disp_end = None
if disp_start is not None:
    for k in range(disp_start, n):
        if lines[k].startswith("esac"):
            disp_end = k
            break

# ---- pass 2: class of each line ----
cls = [None] * n
prev_code_cls = None
prev_cont = False
for k in range(n):
    l = lines[k]
    s = l.strip()
    if hd_of[k] is not None:
        kd = hd_kind[hd_of[k]]
        if kd == "F1":
            cls[k] = "F1"
        elif s == "" or s.startswith("#"):
            cls[k] = "PA"
        else:
            cls[k] = kd
        continue
    if s == "" or s.startswith("#"):
        cls[k] = "A"
        prev_cont = False
        continue
    if prev_cont and prev_code_cls:
        cls[k] = prev_code_cls
    elif func_of[k] is None:
        if HEX.match(l):
            cls[k] = "F2"
        elif disp_start is not None and disp_start <= k <= (disp_end if disp_end is not None else n):
            cls[k] = "B2"
        else:
            cls[k] = "B1"
    else:
        f = func_of[k]
        c = clean(l)
        if k == funcs[f][0]:
            c = FUNC.sub("{", c)
        if f == "neg_check" or ("neg_check" in funcs and CALL["neg_check"].search(c)):
            cls[k] = "E"
        elif "command -v" not in c and (any(p.search(c) for p in PRIM_D) or any(CALL[g].search(c) for g in FN_D if g != f)):
            cls[k] = "D"
        elif any(p.search(c) for p in PRIM_G) or any(CALL[g].search(c) for g in FN_G if g != f):
            cls[k] = "G"
        elif TEXT.search(c):
            cls[k] = "C"
        else:
            cls[k] = "B3"
    prev_code_cls = cls[k]
    prev_cont = l.rstrip().endswith("\\")

nbytes = [len(l.encode("utf-8")) + 1 for l in lines]
cl = Counter()
cb = Counter()
for k in range(n):
    cl[cls[k]] += 1
    cb[cls[k]] += nbytes[k]

ROLL = [
    ("comments and blank lines", ["A", "PA"]),
    ("helpers and plumbing", ["B1", "B2", "B3"]),
    ("assertions on text shape", ["C", "PT"]),
    ("assertions on behaviour", ["D", "PD"]),
    ("self-tests of checks", ["E"]),
    ("fixtures or expected text", ["F1", "F2"]),
    ("other: GitHub and process", ["G", "PG"]),
]
NAMES = {
    "A": "shell comment or blank", "PA": "python comment or blank",
    "B1": "top-level configuration", "B2": "dispatch", "B3": "function plumbing",
    "C": "shell text-shape line", "PT": "python program, text only",
    "D": "shell behaviour line", "PD": "python program with HTTP/TCP to a board",
    "E": "self-test (neg_check)", "F1": "non-python heredoc body", "F2": "expected SHA-256 line",
    "G": "shell GitHub/process line", "PG": "python program that runs gh",
}
tl, tb = n, sum(nbytes)
print("file: %s" % path)
print("total: %d lines, %d bytes (file size %d)" % (tl, tb, len(raw.encode("utf-8"))))
print("\nVIEW 1 - line rule")
print("| class | lines | % lines | bytes | % bytes |")
print("|---|---|---|---|---|")
for name, keys in ROLL:
    L = sum(cl[x] for x in keys)
    B = sum(cb[x] for x in keys)
    print("| %s | %d | %.1f | %d | %.1f |" % (name, L, 100.0 * L / tl, B, 100.0 * B / tb))
    for x in keys:
        if len(keys) > 1:
            print("| - %s (%s) | %d | %.1f | %d | %.1f |" % (NAMES[x], x, cl[x], 100.0 * cl[x] / tl, cb[x], 100.0 * cb[x] / tb))
print("| total | %d | 100.0 | %d | 100.0 |" % (sum(cl.values()), sum(cb.values())))

# view 2
v2l = Counter()
v2b = Counter()
for k in range(n):
    f = func_of[k]
    if f is None:
        key = "top level (configuration, dispatch, comments between functions)"
    elif "D" in reach[f]:
        key = "function reaches a build, test or device call"
    elif "G" in reach[f]:
        key = "function reaches GitHub or process tools only"
    else:
        key = "function reads or writes text only"
    v2l[key] += 1
    v2b[key] += nbytes[k]
print("\nVIEW 2 - function reach")
print("| class | lines | % lines | bytes | % bytes |")
print("|---|---|---|---|---|")
for key in ["top level (configuration, dispatch, comments between functions)", "function reads or writes text only",
            "function reaches a build, test or device call", "function reaches GitHub or process tools only"]:
    print("| %s | %d | %.1f | %d | %.1f |" % (key, v2l[key], 100.0 * v2l[key] / tl, v2b[key], 100.0 * v2b[key] / tb))

# counts
blocks = sorted(f for f in funcs if f.startswith("b_"))
helpers = sorted(f for f in funcs if not f.startswith("b_"))
fail_sites = 0
for k in range(n):
    if hd_of[k] is None and not lines[k].strip().startswith("#"):
        c = lines[k]
        if FUNC.match(c) and c.startswith("fail()"):
            continue
        fail_sites += len(re.findall(r'\bfail "', c))
py_exit = sum(len(re.findall(r"sys\.exit\(", lines[k])) for k in range(n) if hd_of[k] is not None and hd_kind[hd_of[k]] != "F1")
py_exit_msg = sum(len(re.findall(r"sys\.exit\(\s*[\"'(]", lines[k])) for k in range(n) if hd_of[k] is not None and hd_kind[hd_of[k]] != "F1")
py_stop = sum(len(re.findall(r"\bstop\(", lines[k])) for k in range(n) if hd_of[k] is not None and hd_kind[hd_of[k]] != "F1" and not lines[k].strip().startswith("def "))
py_error = sum(len(re.findall(r"\"ERROR ", lines[k])) for k in range(n) if hd_of[k] is not None and hd_kind[hd_of[k]] != "F1")
disp = 0
if disp_start is not None:
    for k in range(disp_start + 1, disp_end):
        if re.match(r"^\s+[A-Za-z0-9_|]+\)", lines[k]):
            disp += len(lines[k].strip().split(")")[0].split("|"))
print("\nCOUNTS")
print("functions: %d (blocks b_*: %d, helpers: %d)" % (len(funcs), len(blocks), len(helpers)))
print("block names in the dispatch: %d" % disp)
print("heredocs: %d (PYEOF %d, other %d)" % (len(hd_tag), sum(1 for t in hd_tag.values() if t == "PYEOF"), sum(1 for t in hd_tag.values() if t != "PYEOF")))
print("python programs by kind: %s" % dict(Counter(hd_kind[o] for o in hd_tag)))
print('shell fail "..." call sites: %d' % fail_sites)
print("python sys.exit( occurrences: %d (with a message or tuple argument: %d); stop( calls: %d; \"ERROR  strings: %d" % (py_exit, py_exit_msg, py_stop, py_error))
print("functions that reach D: %d; reach G only: %d; text only: %d" % (len(FN_D), len(FN_G - FN_D), len(funcs) - len(FN_D | FN_G)))

if show_funcs:
    print("\nBLOCKS (b_*)")
    print("| block | lines | bytes | fail sites | reach | A+PA | B3 | C+PT | D+PD | E | F1 | G+PG |")
    print("|---|---|---|---|---|---|---|---|---|---|---|---|")
    for f in sorted(blocks, key=lambda x: funcs[x][0]):
        a, b = funcs[f]
        c = Counter(cls[k] for k in range(a, b + 1))
        fs = sum(len(re.findall(r'\bfail "', lines[k])) for k in range(a, b + 1) if hd_of[k] is None)
        r = "behaviour" if f in FN_D else ("process" if f in FN_G else "text")
        print("| %s | %d | %d | %d | %s | %d | %d | %d | %d | %d | %d | %d |" % (
            f[2:], b - a + 1, sum(nbytes[a:b + 1]), fs, r, c["A"] + c["PA"], c["B3"], c["C"] + c["PT"], c["D"] + c["PD"], c["E"], c["F1"], c["G"] + c["PG"]))
    hl = sum(funcs[f][1] - funcs[f][0] + 1 for f in helpers)
    hb = sum(sum(nbytes[funcs[f][0]:funcs[f][1] + 1]) for f in helpers)
    bl = sum(funcs[f][1] - funcs[f][0] + 1 for f in blocks)
    bb = sum(sum(nbytes[funcs[f][0]:funcs[f][1] + 1]) for f in blocks)
    print("\nblocks: %d lines, %d bytes; helpers: %d lines, %d bytes; top level: %d lines, %d bytes" % (bl, bb, hl, hb, tl - bl - hl, tb - bb - hb))

# ---- view 3: purpose groups (block -> group from a hand-made map; helper -> the group of the blocks that call it) ----
if "--purpose" in sys.argv:
    import json
    mp = json.load(open(sys.argv[sys.argv.index("--purpose") + 1], encoding="utf-8"))
    ver = sys.argv[sys.argv.index("--purpose") + 2]
    groups, bm = mp["_groups"], mp[ver]
    missing = [f for f in blocks if f[2:] not in bm]
    if missing:
        sys.exit("blocks without a group: %s" % missing)
    tc = {f: set(calls[f]) for f in funcs}
    ch = True
    while ch:
        ch = False
        for f in funcs:
            for g in list(tc[f]):
                add_ = tc[g] - tc[f]
                if add_:
                    tc[f] |= add_
                    ch = True
    fg = {}
    for f in funcs:
        if f.startswith("b_"):
            fg[f] = bm[f[2:]]
        else:
            gs = {bm[b[2:]] for b in blocks if f in tc[b]}
            fg[f] = next(iter(gs)) if len(gs) == 1 else ("shared" if gs else "uncalled")
    v3l, v3b, v3f = Counter(), Counter(), Counter()
    for k in range(n):
        f = func_of[k]
        key = "top" if f is None else fg[f]
        v3l[key] += 1
        v3b[key] += nbytes[k]
    for f in funcs:
        v3f[fg[f]] += sum(len(re.findall(r'\bfail "', lines[k])) for k in range(funcs[f][0], funcs[f][1] + 1) if hd_of[k] is None and not lines[k].startswith("fail()"))
    print("\nVIEW 3 - purpose group of the block (helpers follow their callers)")
    print("| group | blocks | lines | % lines | bytes | % bytes | shell fail sites |")
    print("|---|---|---|---|---|---|---|")
    order = list(groups) + ["shared", "uncalled", "top"]
    label = dict(groups)
    label.update({"shared": "helpers called from blocks of more than one group", "uncalled": "helpers that no block calls", "top": "top level: configuration, dispatch, comments between functions"})
    for g in order:
        nb = sum(1 for b in blocks if fg[b] == g)
        if v3l[g] == 0 and nb == 0:
            continue
        print("| %s | %s | %d | %.1f | %d | %.1f | %d |" % (label[g], nb if g in groups else "-", v3l[g], 100.0 * v3l[g] / tl, v3b[g], 100.0 * v3b[g] / tb, v3f[g]))
    print("shared helpers: %s" % ", ".join(sorted(f for f in funcs if fg[f] == "shared")))
    print("uncalled helpers: %s" % ", ".join(sorted(f for f in funcs if fg[f] == "uncalled")))
```

## Appendix B. `purpose-map.json`

```json
{
 "_groups": {
  "S": "setup: preconditions, scope list, supplied files, inserts",
  "T": "product source text (grep, hash or compare of source files)",
  "U": "build, version, host tests, browser tests, image size",
  "V": "boards (HTTP reads, exports, imports, waits)",
  "W": "documents: state file, plan of record, session log, record, lessons",
  "X": "PR and review process: pre-PR gate, screens, review rounds, PR body"
 },
 "7.7.1.2": {"sec2":"S","scope":"S","copy":"S","insert":"S","A":"T","B":"T","C":"T","D":"U","measure":"U","dev":"V","wroom24":"V","E":"W","prepr":"X","inline":"X","body":"X"},
 "7.7.2.2": {"sec2":"S","scope":"S","copy":"S","insert":"S","host":"U","A":"T","B":"T","state":"W","plan":"W","image":"U","C":"U","dev":"V","cycle":"V","rollback":"V","c6day":"V","proxy":"V","screen":"X","D":"W","prepr":"X","gate":"U","inline":"X","codexask":"X","codex":"X","body":"X","reviewa":"X","reviewb":"X"},
 "7.7.3.2": {"copy":"S","host":"U","format":"T","A":"T","patch":"T","B":"U","py":"U","C":"U","state":"W","plan":"W","sec2":"S","scope":"S","D":"W","prepr":"X","gate":"U","image":"U","dev":"V","window":"V","live":"V","count":"V","stall":"V","stream":"V","stress":"V","bundle":"V","trip173":"V","saved":"V","proxy":"V","D298":"W","body298":"X","screen":"X","inline":"X","codexask":"X","codex":"X","body":"X","reviewa":"X","reviewb":"X"}
}
```

## Appendix C. `reuse.py`

```python
#!/usr/bin/env python3
r"""Reuse between consecutive check files.
For each file and its predecessor:
  exact    = lines of the file that also occur in the predecessor, as a multiset (min of the two counts), blank lines left out
  diff_new = lines marked '>' by `diff prev cur` (ordered line diff), diff_gone = lines marked '<'
  norm     = as exact, after every version string 7.7.x.y, v77xy folder name, PR-free text is replaced by a token:
             regex  \b7\.7\.\d\.\d\b -> 7.7.X.Y ;  v77\d\d -> v77XY
Also: lines of the file that occur in ANY earlier check file (exact, as a set).
"""
import re, subprocess, sys
from collections import Counter
files = sys.argv[1:]
def rd(p):
    return [l for l in open(p, encoding="utf-8").read().split("\n")]
def nz(l):
    return re.sub(r"v77\d\d", "v77XY", re.sub(r"\b7\.7\.\d\.\d\b", "7.7.X.Y", l))
prev = None
seen = set()
print("| file | lines | non-blank | exact carried from previous | % | new vs previous (non-blank minus carried) | carried after version normalisation | % | diff '>' lines | diff '<' lines | in any earlier file (set) | % | bytes of carried lines | % of bytes |")
print("|---|---|---|---|---|---|---|---|---|---|---|---|---|---|")
for p in files:
    cur = rd(p)
    if cur and cur[-1] == "": cur.pop()
    nb = [l for l in cur if l.strip()]
    name = p.split("/")[-1]
    if prev is None:
        print("| %s | %d | %d | - | - | - | - | - | - | - | - | - | - | - |" % (name, len(cur), len(nb)))
    else:
        pv = [l for l in rd(prev) if l.strip()]
        a, b = Counter(pv), Counter(nb)
        carried = sum(min(c, a[l]) for l, c in b.items())
        cbytes = sum(min(c, a[l]) * (len(l.encode()) + 1) for l, c in b.items())
        tbytes = sum(len(l.encode()) + 1 for l in nb)
        an, bn = Counter(map(nz, pv)), Counter(map(nz, nb))
        carried_n = sum(min(c, an[l]) for l, c in bn.items())
        d = subprocess.run(["diff", prev, p], capture_output=True, text=True).stdout.split("\n")
        gt = sum(1 for l in d if l.startswith(">"))
        lt = sum(1 for l in d if l.startswith("<"))
        anyearlier = sum(1 for l in nb if l in seen)
        print("| %s | %d | %d | %d | %.1f | %d | %d | %.1f | %d | %d | %d | %.1f | %d | %.1f |" % (
            name, len(cur), len(nb), carried, 100.0 * carried / len(nb), len(nb) - carried, carried_n, 100.0 * carried_n / len(nb), gt, lt, anyearlier, 100.0 * anyearlier / len(nb), cbytes, 100.0 * cbytes / tbytes))
    seen |= set(nb)
    prev = p
```

## Appendix D. `tests_count.sh`

```bash
#!/usr/bin/env bash
# Usage: tests_count.sh <repo> <rev>   : lines and test-case counts under tests/ at a revision (reads git objects only)
set -u
R="$1"; H="$2"
cd "$R" || exit 1
tot=0
declare -A L
while read -r f; do
  d="$(cut -d/ -f2 <<< "$f")"; e="${f##*.}"
  n="$(git show "$H:$f" | wc -l)"
  k="$d"
  case "$f" in tests/fixtures/*) k="fixtures(data)";; esac
  L[$k]=$(( ${L[$k]:-0} + n )); tot=$((tot + n))
done < <(git ls-tree -r --name-only "$H" -- tests)
for k in "${!L[@]}"; do echo "lines $k ${L[$k]}"; done | sort
echo "lines total $tot"
# test cases
pw=0; pwf=0
while read -r f; do
  c="$(git show "$H:$f" | grep -cE "^\s*(test|test\.only|test\.skip|test\.fixme|it)\(")"; pw=$((pw + c)); pwf=$((pwf + 1))
done < <(git ls-tree -r --name-only "$H" -- tests | grep -E '\.spec\.js$')
echo "playwright spec files $pwf, test( call sites at line start $pw"
py=0; pyf=0
while read -r f; do
  c="$(git show "$H:$f" | grep -cE "^\s*def test_")"; py=$((py + c)); [ "$c" -gt 0 ] && pyf=$((pyf + 1))
done < <(git ls-tree -r --name-only "$H" -- tests | grep -E '\.py$')
echo "python files with tests $pyf, def test_ $py"
git ls-tree -r --name-only "$H" -- tests | grep -E '^tests/host/' | sed 's/^/host file: /'
git ls-tree -r --name-only "$H" -- tests | grep -vE '^tests/(fixtures|browser|host)/' | sed 's/^/other file: /'
```

## Appendix E. Commands

```
# section 1
python3 -I classify.py <ADOPTER>/prompts/phase7/v<ver>-checks.sh --funcs --purpose purpose-map.json <ver>
git -C <ADOPTER> ls-files | grep -iE 'fakeboard|block-?tests'
# section 2
git show --numstat --format= -M <merge commit>      # a33a5cc aa77d9e c96d16b a17ea31 c7fc568 cdaac28 3f57bc8 238f4bd c4c1502
wc -lc prompts/phase7/v<ver>-checks.sh ; wc -c prompts/phase7/v<ver>-agent-prompt-gpt-codex.md
git ls-files | grep -E 'checks\.sh$'                 # 23 files
# section 3
python3 -I reuse.py <the nine files in order>
grep -rn 'checks\.sh' .github scripts tests ; ls .github/workflows ; git ls-files -s prompts/phase7/v<ver>-checks.sh
git log --format='%h %cs %s' --follow -- prompts/phase7/v<ver>-checks.sh
# section 4
grep -n 'Gates, P1' AGENTS.md ; sed -n 53p,57p,77p,78p,87p,88p prompts/producer-contract.md
sed -n 73p,80p,116p,121p,125p,162p Docs/decisions/decision-log.md ; sed -n 86p,90p,129p Docs/development-process-guide.md
git log --format='%h %cs %s' -S'Gates, P1' -- AGENTS.md ; git log -S'Negative tests: each gate and checkpoint stops' -- prompts/producer-contract.md
grep -rnEi 'check file|checks\.sh|check script|negative test|mutant|mutation|broken variant' --include='*.md' <GUIDE>
# section 5
grep -n 'CHECKPOINT FAILED' Docs/session-log-2026-1[12]-*-v7.7.*.md ; sections "Stops and recoveries" of each log
grep -nE '^\| \*{0,2}(Fix cycles|Checkpoint saves|Defects that escaped|Fix-cycle commits)' prompts/phase7/v7.7.*-PR*-consolidated-audit-and-lessons.md
sha256sum prompts/phase7/v7.7.3.2-checks.sh prompts/phase7/v7.7.1.4-checks.sh
# section 6
bash tests_count.sh <ADOPTER> 8062726 ; bash tests_count.sh <ADOPTER> 4f7384f
git log --diff-filter=A --format='%h %cs' -- <test file>
grep -n 'run-host-tests\|tests/host\|unittest\|tests/scripts' .github/workflows/*.yml scripts/preflight.sh
```
