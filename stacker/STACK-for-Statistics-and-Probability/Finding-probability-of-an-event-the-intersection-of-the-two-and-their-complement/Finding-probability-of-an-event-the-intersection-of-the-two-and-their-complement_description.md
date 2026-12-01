GOAL: Use complements, intersections and the addition rule to find unknown probabilities of two events from P(D), P(C and D) and the probability of neither.
DESCRIPTION: The student is given \(p(D)\), \(p(C\cap D)\) and \(p(C^C\cap D^C)\) as two-place decimals and finds (a) \(p(C^C\cap D)\), (b) \(p(C)\) and (c) \(p(C\cap D^C)\). Three algebraic boxes.
STRUCTURE: Three parts shown together, each with its own tree (`prt1` to `prt3`). Part (c) uses the value of (b), but it is marked against the key, not the student's (b).
RANDOMIZATION: `p_cnd` is 0.10 to 0.19; `p_d` and `p_c` are each `p_cnd` plus 0.10 to 0.39; the probability of neither is 1 minus their union, rounded to two places (always at least 0.03).
ANSWER TESTS: (a) `ta1` = P(D) - P(C and D); (b) `ta2` = 1 - P(neither) - P(D) + P(C and D); (c) `ta3` = `ta2` - P(C and D). Each is rounded to two decimal places and matched by equivalence.
FEEDBACK: (a) adding the probability of neither to P(D) scores 0 with a reminder of what \(C^C\cap D\) means; (b) giving 1 - P(D) scores 0 with a message; (c) a check meant for confusing \(C\cap D^C\) with \(C^C\cap D\), which never matches. Penalty 0.1. The worked solution derives each answer: (a) by subtraction, (b) through the union as 1 minus the probability of neither (De Morgan), (c) by subtraction.
KEYWORDS: complement of an event; intersection of events; addition rule for a union; De Morgan's law for complements, probability, complement, intersection, union, De Morgan, events, neither

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
