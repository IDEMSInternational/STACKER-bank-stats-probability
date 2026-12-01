GOAL: Find conditional probabilities for the product of two fair dice, given that one die shows a stated value.
DESCRIPTION: Two fair dice are thrown and the product recorded. Given that one die shows a value d (2 to 5), the student finds (a) the probability that the product is exactly a given multiple of d and (b) the probability that it is more than a given number. Two numerical boxes that refuse decimals, so answers are fractions.
STRUCTURE: Two independent parts shown together, each with its own tree (`prt1`, `prt2`).
RANDOMIZATION: `one_die` is 2 to 5; `exact_product` is `one_die` times a number from 2 to 5; `more_than_product` is an integer from 2·`one_die`+1 to 4·`one_die`-1.
ANSWER TESTS: The conditioning set is the 11 outcomes with at least one die showing `one_die`. Part (a): the key `ta_1` is always 2/11. Part (b): `ta_2` counts the products in that set above the threshold, over 11. Both any equivalent form.
FEEDBACK: Part (a): the answer 12 scores 0 with a message about adding instead of multiplying; part (b): the answer 36 scores 0 with a message. Both messages refer to fixed numbers (a sum of 6, one die showing 2) rather than the variant's. Penalty 0.1. The worked solution states the conditional probability rule, shows the 6 by 6 table of products, and gives the two answers without counting them out.
KEYWORDS: sample space of two dice; conditional probability; restricting the sample space to outcomes containing a given value; products of dice scores, conditional probability, two dice, product, sample space, given that, fair dice

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
