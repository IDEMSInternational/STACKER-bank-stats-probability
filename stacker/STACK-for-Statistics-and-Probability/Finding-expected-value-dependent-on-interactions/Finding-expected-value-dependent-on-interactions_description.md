GOAL: (none)
Source: stats-probability/top/STACK-for-Statistics-and-Probability/Finding-expected-value-dependent-on-interactions.xml (not stated)

DESCRIPTION: 3 parts: (1) one numerical box; (2) one numerical box; (3) one numerical box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 

RANDOMIZATION: - lightn_heatn: float(rand(10)/10 + 15+rand(10))
- lights_heatn: float(lightn_heatn + rand(10)/10 + 1 + rand(2))
- lightn_heats: float(lights_heatn + rand(10)/10 + 2 + rand(3))

ANSWER TESTS: Part 1: numerical answer box; counts as right: any equivalent form; right answer float(round(ta1*10)/10)
Part 2: numerical answer box; counts as right: any equivalent form; right answer lightn_heats
Part 3: numerical answer box; counts as right: other: greater than the answer; right answer ta1+ 5

FEEDBACK: Part 1: mistake `1 = 1`, scores 0
Part 2: mistake `1 = 1`, scores 0
Part 3: mistake `float(lights_heatn + rand(10)/10 + 2 + rand(3))`, scores 0; mistake `1 = 1`, scores 0
Marking: penalty 0.1
