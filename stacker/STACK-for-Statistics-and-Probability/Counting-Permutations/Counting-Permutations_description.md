GOAL: The student counts the distinct arrangements of a word with repeated letters, dividing n! by the factorial of each letter's count.
DESCRIPTION: The student finds the number of permutations of one word: LOOK, GOOGLE, ENGINE, INTERNET or RESEARCH. One algebraic box; decimals are forbidden.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `K` is drawn from {4, 6, 8, 9}. 4 gives LOOK; 6 gives GOOGLE or ENGINE (via `a2`); 8 gives INTERNET; 9 gives RESEARCH, which has 8 letters, so `K` = 9 is only a case label.
ANSWER TESTS: The keys are LOOK 4!/2! = 12, GOOGLE or ENGINE 6!/(2!2!) = 180, INTERNET 8!/(2!2!2!) = 5040 and RESEARCH 8!/(2!2!) = 10080, each accepted in any equivalent form.
FEEDBACK: No mistakes are recognised. The worked solution lists each distinct letter with its count, then gives the formula and its value for the chosen word.
KEYWORDS: permutations with repeated objects; factorial; multinomial coefficient, permutations, repeated letters, arrangements, word, factorial, multinomial, counting

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
