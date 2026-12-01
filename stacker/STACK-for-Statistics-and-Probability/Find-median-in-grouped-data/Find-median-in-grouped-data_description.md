GOAL: (the authors' description, for now) Given a table with grouped data and frequencies find the cumulative frequencies and find the median.
Source: stats-probability/top/STACK-for-Statistics-and-Probability/Find-median-in-grouped-data.xml (not stated)

DESCRIPTION: 5 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box; (4) one algebraic box; (5) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 
(4) 
(5) 

RANDOMIZATION: - aa: integer 10..209
- frequency_list: makelist(rand_with_step(2,20,2),5)

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer cf1+f2
Part 2: algebraic answer box; counts as right: any equivalent form; right answer cf2+f3
Part 3: algebraic answer box; counts as right: any equivalent form; right answer cf3+f4
Part 4: algebraic answer box; counts as right: any equivalent form; right answer cf4+f5
Part 5: algebraic answer box; counts as right: any equivalent form; right answer if ta_1=true then ta1 else median_height1

FEEDBACK: Part 5: mistake `lower_boundaries[i] + (median_cf - cf[i-1]) * class_widths[i] / frequencies[i]`, scores 0.5; mistake `lower_boundaries[i] + (median_cf - cf[i-1]) * class_widths[i] / frequencies[i]`, scores 0.25; mistake `decimalplaces(median_mistake,2)`, scores 0.25
Marking: penalty 0.1; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
