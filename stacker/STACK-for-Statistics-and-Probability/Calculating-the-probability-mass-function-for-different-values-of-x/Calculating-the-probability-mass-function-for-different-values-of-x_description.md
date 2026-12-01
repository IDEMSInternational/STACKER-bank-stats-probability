GOAL: The student builds the probability mass function of the number of defectives in a lot picked at random from six lots.
DESCRIPTION: A table shows the number of defective components (0, 1 or 2) in each of six lots. The student fills a second table with f(x) = P(X = x) for x = 0, 1, 2: three numerical boxes, where decimals are forbidden, so each answer must be a fraction.
STRUCTURE: Three boxes in one table, each marked independently by its own tree (`prt1`, `prt2`, `prt3`).
RANDOMIZATION: `num_def_list` is six independent draws from {0, 1, 2}. The answers are the counts of each value divided by 6. Nothing ensures each value appears, so a probability can be 0.
ANSWER TESTS: `ta1`, `ta2`, `ta3` = count/6, accepted in any equivalent form. Decimals are refused at validation (forbid floats).
FEEDBACK: Each tree recognises the negative of its answer (0 marks, "a probability cannot be negative"). The worked solution defines X, gives f(0), f(1), f(2) in a table and interprets them as long-run frequencies.
KEYWORDS: discrete random variables, probability mass functions, relative frequency, equally likely outcomes, probability distribution, probability mass function, defective components, discrete random variable, relative frequency

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
