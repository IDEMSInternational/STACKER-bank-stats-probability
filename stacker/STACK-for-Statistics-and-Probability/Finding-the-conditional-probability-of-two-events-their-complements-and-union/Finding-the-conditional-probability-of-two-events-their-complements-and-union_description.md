GOAL: From P(A), P(B) and P(A and B), find the union and three conditional probabilities, one of them complemented and one conditioned on a complement.
DESCRIPTION: The student is given \(P(A)\), \(P(B)\) and \(P(A\cap B)\) as decimals and finds, to two decimal places, (a) \(P(A\cup B)\), (b) \(P(B|A)\), (c) \(P((A|B)^C)\), read as 1 - P(A|B), and (d) \(P(A|B^C)\). Four numerical boxes.
STRUCTURE: Four independent parts shown together, each with its own tree (`prt1` to `prt4`).
RANDOMIZATION: `p_anb` is 0.1, 0.2 or 0.3; `p_a` is `p_anb` plus 0.2 or 0.3; `p_b` is `p_anb` plus 0.1 or 0.2.
ANSWER TESTS: (a) `ta1` = P(A) + P(B) - P(A and B); (b) `ta2` = P(A and B)/P(A); (c) `ta3` = 1 - P(A and B)/P(B); (d) `ta4` = (P(A) - P(A and B))/(1 - P(B)). Each is rounded to two decimal places and matched by equivalence, so the exact rounded value is needed.
FEEDBACK: (a) adding the intersection instead of subtracting it, and adding P(A) and P(B) only, each score 0 with a hint giving the addition rule. (b) dividing by P(B) scores 0 with a hint. (c) intends to catch P(A|B) without the 1 minus, but tests an undefined name. (d) dividing by P(B) instead of 1 - P(B) scores 0 with a hint. Penalty 0.1. The worked solution derives each answer with the variant's numbers.
KEYWORDS: addition rule for a union; conditional probability formula; complement rule; probability of an event without another, conditional probability, union, complement, intersection, addition rule, given, events

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
