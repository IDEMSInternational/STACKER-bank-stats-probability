GOAL: The student estimates the median and mean body mass of bats from a stacked dot plot and gets the order of mean and median right.
DESCRIPTION: The student is told `ds1+ds2+ds3` female bats were weighed and is shown a JSXGraph dot plot of their masses. They type an approximate median and an approximate mean into two algebraic boxes (median first on the page).
STRUCTURE: Two boxes. `prt1` marks the mean. `prt2` first compares the order of the student's mean and median with the true order, then marks the median, so it uses both boxes.
RANDOMIZATION: Three groups of rounded normal values make one skewed sample. The main group has mean 100 to 200, standard deviation 5 to 9 and 30 to 99 values. Two smaller groups (15 to 44 values each) have their means shifted 5 to 14, then twice that, in a random direction, with a standard deviation one less.
ANSWER TESTS: `prt1` starts at node 3. The exact mean gets 1 with a remark that it was calculated, not estimated. Otherwise, within 0.5% relative error gets 1, within 1% gets 0.75, within 2% gets 0.5, and anything else gets 0. In `prt2`, getting the mean-versus-median order right (`sord` = `tord`) gives 0.5; the median within 0.5% then adds 0.5.
FEEDBACK: The mean tree has a message for each band ("almost perfect", "very good, but could be closer", "close enough", "not close enough"). If the order is wrong, `prt2` stops at 0 with no message, so the median is not marked at all. A median further than 0.5% gets a note that it should be readable by eye. Penalty 0.1. There is no worked solution.
KEYWORDS: dot plots; mean; median; skewness, stacked dot plot, mean, median, estimation, skewness, body mass, bats

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
