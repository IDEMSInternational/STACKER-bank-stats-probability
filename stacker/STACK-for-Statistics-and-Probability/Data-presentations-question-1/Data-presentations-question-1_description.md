GOAL: The student reads frequencies off a histogram and adds them to count how many students scored below or above a given percentage.
DESCRIPTION: A JSXGraph histogram shows the number of students in five score classes 0-20, 20-40, 40-60, 60-80 and 80-100. The student answers two questions by typing a whole number: how many students scored below p% (p one of 20, 40, 60, 80), and how many scored above q% (q one of 40, 60, 80).
STRUCTURE: Two independent boxes, `ans1` and `ans2`, shown together, each with its own tree (`prt1`, `prt2`).
RANDOMIZATION: The class frequencies are drawn: `aa` 2 to 3, `bb` 3 to 5, `cc` 6 to 11, `dd` 4 to 8, `ee` 2 to 4. The cut-offs `quest_percent1` (20, 40, 60 or 80) and `quest_percent2` (40, 60 or 80) are drawn from lists.
ANSWER TESTS: `ans1` must be algebraically equivalent to the sum of the frequencies of the classes below `quest_percent1` (for example `aa`+`bb`+`cc` for 60); `ans2` to the sum of the classes above `quest_percent2` (for example `dd`+`ee` for 60). Decimals are refused.
FEEDBACK: No specific mistakes are recognised: 1 or 0 for each box, penalty 0.1 per wrong try. The worked solution explains how to read a histogram and gives the two answers.
KEYWORDS: histograms; frequency; cumulative counts, histogram, frequency, scores, students, reading a graph, cumulative frequency, data presentation

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
