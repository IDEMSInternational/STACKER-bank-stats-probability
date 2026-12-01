GOAL: The student counts the distinct arrangements of three words: one with all letters different, one with a letter twice, and one with a letter three times.
DESCRIPTION: Three parts, each asking how many different "words" can be made by rearranging the letters of a given word of 6 to 8 letters: (1) all letters distinct (e.g. kitchen), (2) one letter twice (e.g. freedom), (3) one letter three times (e.g. goggles). Each has an algebraic box; decimals are forbidden.
STRUCTURE: Three independent parts shown together, each with its own tree (`prt1`, `prt2`, `prt3`).
RANDOMIZATION: For each part, a length is drawn from 6, 7 and 8, then one of four words of that length from a fixed list (part 2: twelve, thirty, future, africa, perfect, america, freedom, seventy, fourteen, american, mountain, strength; part 3: eleven, canada, bubble, mirror, warrior, weekend, between, goggles, business, syllable, virginia, envelope).
ANSWER TESTS: n!, n!/2 and n!/6 respectively, each accepted in any equivalent form. All 36 words fit their pattern.
FEEDBACK: No mistakes are recognised. Each tree's second node compares 1 with 1 and scores 0, so it only ends the marking. The worked solution explains dividing by 2! or 3! for the repeated letter, naming it (`letter2`, `letter3`).
KEYWORDS: permutations; factorial; arrangements with repeated letters, permutations, repeated letters, arrangements, words, factorial, counting, duplicates

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
