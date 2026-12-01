GOAL: (none)
Source: stats-probability/top/STACK-for-Statistics-and-Probability/Estimating-standard-deviation-of-data-presented-as-a-dotplot-2.xml (not stated)

DESCRIPTION: One part, with one numerical box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Single part

RANDOMIZATION: - mean1: integer 100..200
- aa: one of -1, 0, 1
- mean2: mean1+(rand(11)+5)*aa
- sd1: integer 5..9
- bb: one of 1/3, 1/2, 1, 2, 3
- ds1: integer 30..99
- dun1: makelist(round(float(float((mean1)+(sd1)*sqrt(-2*log(1-rand(1.0)))*cos(2*%pi*rand(1.0))))),i,1,ds1)
- var1: integer 2..51

ANSWER TESTS: numerical answer box; counts as right: within 10% of the answer; right answer dispdp(m1,1)

FEEDBACK: Marking: penalty 0.1
