GOAL: Count selections with combinations: the number of presentation teams from a group of men and women under conditions on how many men or women are in it.
DESCRIPTION: A work group has a given number of men and women, and a presentation team of a given size is chosen. The student counts the teams with (1) exactly one man, (2) exactly two men, (3) at most three men, (4) at least two men and at least two women. Four algebraic boxes that refuse decimals; whole-number answers.
STRUCTURE: Four independent parts shown together, each with its own tree (`prt1` to `prt4`).
RANDOMIZATION: `men` and `women` are each 6 to 10; the team size `numtot` is 5 to 7 (`nummen` 3 or 4, plus 2 or 3).
ANSWER TESTS: (1) `ta1` = C(men,1)·C(women,numtot-1); (2) `ta2` = C(men,2)·C(women,numtot-2); (3) `ta3` = the sum for 0 to 3 men; (4) `ta4` = C(women,2)·C(men,2)·C(total-4,numtot-4). Each in any equivalent form, so an unevaluated expression such as binomial(8,2)*binomial(7,4) is also accepted.
FEEDBACK: No mistake is recognised. Each tree's second node always fires and shows a worked solution for that part, after right and wrong answers alike. There is no general feedback. Penalty 0.1.
KEYWORDS: combinations; multiplication principle; adding disjoint cases; at most and at least conditions, combinations, binomial coefficient, counting, selection, team, men and women, at most, at least

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
