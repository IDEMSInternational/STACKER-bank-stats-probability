GOAL: The student uses the definition of conditional probability to recover P(A and B) from P(A), P(B) and the sum P(A|B) + P(B|A).
DESCRIPTION: The student is given P[A], P[B] and the value of P[A|B] + P[B|A], all as fractions, and finds P[A ∩ B]. One algebraic box; the text asks for the answer to four decimal places or as a fraction.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: P(A and B), P(A and not B) and P(not A and B) are each drawn from {1/10, 2/10}. P(A), P(B) and the sum of the conditionals are built from them, so the answer `ta` is always 1/10 or 1/5 (8 variants).
ANSWER TESTS: The answer is `ta` (1/10 or 1/5). Node 0 (algebraic equivalence) gives full marks for any equivalent form. If that fails, a decimal given to exactly 4 decimal places that rounds to `ta` gets full marks (NumDecPlaces 4). Otherwise a value within 0.00005 of `ta` gets 0.5.
FEEDBACK: No specific mistakes are recognised and the tree has no feedback text. The worked solution writes each conditional as P[A ∩ B] divided by P(A) or P(B), adds them, and solves the linear equation for P[A ∩ B].
KEYWORDS: conditional probability, intersection of events, solving a linear equation, intersection, conditional probability, joint probability, two events, P(A given B), P(B given A)

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
