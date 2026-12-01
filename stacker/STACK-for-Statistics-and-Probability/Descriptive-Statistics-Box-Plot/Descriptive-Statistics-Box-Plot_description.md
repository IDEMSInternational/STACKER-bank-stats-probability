GOAL: Appears intended to have the student read a box plot of a simulated sample; as it stands no task is set.
DESCRIPTION: The student sees the minimum, maximum, median, lower and upper quartile of a sample, the whole sorted sample printed as a list, and a JSXGraph box plot drawn from those five numbers. There is one answer box, but no question is asked; the expected answer is the number 1.
STRUCTURE: One box (`ans1`) with one tree (`prt1`).
RANDOMIZATION: A sample of `ds1` values (100 to 999) is drawn from a normal distribution with mean `mean1` (10 to 14) and standard deviation `sd1` (2 to 4) by the Box-Muller formula; the five-number summary is computed from it.
ANSWER TESTS: `ans1` must be algebraically equivalent to 1; decimals are refused.
FEEDBACK: None: 1 for the answer 1, 0 otherwise, penalty 0.1. There is no worked solution.
KEYWORDS: box plots; five-number summary; quartiles; median, box plot, box and whisker, quartiles, median, five-number summary, normal sample, descriptive statistics

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
