---
name: apparatus-land
description: Land this session's committed work in cribbage through the hub's gate (rendered by pjdtools.render v4).
---

# apparatus-land

This repository lands through its hub's gate (`C:\Users\pjdeb\src\.hub\cribbage.git`). A session works in its own worktree under
`C:\Users\pjdeb\src\.wt\cribbage`, on its branch `wt/<name>`, never in the trunk `C:\Users\pjdeb\src\cribbage`, which only the gate moves.

1. Commit on `wt/<name>` in the worktree, the message written to a file with the Write tool and committed with
   `git commit -F <file>`.
2. Land with `pjd land` and PJ's word, from the worktree, by the pinned interpreter. Form 2:
   `"C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b/Scripts/python.exe" -I -m pjdtools.land cribbage --quote "<PJ's sentence>"`, a whole sentence of PJ's latest message since
   this session's last landing that holds a landing verb, a negation, or wait, hold, stop, suspend, cancel, revoke
   or withdraw in any form (so that "Not yet." takes his word back); each of its sentences with a landing verb must
   open, after nothing but yes, ok, please, now, then, so or go ahead and decision answers,
   with land, or with commit, re-cut, write, rebase, render, fix or amend next to "and land" ("Re-cut and land"),
   with no "?", negation, condition or any of those seven words: ask him for a plain word otherwise. A message of
   his that holds a pasted block gives no word, even beside a sentence that he typed, and a paste whose text holds
   a landing verb, a negation or one of those seven words takes his word back: ask him to type his word after his
   last paste; a session opened with a pasted prompt that tells it to land lands by form 1, or on his word in a later
   message that he typed, but not while it worked, or his answer to its question. A label that you drafted (a next-step
   button, a question's option) that PJ chose lands too: pjd land prints so after git's lines, and you tell PJ that
   the word was your label. Form 1: `... --plan <plan file> --step <step>`, the plan as PJ approved it last, whose
   step's block holds this command, when this session's opening message quotes that approval's sha256 and the step
   has not landed already; a session opened on an earlier approval lands by form 2, or a new session whose opening
   message quotes the newest approval's sha256 lands by form 1. An adoption's step runs pjd adopt without
   --message, then `git add -A`, `git commit -F <file>` and form 1; pjd adopt lands only on PJ's typed word
   (`--message <file> --quote "<his sentence>"`). pjd land refuses
   while a hold stands or a change is uncommitted, pushes `HEAD:main` itself and ends this session's claims on the
   repository (`"C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b/Scripts/python.exe" -I -m pjdtools.claim take cribbage <task>`, pjd claim take, makes one). Never push main
   with a bare `git push origin HEAD:main`
   (a plan approved before this repository adopted pjdtools 0.14.0 lands by its own literal step, 733A's rider 8),
   never push with `-u`, never run `git update-ref`, `git checkout main` or `git branch -f main` aimed at main,
   and never write into the trunk or the hub.
3. The gate refuses the whole push, naming its rule, when: a hold stands on the repository; a ref other than
   main, `wt/<name>` or a `v<X.Y.Z>` tag is pushed, any ref is deleted, or an existing `v*` tag is moved; main
   would move by a non-fast-forward; a new commit's message holds a byte-order mark, a carriage return or a bare
   `<NAME>` placeholder line; a `v*` tag has no battery record in the journal; the trunk is dirty; main's
   `.pjd/uv.lock` names no release of the flat index, or main's own `uv.lock` names another pjdtools than that;
   main's rendered files differ from a render from its pin; a push of main names a session whose ids, harness
   file, registration or worktree branch do not bind it (rule 9); or, once the registry arms this repository
   (`land = "token"`), a push of main that names a session carries no land token of pjd land's (rule 10). Report
   a refusal to PJ as it reads; never work around it.
4. A background session pushes no other branch and opens no pull request: landing is step 2, and only when its
   task says to land.
5. The rendered files (this rule, `.claude/settings.json`, the hooks folder's shims and the apparatus skills)
   change only through `pjd render`, run from the pinned environment when the pin moves (`pjd adopt`); never edit
   one by hand: the gate refuses a landing whose rendered files differ from a render from its pin.
6. A repository's own deny rules, hooks and pre-commit commands are written in its adapter `.pjd/project.toml`
   (`[permissions] deny`, `[[hooks.<event>]]`, `[githooks] pre-commit`), which `pjd render` carries into
   `.claude/settings.json` and the hooks folder's pre-commit: change the adapter and re-render in the same
   commit.
7. When every tool call is refused with `blocking because onFailure is "block"` and `uv_spawn`, the pinned
   environment `C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b` is missing: a `/compact` runs SessionStart, whose bootstrap builds it; when its line
   says that the build failed, PJ completes the environment in Windows PowerShell with the command that the
   line names. A new session started with the worktree toggle builds it first, in WorktreeCreate's bootstrap
   (772A); when that build fails, the app shows `Error creating worktree: WorktreeCreate hook failed` with the
   bootstrap's line, and no session exists to read this rule: PJ runs the command that the line names, then
   starts the session again.

