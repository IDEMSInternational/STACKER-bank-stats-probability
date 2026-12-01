GOAL: (none)
Source: stats-probability/top/STACK-for-Statistics-and-Probability/Calculating-the-combined-mean-and-standard-deviation-for-two-datasets-presented.xml (not stated)

DESCRIPTION: 2 parts: (1) one algebraic box; (2) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 

RANDOMIZATION: - mean1: integer 10..59
- aa: one of -1, 0, 1
- mean2: mean1+(rand(11)+5)*aa
- sd1: integer 5..9
- bb: one of 1/3, 1/2, 1, 2, 3
- ds1: integer 30..99
- dun1: makelist(round(float(float((mean1)+(sd1)*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0))))),i,1,ds1)
- dun2: makelist(round(float(float((mean2)+(sd2)*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0))))),i,1,ds2)

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer mean(dun1)
Part 2: algebraic answer box; counts as right: ; right answer round(float(sqrt(dun1+dun2)))

FEEDBACK: Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
