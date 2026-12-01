GOAL: The student estimates the mean and median of right-skewed data shown as a dot plot and places the mean above the median, as the skew requires.
DESCRIPTION: The student is told that August rainfall in `ds1` Eastern African cities was grouped in 6 mm intervals and is shown a JSXGraph dot plot of it. They type estimates of the mean and the median into two algebraic boxes.
STRUCTURE: Two boxes. `prt1` marks the mean. `prt2` marks the median and then compares the two answers, so it uses both boxes.
RANDOMIZATION: `mean1` is 30 to 59, `sd1` is 0.5 to 0.8 times `mean1`, and `ds1` is 50 to 99 values. These are drawn from a gamma distribution with that mean and standard deviation (right-skewed), and each value is moved to the centre of its 6 mm interval (6k+3).
ANSWER TESTS: The mean (`m1`) gets full marks within 10% relative error and half marks within 20%. The median (`m2`) gets full marks within 10%, and nothing within 20%. Then `prt2` checks that the mean answer is greater than the median answer; if not, it takes 0.5 off.
FEEDBACK: Each message gives the actual value rounded (`mr1`, `mr2`) and says whether the estimate was close, almost close (within 20%) or too far. The ordering check praises a mean placed above the median, or explains that skew pulls the mean towards the extreme values. Penalty 0.1. There is no worked solution.
KEYWORDS: dot plots; mean; median; skewness; grouped data, dot plot, mean, median, skewed data, precipitation, estimation, grouped data, skewness

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
