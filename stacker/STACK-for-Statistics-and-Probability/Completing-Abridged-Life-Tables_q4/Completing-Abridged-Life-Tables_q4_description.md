GOAL: The student completes a single-year life table, finding deaths, survivors and survival probabilities from given values.
DESCRIPTION: A six-row life table for consecutive ages shows some values of l_x, d_x and p_x, and every q_x. The student fills nine algebraic boxes: d_x for rows 1 to 3; l_x for rows 2 and 4; p_x for rows 2 to 5, "up to 4 dp".
STRUCTURE: One table; each box has its own one-node tree (`prt1` to `prt9`) with exact marking.
RANDOMIZATION: The first age is a multiple of 5 from 20 to 60. q_x1 = (150 to 200)/100000, and each later q_x rises by 0.00001, 0.00002 and so on. l_x values are drawn from bands about 1000 apart (l_x1 from 89600 to 90000 in steps of 200, and so on); d_x are differences of the l_x; the last d_x is a separate integer from 200 to 1000.
ANSWER TESTS: Every box is exact algebraic equivalence: d_x = l_x - l_{x+1}, the drawn l_x, and p_x = 1 - q_x (5 decimal places). The row-2 p_x box is keyed to p_x1. `prt1` has a second node, NumDecPlaces with the option 0.01, scoring 0.
FEEDBACK: None in the trees. The worked solution states d_x = l_x - l_{x+1}, q_x = d_x/l_x and p_x = 1 - q_x with one example.
KEYWORDS: life tables, l_x, d_x, q_x, p_x as 1 minus q_x, l_x from the previous row minus deaths, life table, l_x, d_x, q_x, p_x, survival probability, mortality rate, demography

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
