GOAL: The student finds the standard deviation of data after each value is multiplied by a constant and shifted: the old standard deviation times the absolute value of the multiplier.
DESCRIPTION: The student is told x_1, ..., x_n have standard deviation `given_stddev` and is shown the transformed values `transformation_factor`*x_i + `shift_factor` (for example -3x_1+7, -3x_2+7, ..., -3x_n+7). They type the new standard deviation into one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `given_stddev` is a whole number from 3 to 12. `transformation_factor` is a whole number from -5 to 10, excluding 0 and the value of `given_stddev`. `shift_factor` always equals `given_stddev`.
ANSWER TESTS: The right answer is `given_stddev`*|`transformation_factor`|, checked for algebraic equivalence. Decimals are refused.
FEEDBACK: The tree gives 0.25 for each of three mistakes. Keeping the sign of a negative multiplier (`mistake_2`) is marked quietly, so its message that a standard deviation cannot be negative is never shown. Giving only the multiplier (`mistake_3`) gets a message saying the shift factor was left out. Giving the original standard deviation unchanged (`mistake_4`) gets a message saying the transformation factor was left out. Penalty 0.1. The worked solution states σ_y = |a|σ_x and applies it.
KEYWORDS: standard deviation; linear transformation of data; absolute value, standard deviation, linear transformation, scaling, shift, spread, coding data, absolute value

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
