GOAL: (none)
Source: stats-probability/top/STACK-for-Statistics-and-Probability/Determing-and-comparing-the-average-yield-of-two-varieties.xml (not stated)

DESCRIPTION: 2 parts: (1) one algebraic box; (2) one radio box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2) 

RANDOMIZATION: - mean1: integer 100..200
- aa: one of -1, 0, 1
- mean2: mean1+(rand(11)+5)*aa
- sd1: integer 5..9
- bb: one of 1/3, 1/2, 1, 2, 3
- ds1: integer 30..99
- dun1: makelist(round(float(float((mean1)+(sd1)*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0))))),i,1,ds1)
- dun2: makelist(round(float(float((mean2)+(sd2)*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0))))),i,1,ds2)

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer combined_mean
Part 2: radio answer box; counts as right: the right option

FEEDBACK: Marking: penalty 0.1
