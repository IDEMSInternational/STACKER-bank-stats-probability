GOAL: Rank two sets of eight exam marks and compute Spearman's rank correlation coefficient.
DESCRIPTION: A table gives the Mathematics and Physics marks of eight students. The student computes Spearman's coefficient of rank correlation to 3 decimal places and types it in one algebraic box.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: Only `x1` (40..60) and `y1` (55..75) are random; the other seven marks in each row are fixed offsets from them. The ranks therefore never change, and the answer is 0.143 in every variant (sum of d² = 72).
ANSWER TESTS: The right answer is `ta1` = 0.143, accepted within an absolute tolerance of 0.01 (NumAbsolute), so anything from 0.133 to 0.153 scores, and 3 decimal places are not enforced.
FEEDBACK: None beyond right or wrong. The worked solution tabulates both ranks, d and d², gives the sum of d² = 72, and applies r = 1 - 6Σd²/(n(n²-1)) to reach 0.143. Penalty 0.1.
KEYWORDS: ranking data; rank differences; Spearman's rank correlation formula; rounding to decimal places, Spearman, rank correlation, ranks, rank differences, correlation coefficient, exam marks, bivariate data

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
