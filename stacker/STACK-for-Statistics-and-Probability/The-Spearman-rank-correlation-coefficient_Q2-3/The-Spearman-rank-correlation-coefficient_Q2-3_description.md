GOAL: Compute Spearman's rank correlation for eight pairs of marks and choose the statement that matches its sign.
DESCRIPTION: A table gives eight students' Mathematics and Physics marks. (a) The student computes Spearman's coefficient ρ to 2 decimal places in an algebraic box. (b) They choose an interpretation from three radio buttons: a positive correlation, a negative correlation, or no correlation.
STRUCTURE: Two parts shown together, marked by `prt1` and `prt2`. Part (b) is keyed from the true coefficient's sign, not from the student's part (a).
RANDOMIZATION: Eight distinct Mathematics marks from 30..80 and eight distinct Physics marks from 30..60 (no ties); the ranks and coefficient are computed. The order of the three options is shuffled.
ANSWER TESTS: (a) `ta_1` = 1 - 6Σd²/504 rounded to 2 decimal places, accepted within 0.01. (b) The right option is the statement matching the sign of `ta_1` (positive if > 0, negative if < 0).
FEEDBACK: No feedback messages. The worked solution builds the rank table, computes the coefficient and states the correct interpretation. Penalty 0.1.
KEYWORDS: ranking data; rank differences; Spearman's rank correlation formula; meaning of a positive or negative correlation, Spearman, rank correlation, ranks, correlation coefficient, interpretation, positive correlation, negative correlation, multiple choice

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
