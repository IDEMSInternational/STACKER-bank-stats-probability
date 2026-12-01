GOAL: (none)
Source: stats-probability/top/STACK-for-Statistics-and-Probability/Place-the-estimated-value-of-mode-in-stacked-dotplot.xml (not stated)

DESCRIPTION: 2 parts: (1) one jsxgraph box; (2) one jsxgraph box. Its values are drawn at random, so each student gets their own.

STRUCTURE: Numbered parts:
(1) 
(2) 

RANDOMIZATION: - mean1: integer 30..59
- sd1: (rand(0.3)+0.5)*mean1
- ds1: integer 50..99
- dunx: makelist(round(float(quantile_gamma(rand(1.0),aa,bb))),i,1,ds1)

ANSWER TESTS: Part 1: jsxgraph answer box; counts as right: within 10% of the answer; right answer mean(m3)
Part 2: jsxgraph answer box; counts as right: ; right answer maxfreq

FEEDBACK: Part 1: mistake `float(mean(dorx1))`, scores 0.5; mistake `mult_max = 1, where mult_max: if length(mode(dorx1))=1 then 0 else 1`, scores 0
Marking: penalty 0.1; partial credit for named mistakes
