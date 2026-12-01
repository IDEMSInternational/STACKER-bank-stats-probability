GOAL: The student counts the ways to choose given numbers of three kinds of sweets by multiplying the separate combinations.
DESCRIPTION: A boy selects t toffees, c chestnuts and b berries from a jar containing T toffees, C chestnuts and B berries. The student gives the number of selections as an integer (or an expression; decimals are forbidden) in one algebraic box.
STRUCTURE: One part, one box, one tree (`prt1`).
RANDOMIZATION: `toffee` is from 2 to 6, and `total_toffs` = `toffee` + 3. `chestnut` is from 1 to 5 and `chestnuts` from 5 to 9; `berries` is from 2 to 5 and `total_berries` from 6 to 10. Some values must differ from others, which appears to be only so the numbers look varied. Each chosen number never exceeds what is in the jar.
ANSWER TESTS: The answer is C(T,t)·C(C,c)·C(B,b), accepted in any equivalent form (for example `binomial(8,5)*...`).
FEEDBACK: No mistakes are recognised: anything else gets 0. The worked solution explains each binomial coefficient and multiplies them.
KEYWORDS: combinations, binomial coefficients, multiplication principle for independent choices, combinations, choose, binomial coefficient, counting, multiplication principle, selection

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
