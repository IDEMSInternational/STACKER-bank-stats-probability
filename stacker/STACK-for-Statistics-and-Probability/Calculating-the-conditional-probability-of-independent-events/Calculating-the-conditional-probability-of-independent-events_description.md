GOAL: The student uses the law of total probability to find the chance of receiving a 1 over a noisy binary channel.
DESCRIPTION: A channel sends 0s a% of the time and 1s (100-a)% of the time, and any symbol is distorted with probability c%. The student finds the probability that a 1 is received, to two decimal places, in one numerical box.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `aa` (percentage of 0s) is an integer from 20 to 89, `bb` = 100 - `aa`; `cc` (distortion percentage) is an integer from 1 to 5.
ANSWER TESTS: The answer `ta` is P(1|0)P(0) + P(1|1)P(1) = (cc/100)(aa/100) + (1-cc/100)(bb/100), rounded to 2 decimal places. Node 0 uses algebraic equivalence with this rounded value, with no tolerance, so only the exact 2-dp value is accepted.
FEEDBACK: Entering P(1 transmitted), `p_1`, gets 0 with a note that this is the probability a 1 is sent. The worked solution lists the given probabilities and evaluates the total-probability sum.
KEYWORDS: conditional probability, law of total probability, complements, total probability, noisy channel, binary transmission, conditional probability, error rate, received symbol

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
