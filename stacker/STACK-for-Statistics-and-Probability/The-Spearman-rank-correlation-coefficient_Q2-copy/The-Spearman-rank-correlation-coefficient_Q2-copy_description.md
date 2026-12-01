GOAL: Compute Spearman's rank correlation for eight pairs of marks and say in words what it shows.
DESCRIPTION: A table gives eight students' Mathematics and Physics marks. (a) The student computes Spearman's coefficient ρ to 2 decimal places in an algebraic box. (b) They are asked to interpret it, also in an algebraic box.
STRUCTURE: Two parts shown together, marked by `prt1` and `prt2`; part (b) is keyed from the true coefficient's sign.
RANDOMIZATION: Eight distinct Mathematics marks from 30..80 and eight distinct Physics marks from 30..60 (no ties); the ranks and coefficient are computed. `godfrey` is a random true/false used only in the worked solution.
ANSWER TESTS: (a) `ta_1` = 1 - 6Σd²/504 rounded to 2 decimal places, accepted within 0.01. (b) `ta_2` is one fixed sentence ("there is a strong positive rank correlation ...", "... moderate negative ...", or "... no significant ..." by the sign of `ta_1`), compared with AlgEquiv, so only that exact string typed in quotes can score.
FEEDBACK: No feedback messages. The worked solution computes the coefficient from a rank table. For part (b) it has two consecutive blocks chosen by `godfrey`, so it always prints two interpretations: either "negative" then "positive", or "positive" then "zero", whatever the actual value.
KEYWORDS: ranking data; rank differences; Spearman's rank correlation formula; meaning of a positive or negative correlation, Spearman, rank correlation, ranks, correlation coefficient, interpretation, positive correlation, negative correlation, exam marks

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
