GOAL: Appears intended to have the student use Bayes' theorem to find P(B|A) from P(A|Bᶜ), P(A) and P(Bᶜ).
DESCRIPTION: The student is given P(A|Bᶜ), P(A) and P(Bᶜ) as decimals and asked for P(B|A), to 1 decimal place where needed, in one box that takes a number.
STRUCTURE: One box (`ans1`) with one tree (`prt1`).
RANDOMIZATION: P(A|Bᶜ) (`p_a_b_prime`) is 0.2 to 0.8, P(A) (`p_a`) 0.1 to 0.5 and P(Bᶜ) (`p_b_prime`) 0.1 to 0.3, each in steps of 0.1, drawn independently.
ANSWER TESTS: The key `ta1` is `sol1` = P(Bᶜ)P(A|Bᶜ) / (P(Bᶜ)P(A|Bᶜ) + P(B)(1 − P(A|Bᶜ))), rounded to 1 decimal place (an integer if it rounds to one). Full marks for an answer algebraically equivalent to `ta1`, or to the exact fraction of `sol1`.
FEEDBACK: An answer within 0.01 of `ta1` that is not exact gets 0.5 with a note to give the answer to 1 dp. Otherwise 0. Penalty 0. The worked solution sets out the same formula and the rounded result.
KEYWORDS: conditional probability; Bayes' theorem; law of total probability; complementary events, conditional probability, Bayes theorem, complement, total probability, events, reverse conditional

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
