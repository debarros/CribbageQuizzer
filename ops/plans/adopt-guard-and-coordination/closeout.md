# Close-out of plan cribbage/adopt-guard-and-coordination (Phase 4)

- **The plan:** `C:\Users\pjdeb\.claude\plans\pasted-content-id-1437-plan-c-soft-dragonfly-of-de6ad9b8-9181-4f7b-888f-c8278af58faa.md` (the mailbox copy), copied at P0 to `C:\Users\pjdeb\src\.runs\cribbage\adopt-guard-and-coordination\x\plan.md`. Its sha256 is `73e8904498b664df1166f70eab054d48afff18cbb97437ea571ec1720d4bde6f` (`x\plan-sha256.txt`), the sum that PJ's opening message quoted.
- **Executed** by Sonnet 5.5, in the desktop session whose worktree is `C:/Users/pjdeb/src/.wt/cribbage/cribbage-adopt-guard-coordinatio`, on Claude Code 2.1.347 (desktop app 19.28495.1; `x\readings-p0.txt`), on the base `7bef4b873a5ac8b88c9a4c0a9fc5cec4fcfcc6de`.
- **C1:** `68a63196fa65d62954b0c3f325fb96a9fe858102` (`x\c1.hash`), landed at P4 by `pjd land`'s form `plan` (the journal's `run` line of phase `land`). **C2** is the commit that adds this file, so its hash cannot be written here: it is in `x\c2.hash` and in the journal's `landing` line that names it (P6).
- **The planning's pages** that the plan's section 1 and the memory note cite are in `evidence/planning/` (13 pages, copied at P0 from the planning session's scratchpad into `x\planning\` and checked there against the plan's S2 sums).

## Section 6, "Ends when": each clause, then its measured answer

> 1. The old pin's `pjd adopt cribbage 0.14.0` ran in the worktree without `--message`: its steps 1 to 3 moved the pin and its lock to pjdtools 0.14.0, built `C:\Users\pjdeb\src\.envs\cribbage\<the new lock's twelve digits>` and rendered render v4's seven files, and its step 4, the battery, exited 1 with CHANGED, as the planning measured (P1).

```text
step 1: the pin names pjdtools 0.14.0 and the lock follows it
built C:\Users\pjdeb\src\.envs\cribbage\ab466cf5f03b: 94 files, Python 3.13.12
step 3: rendered from C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b: wrote C:\Users\pjdeb\src\.wt\cribbage\cribbage-adopt-guard-coordinatio\.claude\rules\apparatus\numbers.md | wrote C:\Users\pjdeb\src\.wt\cribbage\cribbage-adopt-guard-coordinatio\.claude\skills\apparatus-decide\SKILL.md | 7 file(s) written, 0 already as rendered
step 4: the battery exited 1: CHANGED: 19 input(s) (17 in decision, 2 in text alone)
adopt exit 1
```

The old lock's twelve digits were `4bbec4431ca5` (`x\h0.txt`, read from the base's `.pjd/uv.lock`) and the new lock's are `ab466cf5f03b` (`x\h1.txt`); the adopted environment holds `pjdtools-0.14.0.dist-info` (`x\env-version.txt`). The worktree's status after the adoption (`x\status-p1.txt`):

```text
 M .claude/rules/apparatus/land.md
 M .claude/settings.json
 M .claude/skills/apparatus-land/SKILL.md
 M .githooks/commit-msg
 M .githooks/pre-commit
 M .pjd/pyproject.toml
 M .pjd/uv.lock
?? .claude/rules/apparatus/numbers.md
?? .claude/skills/apparatus-decide/SKILL.md
```

> 2. The battery's page, the replay's `--out`, has no FAILED and no EMPTY line, and the check of PJ's 1014A with his rider passed it: every changed input quiet->warn or a change of text alone, in one of the rider's three warning classes (0.14.0's new recursive-rm and tmp-write arms, and 0.13.0's doubled-backslash arm, whose reach 0.14.0 widens); the check's selftest passed (P2).

```text
inline_code (Bash): 969 distinct input(s), 978 call(s)
     quiet -> quiet    913 input(s), 922 call(s)
     quiet -> warn     17 input(s), 17 call(s)
      warn -> warn     39 input(s), 39 call(s)
workflow_agreement (Workflow): 2 distinct input(s), 2 call(s)
      warn -> warn     2 input(s), 2 call(s)
CHANGED: 19 input(s) (17 in decision, 2 in text alone)
```

The check's selftest: `9/9 selftest cases correct` (`x\check-selftest.txt`). Its verdict (`x\check.txt`, which lists each changed input with its class): `replay check: PASS: 19 changed input(s), 0 outside the rider; the page's count 19`.

> 3. C1 holds the adoption's nine paths and the three corrected texts, `CLAUDE.md`, `ops/memory/cribbage-pin-plan.md` and `ops/memory/MEMORY.md`, and C1's privacy check passed (P3, P4).

C1's paths, by `git show --name-status` (`x\c1-files.txt`):

```text
M	.claude/rules/apparatus/land.md
A	.claude/rules/apparatus/numbers.md
M	.claude/settings.json
A	.claude/skills/apparatus-decide/SKILL.md
M	.claude/skills/apparatus-land/SKILL.md
M	.githooks/commit-msg
M	.githooks/pre-commit
M	.pjd/pyproject.toml
M	.pjd/uv.lock
M	CLAUDE.md
M	ops/memory/MEMORY.md
M	ops/memory/cribbage-pin-plan.md
```

C1's privacy check (`x\privacy-c1.txt`): `privacy: PASS (12 staged file(s), 3 pattern(s))`. Before C1's commit, the probe of form 1 (`x\form1-probe.txt`), land.py's own check of the word for steps P4 and P6, read:

```text
form 1 P4: ok (the approval at line 2626 of the planning session de6ad9b8-9181-4f7b-888f-c8278af58faa's transcript, sha256 73e8904498b664df1166f70eab054d48afff18cbb97437ea571ec1720d4bde6f)
form 1 P6: ok (the approval at line 2626 of the planning session de6ad9b8-9181-4f7b-888f-c8278af58faa's transcript, sha256 73e8904498b664df1166f70eab054d48afff18cbb97437ea571ec1720d4bde6f)
form 1 probe: ok
```

> 4. C1 landed on main by `pjd land`, form 1, step P4 (PJ's 1015A), or by PJ's typed word at a refusal, through the hub's 0.13.0 gate: the gate's `landed` line, and the journal's `landing`, `render-check` (`same`), `trunk-moved` (`rc` 0) and `run` (phase `land`, exit 0, word form `plan`, or `quote`) lines; main's `.pjd/uv.lock` names pjdtools 0.14.0 through the hub, the reading of `adopted:cribbage:pjdtools>=0.14.0` (P4).

```text
remote: gate: landed 68a63196fa65 on main; trunk moved (direct, 60 ms)
push exit 0
land exit 0
```

The journal's lines of this execution (`x\journal-c1.txt`, by `journal_lines.py`), those of the kinds read here:

```text
2026-12-17T15:21:23-05:00 env-built {"env": "C:\\Users\\pjdeb\\src\\.envs\\cribbage\\ab466cf5f03b", "lockhash12": "ab466cf5f03b", "python": "C:\\Users\\pjdeb\\AppData\\Local\\Programs\\Python\\Python313\\python.exe", "python_version": "3.13.12", "uv": "uv 0.13.7 (316c827e0 2026-11-03 x86_64-pc-windows-msvc)", "project": "C:\\Users\\pjdeb\\src\\.wt\\cribbage\\cribbage-adopt-guard-coordinatio\\.pjd", "files": 94, "files_sha256": "57267b63b8082860a6c0b3c359b14d38c90e267161a8ff734d4a56953bc10aa3"}
2026-12-17T15:21:41-05:00 run {"command": "battery", "tree": "C:/Users/pjdeb/src/.wt/cribbage/cribbage-adopt-guard-coordinatio", "exit": 1, "seconds": 17.8, "state": []}
2026-12-17T15:21:41-05:00 adopt {"landed": false, "from": "0.13.0", "to": "0.14.0", "lockhash12": "ab466cf5f03b", "battery": 1, "tree": "C:/Users/pjdeb/src/.wt/cribbage/cribbage-adopt-guard-coordinatio"}
2026-12-17T15:22:53-05:00 run-issued {"token": "221ef4d69904a798d83c58b1044daf56", "command": "land", "tree": "C:\\Users\\pjdeb\\src\\.wt\\cribbage\\cribbage-adopt-guard-coordinatio", "session_id": "00ad0b50-e846-4219-b95e-5c6857be3be2"}
2026-12-17T15:22:54-05:00 landing {"ref": "refs/heads/main", "old": "7bef4b873a5ac8b88c9a4c0a9fc5cec4fcfcc6de", "new": "68a63196fa65d62954b0c3f325fb96a9fe858102"}
2026-12-17T15:22:54-05:00 render-check {"result": "same", "detail": "0 of 7 rendered file(s) differ in C:\\Users\\pjdeb\\src\\.runs\\cribbage\\gate\\20261217T152254-0500-nthb6gpd\\tree", "landed": "68a63196fa65d62954b0c3f325fb96a9fe858102"}
2026-12-17T15:22:54-05:00 trunk-moved {"rc": 0, "head": "68a63196fa65d62954b0c3f325fb96a9fe858102", "landed": "68a63196fa65d62954b0c3f325fb96a9fe858102", "how": "direct", "ms": 60, "detail": ""}
2026-12-17T15:22:54-05:00 run-ended {"token": "221ef4d69904a798d83c58b1044daf56", "exit": 0, "seconds": 1.394}
2026-12-17T15:22:54-05:00 run {"phase": "land", "command": "pjd land", "exit": 0, "seconds": 1.394, "session_id": "00ad0b50-e846-4219-b95e-5c6857be3be2", "tree": "C:\\Users\\pjdeb\\src\\.wt\\cribbage\\cribbage-adopt-guard-coordinatio", "token": "221ef4d69904a798d83c58b1044daf56", "word": {"form": "plan", "plan": "C:/Users/pjdeb/.claude/plans/pasted-content-id-1437-plan-c-soft-dragonfly-of-de6ad9b8-9181-4f7b-888f-c8278af58faa.md", "step": "P4", "sha256": "73e8904498b664df1166f70eab054d48afff18cbb97437ea571ec1720d4bde6f", "planning_session": "de6ad9b8-9181-4f7b-888f-c8278af58faa", "approval_line": 2626}, "landed": "68a63196fa65d62954b0c3f325fb96a9fe858102", "claims_ended": [], "at": "2026-12-17T15:22:54.820878-05:00", "out
```

Main's lock through the hub (`x\adopted.txt`): `version = "0.14.0"`.

> 5. After C1 landed, the executor's own session was read for the hooks that it runs: `pjd session whoami` by the adopted interpreter, after a write that the guard registers a session on (P5).

```text
  registered to cribbage: folder C:\Users\pjdeb\src\.wt\cribbage\cribbage-adopt-guard-coordinatio (worktree C:\Users\pjdeb\src\.wt\cribbage\cribbage-adopt-guard-coordinatio); starts 1, sources guard; last start 2026-12-17T15:22:57-05:00 (guard)
```

The session took up 0.14.0's hooks: the guard registered it (its sources: guard); its last start, 2026-12-17T15:22:57-05:00 by guard, came after C1's landing at 2026-12-17T15:22:54-05:00. This is the reading that the order of work's line 213 leaves open: what a landing's own checkout of the trunk's settings does to an open desktop session.

> 6. C2 holds the close-out, its evidence with the planning's pages, the new memory note `ops/memory/cribbage-adopt-guard-plan.md` and `ops/memory/MEMORY.md` (PJ's 1016A), passed its privacy check, and landed by form 1, step P6, or by PJ's typed word; the deletion review holds the plan's three items and both copies of the plan read EXECUTED (P6, P7).

**Pending:** C2's privacy check and landing (P6) and step P7 run after this file is written. The final message gives the last line of `x\privacy-c2.txt`, the gate's landed line and the land exit of `x\land-c2.txt`, the verify line with the items' numbers, the two first lines that `status.py` wrote, and whether `x\stops.md` exists, with each stop's numbers and PJ's replies.

## The decisions of this plan

The planning session (`de6ad9b8-9181-4f7b-888f-c8278af58faa`, claude-opus-5-5, plan mode) claimed 1014 to 1016 by `decision_numbers.py --claim 3` at 06:16:16 local on 2026-12-17 and posed them in its message and its question dialog. PJ left the dialog unanswered and answered in messages that he typed while the session worked (queued), at 07:45:59 local (its transcript's line 796): "1014A, with a rider: the check passes the page only if every changed input falls in one of the three warning classes that 0.14.0 adds (a recursive rm, a write into Git Bash's /tmp, a run of backslashes), each change is quiet->warn or text alone, and there is no FAILED or EMPTY line.", and at 07:48:39 local (its line 858): "1015A 1016A". The session ran `decision_numbers.py --mine` for 1014, 1015 and 1016, each alone in its call, before it acted on each. The machine's records of them are a machine session's to write.

- **1014A**, with PJ's rider: the adoption runs `pjd adopt` without `--message` and passes its battery's CHANGED only by the check of the rider (`check_replay.py`, the plan's Appendix A). *Not taken:* B (stop and adopt from a pjdtools release whose replay does not fail on quiet->warn), C (`--since` in the adapter's battery).
- **1015A**: both commits land by 0.14.0's `pjd land`, form 1, from the adopted environment (806C's route). *Not taken:* B (both by the bare `git push origin HEAD:main`).
- **1016A**: the corrections of `CLAUDE.md` and the pin note in C1, and a new note `ops/memory/cribbage-adopt-guard-plan.md` with its line in `MEMORY.md` in C2. *Not taken:* B (the corrections only), C (the new note with the pin note kept and marked superseded).

No step had stopped when this file was written (P6's first block): `x\stops.md` did not exist. A later stop's decisions are in `x\stops.md` and the final message.

## Findings for later plans

1. *For `elements/adopt-guard-and-coordination` and any adoption whose battery is the replay:* the replay reads CHANGED across a release that adds advisory arms to `inline_code` whenever the corpus holds a command that a new arm meets, and `pjd adopt` then stops at its step 4 with its steps 1 to 3 in the worktree. From 0.13.0 to 0.14.0 cribbage's corpus read `CHANGED: 19 input(s) (17 in decision, 2 in text alone)` (`evidence/replay.txt`); this plan's `check_replay.py` decides each changed input by its differing arms, and the rider's three classes (0.14.0's new recursive-rm and tmp-write arms, and 0.13.0's doubled-backslash arm, whose reach 0.14.0 widens) are PJ's for this adoption alone.
2. *For pjdtools's next plan:* the replay counts a newly advisory decision as a change by design ("newly quiet counts as much as newly refused"), so no consumer whose corpus meets a new arm can adopt by `pjd adopt` alone; an adapter that names the classes it accepts, or a check like this plan's in the library, would let `pjd adopt` land such an adoption. The queue entry is pjdtools's to write.
3. *For `machine/coordination-live` (line 206):* cribbage's hub still runs 0.13.0's gate through `C:/Users/pjdeb/src/.envs/cribbage/4bbec4431ca5`, which stays load-bearing until `pjd hub render cribbage`; until then render v4's land rule names the gate's rules 9 and 10, which that gate does not make. The adopted environment is `C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b`.
4. *For the order of work's line 213:* the answer to clause 5 of the section "Ends when" above is the first reading of what a landing's own checkout of the trunk's settings does to an open desktop session, on Claude Code 2.1.347.
5. *For any tool that loads a released `inline_code` module by path:* 0.13.0's decides at import (module level, reading stdin), so loading it ends the process unless stdin holds a payload and the SystemExit is caught (`check_replay.py`'s first version exited 0 silently with no page at planning).

- **Verdict:** executed through P5 when this file was written; C2 lands at P6, and P7 appends the deletion review's three items and writes the EXECUTED lines.
