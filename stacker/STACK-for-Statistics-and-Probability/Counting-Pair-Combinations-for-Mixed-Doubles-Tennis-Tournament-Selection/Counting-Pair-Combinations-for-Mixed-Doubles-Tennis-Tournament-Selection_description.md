GOAL: The student counts the ways to form k man-woman pairs by choosing the men, choosing the women, then matching them.
DESCRIPTION: A team of k mixed pairs is selected from m men and w women. The student gives the number of ways in one algebraic box (decimals forbidden).
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `pairs` is from 2 to 5; `men` and `women` are each `pairs` + 1 to `pairs` + 3.
ANSWER TESTS: C(m,k)·C(w,k)·k!, accepted in any equivalent form.
FEEDBACK: C(m,k)·C(w,k), which forgets the k! matchings, gets 0 with a note that the selected men and women still have to be paired. The worked solution explains each factor.
KEYWORDS: combinations; factorial; multiplication principle, combinations, pairing, mixed doubles, tennis, team selection, multiplication principle, binomial coefficient, factorial

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
