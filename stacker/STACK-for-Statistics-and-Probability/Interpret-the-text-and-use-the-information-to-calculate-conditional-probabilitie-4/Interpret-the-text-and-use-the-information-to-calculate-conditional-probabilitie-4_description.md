GOAL: The student uses the law of total probability with a complement to find the chance that a random resident is admitted to an emergency ward.
DESCRIPTION: During an epidemic a given percentage of a town fell sick, and of every 100 sick people a given number need an emergency ward. The student gives the probability that a randomly chosen resident is admitted, to 2 decimal places, in one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: The percentage sick `aa` is 20 to 89; the number admitted per 100 sick `cc` is 10 to 29.
ANSWER TESTS: The answer is (aa/100)(cc/100) rounded to 2 decimal places; it must equal that rounded value (AlgEquiv), so an unrounded or differently rounded value is marked wrong.
FEEDBACK: Using the healthy share in place of the sick share, ((100-aa)/100)(cc/100) rounded, scores 0 with the message that P(A) and P(A^C) were swapped. The worked solution defines A = healthy and B = admitted, takes P(B|A) = 0, and applies the total probability rule.
KEYWORDS: conditional probability; complement of an event; law of total probability, total probability, conditional probability, epidemic, emergency ward, complement, multiplication rule

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
