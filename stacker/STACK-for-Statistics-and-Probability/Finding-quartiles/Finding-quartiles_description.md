GOAL: Find the three quartiles of a grouped frequency distribution by interpolation within each quartile's class.
DESCRIPTION: The student sees five consecutive classes of equal width with their frequencies and cumulative frequencies, and gives \(Q_1\), \(Q_2\) and \(Q_3\) to two decimal places where necessary. Three algebraic boxes.
STRUCTURE: Three parts shown together, each with its own tree (`prt1` to `prt3`), each marked against its own key.
RANDOMIZATION: `aa` (first lower limit) is 2 or 3 and `bb` (width minus one) is 4 to 6. `f1` to `f4` are small distinct integers (2 or 3; 1 to 4; 2 to 6; 2 to 6); the total `total_frequencies` is 20 to 60 in steps of 4 and `f5` makes up the rest, so the last class is usually by far the largest.
ANSWER TESTS: Each key (`ta1`, `ta2`, `ta3`) is L + ((k n/4 - cf)/f) times the class size, with L the lower boundary of the quartile's class, rounded to two decimal places and matched by equivalence; a second node intends to accept the unrounded exact value too.
FEEDBACK: A node for each quartile checks a version with the class frequency and cumulative frequency swapped, scoring 0; for \(Q_2\) and \(Q_3\) it shows a message about the swap, for \(Q_1\) the message is empty. Penalty 0.1. The worked solution states the formula and, for each quartile, its position, class, cf, f and class size, and the result.
KEYWORDS: grouped frequency distributions; cumulative frequency; class boundaries and class size; quartile positions; interpolation formula for quartiles of grouped data, quartiles, lower quartile, median, upper quartile, grouped data, cumulative frequency, class boundary, interpolation

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
