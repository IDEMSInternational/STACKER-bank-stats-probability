GOAL: The student finds the probability that the girls in a row of boys and girls sit together, by treating the girls as one block, and the complementary probability.
DESCRIPTION: The student is told `boys_seat` boys and `girls_seat` girls are seated in a row at random. They give (i) P(girls together) = g!(b+1)!/(b+g)! and (ii) P(girls separated) = 1 - (i), in two algebraic boxes, exactly or to 2 decimal places.
STRUCTURE: Two parts with one tree each, shown together. Part (ii) is the complement of part (i), but it is marked against the teacher's value.
RANDOMIZATION: `girls_seat` is 2 or 3, and `boys_seat` is that number plus 0 to 5.
ANSWER TESTS: Each tree accepts an exact equivalent first, then any value within 0.01 for full marks, so a 2-dp decimal is accepted.
FEEDBACK: A wrong answer scores 0 with the message "You have exceeded the expected number of decimal places required", whatever the error was. Penalty 0.1. The worked solution counts the arrangements, (b+1)·g!·b!, divides by (b+g)!, and takes the complement.
KEYWORDS: permutations; probability of an event; complementary events; treating a group as one block, seating arrangements, permutations, probability, girls together, block method, complement, row

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
