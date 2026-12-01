GOAL: (none)
Source: stats-probability/top/STACK-for-Statistics-and-Probability/Calculating-probabilities-for-a-continuous-Poisson-random-variable.xml (not stated)

DESCRIPTION: 3 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 

RANDOMIZATION: - num_elephants: integer 10..19
- num_regions: num_elephants+2+rand(10)
- num_close: integer 2..4

ANSWER TESTS: Part 1: algebraic answer box; counts as right: rounded to 2 decimal places; right answer dispdp(ta_1,2)
Part 2: algebraic answer box; counts as right: rounded to 2 decimal places; right answer dispdp(ta_2,2)
Part 3: algebraic answer box; counts as right: rounded to 2 decimal places; right answer dispdp(ta_3,2)

FEEDBACK: Part 1: mistake `1 = 1`, scores 0
Part 2: mistake `1 = 1`, scores 0
Part 3: mistake `1 = 1`, scores 0
Marking: penalty 0.1
