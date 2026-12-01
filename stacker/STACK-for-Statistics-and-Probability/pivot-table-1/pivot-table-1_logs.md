# Metadata — top/STACK-for-Statistics-and-Probability/pivot-table-1.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Statistics and Probability", a Moodle XML export of 2026-11-27.
- **Title:** pivot table 1
- **Licence:** not stated.
- **Changed:** written out import-safe; the design document's link in the question description removed (the line kept); plan written by code.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** the random data drawn with Box-Muller, `m + s*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0))`, in place of `quantile_normal(rand(1.0), m, s)` (1 places): the same normal distribution
- **Why:** Maxima's quantile_normal fails to converge on some draws (bf-newton: failed to converge), the data is never built and the question breaks on that variant: on 4 of 20 seeds in a question of this bank; Box-Muller needs no inversion
- **Checked:** STACKER's tools/check_open_bank.py before: grading problems; after: passes, with warnings (with the 2 dp fix of the next entry, made before this check).

## Entry 3 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** the inputs' model answers and the test case as typed to 2 dp: `ta_k_shown: dispdp(ta_k, 2)` (the fix of Stats Gold's copy)
- **Why:** decimalplaces() drops a trailing zero (12.50 to 12.5), so the model answer got 0.5 from NumDecPlaces on part 3
- **Checked:** STACKER's tools/check_open_bank.py before: grading problems (prt3 0.5 on every variant); after: passes, with warnings.

## Entry 4 — its copies removed (STACKER issue #74)

- **Changed:** nothing in this question. Its copies, the same text, variables and grading, were removed:
  - stats-probability: `STACK-for-Statistics-and-Probability/Simple-analyse-1` (the same file)
  - stats-probability: `STACK-for-Statistics-and-Probability/pivot-table-1-copy` (the same file)
- **Why:** one copy of each question in the banks STACKER reads (Michele, 2026-11-28). This one was kept: in the index, its check level, then its fixes, tests and variants (tools/community_duplicates.py).

## Entry 5 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 2 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
