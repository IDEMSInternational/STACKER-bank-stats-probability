# Metadata — top/STACK-for-Statistics-and-Probability/appending-data.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Statistics and Probability", a Moodle XML export of 2026-11-27.
- **Title:** appending data
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** alt text on the 4 images, the same as Stats Gold's copy of this question (written from the feedback around each)
- **Why:** STACK refuses to run the tests of a question with an image without alt text, and a screen reader says nothing for it
- **Checked:** STACKER's tools/check_open_bank.py before: fails STACK's checks; after: clean.

## Entry 3 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 4 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
