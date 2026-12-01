GOAL: (the authors' description, for now) This question requires the student to calculate the General Fertility Rate, Total Fertility Rate and Gross Reproductive Rate using provided data on female population across age groups and number of female birth.
Source: stats-probability/top/STACK-for-Statistics-and-Probability/BASIC-MEASURES-OF-FERTILITY_q1.xml (not stated)

DESCRIPTION: 5 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box; (4) one algebraic box; (5) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 
(4) 
(5) 

RANDOMIZATION: - age: integer 4..6
- age_group1: integer 13..17 step 1
- fem_pop1: integer 10..100 step 5
- fem_pop2: integer 10..100, not fem_pop1
- fem_pop3: integer 10..100, not fem_pop1, fem_pop2
- fem_pop4: integer 10..100, not fem_pop1, fem_pop2, fem_pop3
- fem_pop5: integer 10..100, not fem_pop1, fem_pop2, fem_pop3, fem_pop4
- fem_pop6: integer 10..100, not fem_pop1, fem_pop2, fem_pop3, fem_pop4, fem_pop5
- fem_pop7: integer 10..100, not fem_pop1, fem_pop2, fem_pop3, fem_pop4, fem_pop5, fem_pop6
- fem_birth1: integer 100..7000 step 50
- fem_birth2: integer 100..7000, not fem_birth1
- fem_birth3: integer 100..7000, not fem_birth1, fem_birth2
- fem_birth4: integer 100..7000, not fem_birth1, fem_birth2, fem_birth3
- fem_birth5: integer 100..7000, not fem_birth1, fem_birth2, fem_birth3, fem_birth4
- fem_birth6: integer 100..7000, not fem_birth1, fem_birth2, fem_birth3, fem_birth4, fem_birth5
- fem_birth7: integer 100..7000, not fem_birth1, fem_birth2, fem_birth3, fem_birth4, fem_birth5, fem_birth6
- num_female_birth: round(total_fem_birth*(0.4+rand(0.2)))

ANSWER TESTS: Part 1: algebraic answer box; counts as right: within 0.01 of the answer; right answer decimalplaces(((fem_birth3/fem_popt3)*1000),4)
Part 2: algebraic answer box; counts as right: within 0.01 of the answer; right answer decimalplaces(((fem_birth5/fem_popt5)*1000),4)
Part 3: algebraic answer box; counts as right: any equivalent form; right answer decimalplaces((total_fem_birth/(total_fem_pop*100))*1000,4)
Part 4: algebraic answer box; counts as right: any equivalent form; right answer decimalplaces((gg/1000),4)
Part 5: algebraic answer box; counts as right: any equivalent form; right answer decimalplaces(((num_female_birth/total_fem_birth)*ta2),4)

FEEDBACK: Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
