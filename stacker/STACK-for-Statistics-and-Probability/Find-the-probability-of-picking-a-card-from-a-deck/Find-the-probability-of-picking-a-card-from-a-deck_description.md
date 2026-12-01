GOAL: Find a classical probability with a standard 52-card deck: the chance of drawing a number card below a given value.
DESCRIPTION: The student is asked the probability of picking a number less than a given value (2 to 9) from a deck of cards, to two decimal places. One numerical box.
STRUCTURE: One part, one tree (`prt1`).
RANDOMIZATION: `xx` is an integer from 2 to 9.
ANSWER TESTS: The key `ta` is 4 times (`xx` - 2) over 52, rounded to two decimal places, so aces are not counted as numbers and `xx` = 2 gives 0. The tree uses the LowestTerms test, which checks only that the answer is in lowest terms and does not compare it with the key, so any number appears to get full marks.
FEEDBACK: None beyond right or wrong; no worked solution. Penalty 0.1.
KEYWORDS: classical probability; composition of a standard deck of cards; rounding to two decimal places, probability, deck of cards, playing cards, number card, classical probability, 52 cards

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
