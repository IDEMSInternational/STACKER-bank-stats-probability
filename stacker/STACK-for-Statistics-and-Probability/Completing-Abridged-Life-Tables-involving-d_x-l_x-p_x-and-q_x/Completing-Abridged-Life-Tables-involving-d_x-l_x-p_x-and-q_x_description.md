GOAL: The student fills the gaps in a single-year life table using l_x, d_x = l_x - l_{x+1}, q_x = d_x/l_x and p_x = 1 - q_x.
DESCRIPTION: A six-row life table for consecutive ages shows some values of l_x, d_x and p_x, and every q_x to 4 dp. The student fills nine algebraic boxes: d_x for rows 1, 2 and 3; l_x for rows 2 and 4; p_x for rows 2, 3, 4 and 5. p_x is asked to 4 dp; l_x and d_x to the nearest integer.
STRUCTURE: One table; each box has its own tree (`prt1` to `prt9`). Several entries depend on others in the table.
RANDOMIZATION: The first age is a multiple of 5 from 20 to 60. Each l_x is an integer from a band 1000 lower than the one before (l_x1 from 89600 to 90000 in steps of 200, then 88800 to 89000, and so on), with repeats excluded. d_x are differences. The last d_x is a separate integer from 200 to 1000. q_x and p_x are exact fractions, shown rounded to 4 dp.
ANSWER TESTS: d_x and l_x are exact integers: node 0 tests algebraic equivalence, then absolute tolerances (±10 for d_x1; 0.1 for l_x2; 0.01 then 1 for d_x2). For d_x3, l_x4 and the p_x boxes, node 0 is exact, then tolerances of 0.01 and 0.1 both give full marks. The box in row 2's p_x column is keyed to p_x1, not p_x2.
FEEDBACK: Within ±10 of d_x1 earns full marks with a note about precision. The other trees give no feedback text. The worked solution states the formulas with one numerical example each.
KEYWORDS: life tables, l_x survivors, d_x deaths as a difference of l_x, q_x as d_x over l_x, p_x as 1 minus q_x, life table, l_x, d_x, q_x, p_x, survival probability, mortality, demography

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
