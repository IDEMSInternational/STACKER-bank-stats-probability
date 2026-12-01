# Metadata — top/STACK-for-Statistics-and-Probability/Estimating-the-mean-and-median-of-data-presented-as-a-dotplot-2.xml

## Entry 1 — community bank seed

- **Source:** IDEMS's Moodle course "STACK for Statistics and Probability", a Moodle XML export of 2026-11-27.
- **Title:** Estimating the mean and median of data presented as a dotplot
- **Licence:** not stated.
- **Changed:** written out import-safe; plan written by code.

## Entry 2 — tree roots listed first (STACKER issue #74)

- **Changed:** in prt1, the root (the node no other node points to) is now listed first; nothing else moved.
- **Why:** Moodle reads a tree's root from its links, the STACK-API from the order, so on the STACK-API (STACKER, PreTeXt books) this tree started at the wrong node. Unchanged in Moodle.

## Entry 3 — quality pass (STACKER issue #74, 2026-11-27)

- **Changed:** the random data drawn with Box-Muller, `m + s*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0))`, in place of `quantile_normal(rand(1.0), m, s)` (3 places): the same normal distribution
- **Why:** Maxima's quantile_normal fails to converge on some draws (bf-newton: failed to converge), the data is never built and the question breaks on that variant: on 4 of 20 seeds in a question of this bank; Box-Muller needs no inversion
- **Checked:** STACKER's tools/check_open_bank.py before: passes, with warnings; after: passes, with warnings.

## Entry 4 — description written from the question

- **Changed:** the description written from the whole question by Claude Opus (tools/describe_by_hand.py): what a student sees and does, its marking and its notes; a rough quality of 3 of 5 (quality/review.jsonl).
- **Why:** each question should have a full description like the one the pipeline writes, the basis for the search (Michele, 2026-11-28).
