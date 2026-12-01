GOAL: The student counts the ways to split a class into two groups of given unequal sizes when a pair of twins must be in the same group, by splitting into two cases and adding.
DESCRIPTION: The student is told a class of `class_tot` pupils is to be divided into a group of `group_1` and a group of `group_2`, and that one pair of twins must not be separated. They type the number of ways into one algebraic box. The answer is C(class_tot-2, group_1) + C(class_tot-2, group_2).
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `class_tot` is a whole number from 15 to 25; `group_1` is half the class (rounded) plus 1, 2 or 3, and `group_2` is the rest. The two groups are therefore never the same size, so the two cases never coincide.
ANSWER TESTS: `prt1` checks the answer for algebraic equivalence with `ta`, so the number itself or an expression equal to it, such as a sum of binomial(...) terms, gets full marks. Decimals are refused.
FEEDBACK: No mistakes are recognised: a wrong answer scores 0 with no message. Penalty 0.1 per wrong try. The worked solution goes through the two cases (twins in the smaller or the larger group), chooses the other members of the group the twins are not in, and adds the two binomial coefficients.
KEYWORDS: combinations; splitting into cases; addition principle, combinations, groups, twins, dividing a class, binomial coefficient, cases, counting, selection

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
