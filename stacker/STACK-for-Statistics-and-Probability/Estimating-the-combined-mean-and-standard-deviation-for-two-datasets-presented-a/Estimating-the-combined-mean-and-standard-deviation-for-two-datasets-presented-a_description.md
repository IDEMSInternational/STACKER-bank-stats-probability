GOAL: The student estimates by eye the mean and standard deviation of two samples pooled together, from their dot plots.
DESCRIPTION: A JSXGraph board shows two stacked dot plots of bird weights, labelled Male (lower) and Female (upper), on a common scale. The student types an estimate of the combined mean and of the combined standard deviation into two algebraic boxes.
STRUCTURE: Two independent parts with one tree each, shown together.
RANDOMIZATION: `mean1` is 100 to 200, and `mean2` is equal to it or 5 to 15 below or above it (`aa` is -1, 0 or 1). `sd1` is 5 to 9, and `sd2` is `sd1` times 1/3, 1/2, 1, 2 or 3. Both samples have the same size, 30 to 99 values, generated as normal values by a Box-Muller formula and rounded to whole numbers.
ANSWER TESTS: The keys are the mean and std() of the combined list. Each tree gives full marks within 10% relative error and half marks within 25%.
FEEDBACK: Each box says whether the estimate is within 10%, within 25% (with a prompt to refine it), or not close enough, with a hint to consider all the observations. Penalty 0.1. The general feedback gives advice on estimating a mean and spread by eye, with no numbers.
KEYWORDS: dot plots; mean; standard deviation; combining data sets, dot plot, combined mean, combined standard deviation, pooled data, estimation, bird weights, spread

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
