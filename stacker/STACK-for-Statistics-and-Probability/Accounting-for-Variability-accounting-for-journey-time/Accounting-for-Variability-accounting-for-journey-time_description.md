GOAL: (none)
Source: stats-probability/top/STACK-for-Statistics-and-Probability/Accounting-for-Variability-accounting-for-journey-time.xml (not stated)

DESCRIPTION: 3 parts: (1) one jsxgraph box; (2) one numerical box; (3) one numerical box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2)  (may use the answer of part 1: follow-through)
(3)  (may use the answer of part 1: follow-through)

RANDOMIZATION: - di: integer 1..7
- ti: integer 1..6
- ai: integer 1..7
- wi: one of 1, 1, 1, 2, 3
- ni: one of 1, 1, 1, 1, 1, 1, 2, 3, 4
- ri: integer 1..4
- noise: integer -5..5 step 1

ANSWER TESTS: Part 1: jsxgraph answer box; counts as right: within 0.5 of the answer; right answer [1, 2, 5]
Part 2: numerical answer box; counts as right: within 0.5 of the answer; right answer typical + dt + eff[5]
Part 3: numerical answer box; counts as right: other: at least the answer; right answer actual + 15

FEEDBACK: Part 3: mistake `actual + 60 >= ans3`, scores 0; mistake `1 = 1`, scores 0
Marking: penalty 0.1; follow-through
Solution and hints: worked solution shown after the attempt
