GOAL: Find joint probabilities for a husband and wife being retired, given each one's probability and a conditional probability, and extend to two couples.
DESCRIPTION: In a club of married couples, the student is told the probability that a husband is retired, that a wife is retired, and the probability that the husband is retired given that the wife is. They find, to 2 decimal places, (a) both retired, (b) exactly one retired, (c) neither retired, (d) for two couples chosen at random, exactly one of the two husbands and exactly one of the two wives retired. Four numerical boxes.
STRUCTURE: Four parts shown together, each with its own tree (`prt1` to `prt4`), marked independently.
RANDOMIZATION: `x1`, `y1` and `z1` are distinct integers from 1 to 5; the husband's probability is `x1`/10, the wife's `y1`/10, and the stated conditional probability is 1 - `z1`/10 (`hubby_not_ret`).
ANSWER TESTS: (a) `ta1` = P(H) times P(W); (b) `ta2` = P(H)(1 - P(W)) + (1 - P(H))P(W); (c) `ta3` = (1 - P(W)) times the stated conditional; (d) `ta4` = 2(P(H)P(W) + P(H)P(W)(1 - P(H))(1 - P(W))). All rounded to 2 decimal places, matched by equivalence.
FEEDBACK: No mistake is recognised. Penalty 0.1. The worked solution gives each product with the variant's numbers, following the same formulas as the keys.
KEYWORDS: multiplication rule for joint events; mutually exclusive cases added; complement of an event; conditional probability; independent repeated selections, joint probability, retired, married couples, multiplication rule, conditional probability, complement, both, neither

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
