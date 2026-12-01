GOAL: (none)
Source: stats-probability/top/STACK-for-Statistics-and-Probability/test-Box-Plot-matched-with-dotplots.xml (not stated)

DESCRIPTION: 3 parts: (1) one algebraic box; (2) one algebraic box; (3) one algebraic box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 

RANDOMIZATION: - mean1: integer 10..14
- sd1: integer 2..4
- ds1: integer 100..999
- list: makelist(float(float((mean1)+(sd1)*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0)))),i,1,ds1)
- aa: rand(2.0)
- bb: rand(3.0)
- mean2: mean1+(rand(5)+10)*aa1
- list2: makelist(float(float((mean2)+(sd2)*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0)))),i,1,ds2)
- aa1: rand(3.0)
- bb1: rand(3.0)
- aa3: rand(4.0)
- bb3: rand(6.0)
- mean3: mean2+(rand(7)+10)*aa3
- list3: makelist(float(float((mean3)+(sd3)*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0)))),i,1,ds3)
- s_aa: one of -1, 0, 1
- s_bb: one of 1/3, 1/2, 1, 2, 3
- dun1: makelist(round(float(float((mean1)+(sd1)*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0))))),i,1,ds1)

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer ta1
Part 2: algebraic answer box; counts as right: ; right answer ta2
Part 3: algebraic answer box; counts as right: ; right answer ta3

FEEDBACK: Marking: penalty 0.1
