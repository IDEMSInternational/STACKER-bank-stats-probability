GOAL: The student uses the law of total probability and Bayes' theorem on a product-review scenario.
DESCRIPTION: Products are highly successful, moderately successful or poor with given percentages, and each type gets a good review with a given percentage. In three boxes, each to 3 decimal places, the student finds (a) P(G), the probability of a good review; (b) P(H|G); (c) P(H|G').
STRUCTURE: Three parts shown together. (b) and (c) use P(G) from (a), but each is marked against its own key with no follow-through.
RANDOMIZATION: Good-review rate for poor products `C` 10 to 30 in steps of 5; for moderate `B` = C + 10 to 30 in steps of 5; for high `A` = B + 10 to 30 in steps of 5. Shares of highly and moderately successful products are 10 to 39% each; poor products take the rest.
ANSWER TESTS: Each key is the exact value rounded to 3 decimal places: `ta_1` = sum of P(type) x P(G|type); `ta_2` = P(G|H)P(H)/P(G); `ta_3` = (1 - P(G|H))P(H)/(1 - P(G)). Node 0 needs the 3-place value; node 1 accepts anything within 0.0005.
FEEDBACK: The exact 3-place value gets 1. A value within 0.0005 that is not that value, for example more decimal places, gets 0.5 with "without considering the expected number of decimal places". Otherwise 0. Penalty 0.1 per wrong try. The worked solution writes out the total-probability sum and the two Bayes fractions, dividing by the rounded P(G).
KEYWORDS: law of total probability, conditional probability, Bayes' theorem, complements, Bayes theorem, total probability, conditional probability, product reviews, posterior probability, complement

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
