GOAL: Use the addition and complement rules to find unions and intersections involving an event and the complement of another.
DESCRIPTION: The student is given \(P(A)\), \(P(B)\) and \(P(A\cap B)\) as decimals and finds (a) \(P(A\cup B)\), (b) \(P(B^C)\), (c) \(P(A\cap B^C)\) and (d) \(P(A\cup B^C)\). Four numerical boxes.
STRUCTURE: Four parts shown together, each with its own tree (`prt1` to `prt4`), marked independently.
RANDOMIZATION: `p_anb` is 0.1 to 0.4; `p_a` is `p_anb` plus 0.2 or 0.3; `p_b` is `p_anb` plus 0.1 or 0.2. The union never exceeds 0.9.
ANSWER TESTS: (a) `ta1` = P(A) + P(B) - P(A and B); (b) `ta2` = 1 - P(B); (c) `ta3` = P(A) - P(A and B); (d) `ta4` = P(A) + 1 - P(A or B), which equals 1 - P(B) + P(A and B). Each rounded to two decimal places and matched by equivalence.
FEEDBACK: Each part checks common slips, all scoring 0 with a message: (a) adding the intersection, or adding P(A) and P(B) only; (b) P(A or B) - P(B); (c) P(A) + P(A and B), or all of P(A); (d) P(A) + P(A or B), P(A) + P(B), and P(A) + P(not B) without removing the overlap. Penalty 0.1. The worked solution gives a rule and the computation for each part.
KEYWORDS: addition rule for a union; complement rule; intersection with a complement; union with a complement, probability, union, intersection, complement, addition rule, events, Venn

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
