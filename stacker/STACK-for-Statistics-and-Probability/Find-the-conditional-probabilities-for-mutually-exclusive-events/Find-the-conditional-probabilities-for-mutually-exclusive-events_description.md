GOAL: Use the addition rule and the complement to find, from the probabilities of a hit with each of two shots and with both, the probability of missing both and of hitting only the first.
DESCRIPTION: A rifleman fires twice; the student is given the probability of a hit with the first shot, with the second, and with both (fractions such as 3/10). They find \(P(M)\), missing with both shots, and \(P(N)\), hitting with the first and missing with the second. Two numerical boxes that refuse decimals, so the answers are typed as fractions.
STRUCTURE: Two independent parts shown together, each with its own tree (`prt1`, `prt2`).
RANDOMIZATION: `prob_both` is 1/10 or 2/10; `prob_first` and `prob_second` are each `prob_both` plus 1/10 to 4/10. The union never exceeds 1, so \(P(M)\) is at least 0.
ANSWER TESTS: Part 1: `ta1` = 1 minus (first + second - both), any equivalent form. Part 2: `ta2` = first - both, any equivalent form.
FEEDBACK: Part 1: the answer 1 - P(both) scores 0 with a message that the complement of the union was needed. Part 2: giving P(both) scores 0 with a message; a third node checks first - both, which is the correct answer itself, so it never fires (and its message contradicts itself). Penalty 0.1. The worked solution names the events, writes P(M) = 1 - P(F or S) with the union computed from the given numbers, and P(N) = P(F) - P(both).
KEYWORDS: addition rule for the union of two events; complement of an event; probability of one event without the other, probability, union, complement, intersection, addition rule, target, shots

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
