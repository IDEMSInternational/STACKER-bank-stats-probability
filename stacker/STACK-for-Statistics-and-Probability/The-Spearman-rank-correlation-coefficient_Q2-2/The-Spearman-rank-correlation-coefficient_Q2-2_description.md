GOAL: Compute Spearman's rank correlation for eight pairs of marks and say in words what it shows.
DESCRIPTION: A table gives eight students' Mathematics and Physics marks. (a) The student computes Spearman's coefficient ρ to 2 decimal places in an algebraic box. (b) They are asked to interpret the coefficient, also in an algebraic box (40 wide).
STRUCTURE: Two parts shown together, marked by `prt1` and `prt2`. Part (b) is keyed from the sign of the true coefficient, not from the student's part (a).
RANDOMIZATION: Eight distinct Mathematics marks from 30..80 and eight distinct Physics marks from 30..60, so there are no ties. The ranks, Σd² and the coefficient are computed in the code. `aa` is a random true/false used only in the worked solution.
ANSWER TESTS: (a) `ta_1` = 1 - 6Σd²/504 rounded to 2 decimal places, accepted within 0.01. (b) `ta_2` is a fixed sentence: "there is a strong positive rank correlation ..." when `ta_1` > 0, "... moderate negative ..." when < 0, "... no significant ..." when 0. It is compared with AlgEquiv, so only that exact string, typed in quotes word for word, can score.
FEEDBACK: No feedback messages. The worked solution builds the rank table from the data and computes the coefficient. For part (b) it picks one of two interpretations according to `aa`, which is drawn at random and has nothing to do with the sign of the coefficient. Penalty 0.1.
KEYWORDS: ranking data; rank differences; Spearman's rank correlation formula; meaning of a positive or negative correlation, Spearman, rank correlation, ranks, correlation coefficient, interpretation, positive correlation, negative correlation, exam marks

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
