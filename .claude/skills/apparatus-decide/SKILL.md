---
name: apparatus-decide
description: Pose a numbered menu of decisions to PJ in cribbage, its numbers this session's own (rendered by pjdtools.render v4).
---

# apparatus-decide

1. Run `"C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b/Scripts/python.exe" -I -m pjdtools.session whoami` and read the numbers that this session holds and which of them are
   free.
2. Count the decisions. When fewer are free, run `"C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b/Scripts/python.exe" -I -m pjdtools.ids extend` (five more) or
   `"C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b/Scripts/python.exe" -I -m pjdtools.ids next --count <n>`.
3. Draft the menu with placeholders (`<n1>`, `<n2>` and on): a header that lists the decisions, then each decision with
   its own lettered options, for each what it writes and where and the argument against it, and its own
   recommendation; every machine term defined, and old text beside new wherever text changes. Then put the numbers in,
   from the free ones in order.
4. Post the menu as the turn's closing message, in plain text, and stop. Offer no reply button: a click on a label that
   the session drafted reaches the transcript as a message that PJ typed, which no field tells apart, and Decision
   199C takes such a label as PJ's word only flagged for his confirmation.
5. On PJ's reply, run `"C:/Users/pjdeb/src/.envs/cribbage/ab466cf5f03b/Scripts/python.exe" -I -m pjdtools.ids mine <n>` alone in its call for each number that he answered, and
   act on n only when it exits 0.
