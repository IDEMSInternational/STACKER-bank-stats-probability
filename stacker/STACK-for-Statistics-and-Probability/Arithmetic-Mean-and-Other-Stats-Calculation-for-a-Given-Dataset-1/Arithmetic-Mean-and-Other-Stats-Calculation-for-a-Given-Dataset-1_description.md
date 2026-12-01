GOAL: The student computes the mean, median, standard deviation and interquartile range of twenty numbers.
DESCRIPTION: A list of 20 positive integers is shown. In four numerical boxes the student gives (a) the mean, (b) the median, (c) the standard deviation, (d) the interquartile range, each to two decimal places where appropriate.
STRUCTURE: Four independent parts shown together, all on the same data.
RANDOMIZATION: Each of the 20 values is 1 + rand(1 + rand(500)), so values run from 1 to 501.
ANSWER TESTS: Each answer must match its value written to exactly 2 decimal places. When the exact value is a whole number, or has one decimal place, that shorter form is also accepted. (c) uses the population standard deviation (divide by n). (d) uses Maxima's quantile function for Q1 and Q3, which interpolates between ordered values.
FEEDBACK: 1 or 0 per part, no messages and no recognised mistakes. Penalty 0.1 per wrong try. The worked solution gives the sum and mean, describes the median as the mean of the 10th and 11th values, gives the population sd formula and value, and gives Q1, Q3 and their difference.
KEYWORDS: arithmetic mean, median of an even-sized set, population standard deviation, quartiles and interquartile range, rounding, mean, median, standard deviation, interquartile range, quartiles, summary statistics, raw data, rounding

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
