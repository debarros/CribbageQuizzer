---
name: cribbage-adopt-guard-plan
description: "Where plan cribbage/adopt-guard-and-coordination (Phase 4: cribbage adopts pjdtools 0.14.0 by pjd adopt in a worktree, both commits landing by pjd land's form 1, the close-out and the journal saying how each landed) and its records live, its Decisions 1014 to 1016, and what its planning measured: the adapter's battery, the replay, reads CHANGED from 0.13.0 to 0.14.0 on 0.14.0's new advisory arms, so pjd adopt stops at its step 4 and the plan's check passes the page under 1014A's rider; 0.14.0's pjd land by form 1 lands through the hub's 0.13.0 gate before the guard runs; the hub's shims run 0.13.0's environment until machine/coordination-live renders them"
metadata:
  type: project
---

The plan is `~/.claude/plans/pasted-content-id-1437-plan-c-soft-dragonfly-of-de6ad9b8-9181-4f7b-888f-c8278af58faa.md`
(the mailbox copy); its run folder is `C:/Users/pjdeb/src/.runs/cribbage/adopt-guard-and-coordination/` (`x/`: the
plan's copy and its sum, the extracted stage, the planning's pages, the readings, pjd adopt's output, the battery's page
and the check's, the landings' outputs, the journal lines, the take-up readings, `stops.md` with PJ's replies at any
stop); its records in the tree are `ops/plans/adopt-guard-and-coordination/closeout.md` and
`ops/plans/adopt-guard-and-coordination/evidence/`, the planning's pages in its `planning/`. PJ answered the planning's
three decisions on 2026-12-17 in messages that he typed while the session worked (queued): 1014A with his rider (the
check passes the battery's page only if every changed input is quiet->warn or a change of text alone in one of the
rider's three warning classes, 0.14.0's new recursive-rm and tmp-write arms and 0.13.0's doubled-backslash arm, whose
reach 0.14.0 widens, and the page has no FAILED or EMPTY line; his own words are in the close-out); 1015A (both commits
land by pjd land's form 1, 806C's route); 1016A (this note). Their records are a machine session's to write.

**Why:** Phase 4 of the machine transition, the order of work's line 202; `machine/coordination-live` (line 206) waits
on the close-out, the wait `cribbage:Q_adopt-guard-and-coordination`; the wait `adopted:cribbage:pjdtools>=0.14.0` is
read from `.pjd/uv.lock` on cribbage's `main` (the machine's `tools/progress.py`), not from the journal.

**How to apply, from what the planning measured** (2026-12-17, Claude Code 2.1.347, in fixture roots and scratch
environments; its pages are the close-out's `evidence/planning/`):

- The adapter's battery, the replay, reads CHANGED whenever the candidate release adds an advisory arm that a call in
  the corpus meets. From 0.13.0 to 0.14.0, cribbage's corpus gave 19 changed inputs (its first replay: 839 distinct
  Bash inputs, 848 calls; `replay-1.txt`, `why-changed-1.txt`): 15 newly warned and 2 that already warned (their
  notice gaining the clause), all on a recursive `rm`, and 2 newly warned on a write into Git Bash's `/tmp`, all from
  the Documents clone's sessions of 2026-08-27 and 2026-11-10, none newly quiet; the count at execution is in the
  close-out's `evidence/replay.txt`. `pjd adopt` stops at its step 4 on that exit 1 with its steps 1 to 3 in the
  worktree, so the plan ran it without `--message`, decided the page by its own `check_replay.py` (with `--selftest`;
  the plan's Appendix A) and committed and landed by hand.
- The old pin's `pjd adopt` (0.13.0's) has no `--plan`, `--step` or `--quote`, and its `--message` lands nothing when
  step 4 fails. 0.14.0's `pjd land`, run by the adopted environment's interpreter before the adoption landed, landed
  by form 1 through the hub's 0.13.0 gate in a fixture, with the session unregistered (`render-check` `same`, a `run`
  line of phase `land`; the rehearsal wrote the approval and the opening message itself). Form 1 needs the plan's
  header line `Planning session: <id>`; the plan file's text below its first line equal to the newest approval's in
  that session's transcript (786A); the step's section holding `pjdtools.land cribbage ... --step <step>` on one line;
  the executor's opening message quoting the approved plan's sha256; and the step not landed before under that
  approval (803A). The harness recorded an approved plan's text byte for byte on the catch-up plan's approval of
  2026-11-11, an older build than 2.1.347, so the plan probes form 1 by land.py's own check before C1's commit.
- From the landing, a desktop session reads the trunk's settings. The guard registers a session on its first write (a
  read alone does not), as decide() read it in a fixture, not as a desktop hook measured it; `pjd id next` and
  `pjd id mine` worked in the fixture for a session that the guard had registered, and ids.py's code passes one that
  nothing registered (a reading, not measured); the ledger takes a shell append or an Edit (never a Write over it),
  and the mailbox copy's first line takes a shell write (an Edit outside plan mode is refused). The close-out's answer
  to clause 5 of its section on Ends when holds what the executor's own session did at the landing.
- The hub's shims run `C:/Users/pjdeb/src/.envs/cribbage/4bbec4431ca5` (0.13.0's gate) until `machine/coordination-live`
  runs `pjd hub render cribbage`; that environment is no deletion-review item until then, and render v4's land rule
  names the gate's rules 9 and 10, which 0.13.0's gate does not make.
