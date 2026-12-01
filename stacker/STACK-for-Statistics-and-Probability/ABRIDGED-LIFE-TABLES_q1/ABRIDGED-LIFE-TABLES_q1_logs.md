# Metadata — top/STACK-for-Statistics-and-Probability/ABRIDGED-LIFE-TABLES_q1.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Statistics and Probability", a Moodle XML export of 2026-11-27.
- **Title:** ABRIDGED LIFE TABLES_q1
- **Licence:** not stated.
- **Changed:** written out import-safe; the design document's link in the question description removed (the line kept); plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** 6 of the 30 deployed variants removed (seeds 1445435063, 1700600141, 1475923945, 153636304, 1316057006, 1812147921)
- **Why:** on those the question variables divide by zero, so a student given one gets a broken question; the other 24 run
- **Checked:** STACKER's tools/check_open_bank.py before: grading problems; after: clean.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 3 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
