GOAL: The student applies Bayes' theorem to find the probability that a person has a rare disease given a positive test.
DESCRIPTION: A test is correct d% of the time: positive with probability d/100 for someone who has the disease and negative with probability d/100 for someone who does not. A random person has the disease with probability p. Given a positive test, the student finds P(A|B), exactly or to 4 decimal places, in one box.
STRUCTURE: One box (`ans1`) with one tree (`prt1`).
RANDOMIZATION: `dis_test` d is a whole number from 51 to 98, and `pos_res` = `neg_res` = d/100. `hav_dis` p is 1/1000 to 9/1000.
ANSWER TESTS: The key `ta` = p·d / (p·d + (1 − p)(1 − d)), an exact fraction. Full marks for any algebraically equivalent answer, or for a decimal correct to exactly 4 decimal places.
FEEDBACK: An answer within 0.00005 of the key but not given to 4 dp gets 0.5 with "correct answer but too many decimal places". Otherwise 0; penalty 0.1. The worked solution states Bayes' formula, substitutes the values and gives the exact fraction.
KEYWORDS: conditional probability; Bayes' theorem; law of total probability; false positives, Bayes theorem, medical test, positive result, rare disease, prevalence, false positive, conditional probability

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
