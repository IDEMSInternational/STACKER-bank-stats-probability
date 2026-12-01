GOAL: Apply the conditional probability formula to equally likely outcomes: the chance that a card has a given number, given its colour.
DESCRIPTION: A deck has a stated number of colours, each with cards numbered 1 to a stated maximum. A card is drawn; given that it is a named colour, the student gives the probability that it shows a named number. One algebraic box that refuses decimals, so the answer is a fraction.
STRUCTURE: One part, one tree (`prt1`).
RANDOMIZATION: `num_colors` is 3 to 6, `num_suit` (cards per colour) 10 to 14, `color` one of blue, red, yellow, green, pink, and `number` 1 to `num_suit`.
ANSWER TESTS: The key `ta` is 1/`num_suit`, in any equivalent form.
FEEDBACK: The answer 1/`num_colors` (dividing by the probability of the number instead of the colour) scores 0 with a reminder of the formula P(A|B) = P(A and B)/P(B). Penalty 0.1. The worked solution writes the conditional probability as (1 over the total) divided by (cards per colour over the total) and simplifies.
KEYWORDS: conditional probability formula; equally likely outcomes; intersection of events, conditional probability, deck of cards, colour, given that, equally likely, card number

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
