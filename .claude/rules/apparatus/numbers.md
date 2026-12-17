# Decision numbers in cribbage (rendered by pjdtools.render v4 from pjdtools 0.14.0; do not edit by hand)

In this repository this rule stands in place of two sentences of the global file's rule "Number decisions
continuously through a conversation" (`~\.claude\CLAUDE.md`, from the machine repository's `claude\CLAUDE.md`): its
`--claim` sentence, "claim them immediately before the menu with `python -I -B
C:\Users\pjdeb\src\machine\tools\decision_numbers.py --claim <count>`, and act on PJ's reply to a number only after
`--mine <n>` exits 0", and "Before writing a menu, find the highest number already used in the conversation (a
compaction summary keeps it) and continue from it." Both stay for the repositories that have not adopted pjdtools 0.14
until `machine/coordination-live` rewrites the global file. A session opened in this repository follows this rule for
every menu that it poses, whatever repository the menu concerns. The numbers are the machine-wide series that pjd-coord
keeps, as `decision-claim` lines of `C:\Users\pjdeb\src\.coord\journal\machine-wide.jsonl`. Each command below names this repository's
pinned interpreter; run it as written, since a bare `pjd` may run another release.

1. SessionStart reserves this session a block of five numbers at a startup or a fork (on the desktop a `/clear` arrives
   as a startup in a new session id) and prints the numbers that it holds, each free or posed; `"C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b/Scripts/python.exe" -I -m
   pjdtools.session whoami` (`pjd session whoami`) prints them again. Number each menu's decisions from the free
   ones, in order. A session that holds none (its reserve failed, a command-line `/clear`, or a start before this
   repository adopted pjdtools 0.14) claims them as point 2 says.
2. When too few are free, `"C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b/Scripts/python.exe" -I -m pjdtools.ids extend` (`pjd id extend`) claims another block of five, and
   `"C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b/Scripts/python.exe" -I -m pjdtools.ids next --count <n>` (`pjd id next`) claims n numbers at once; each prints what it
   claimed.
   Draft a menu with placeholders and fill its numbers in after the claim, since a Write of numbered headings poses
   them. When SessionStart says that pjd-coord cannot be used, neither command can claim: pose no menu: tell PJ the
   cause and the repair that SessionStart's line names (`uv tool install --reinstall --force --offline --no-index --find-links "C:/Users/pjdeb/src/.index" --python "C:/Users/pjdeb/AppData/Local/Programs/Python/Python313/python.exe" "pjd-coord>=0.1.0"` when the program is missing, answers no JSON or is
   older than 0.1.0; when it speaks no schema that this release reads, a pjdtools release that speaks the program's schema, adopted by this repository, since a reinstall of pjd-coord from the index brings the same program back), and wait; once the program
   answers (his `/compact` runs SessionStart again), claim with `"C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b/Scripts/python.exe" -I -m pjdtools.ids next --count <n>` and
   pose it.
3. Act on PJ's reply to a number n only after `"C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b/Scripts/python.exe" -I -m pjdtools.ids mine <n>` (`pjd id mine`), run alone in its
   call, exits 0.
4. A number is never reused, posed or not, and an earlier choice is cited as its number and its letter ("718A"), never
   a bare letter. A heading poses a number: at a line's start, after any quote, heading, list or bold marks, the word
   Decision, the number, an optional parenthesis, then a period or a colon. Never write another session's number in
   that form. When a reply poses a number that no claim of this session holds, the Stop hook lists it, and the session
   says so to PJ in its next words.
5. After a `/clear` or a fork the session has a new id (on the desktop, and at a fork, a new block too), and a number
   that it posed before is the old id's. When PJ answers one, it reads the old menu in the transcript that the `/clear` or the fork left (the newest
   other `<id>.jsonl` in this session's own folder under `~\.claude\projects\`), poses that decision again under a
   number of its own, and cites the old number in words.
