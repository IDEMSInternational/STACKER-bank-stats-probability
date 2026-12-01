GOAL: The student applies exponential decay with a given half-life to find how much carbon-14 remains after a time, and the age of an object from the fraction remaining.
DESCRIPTION: The text introduces carbon dating and states a half-life. The student answers two algebraic boxes: (1) how many grams of carbon-14 remain from N0 g after t years; (2) the age of an artifact that has gone from N0 g to N0/10 g, rounded to the nearest hundred years.
STRUCTURE: Two independent parts on one page.
RANDOMIZATION: The half-life `carbon_age` is drawn from 1730, 2730, ..., 7730; `carbon_gram_originally` from 100 to 500 in steps of 50 (the artifact now holds a tenth of it); `time_yr` from 20 to 70 in steps of 10.
ANSWER TESTS: Part 1: N0·e^(-(ln 2/half-life)·t) rounded to 2 decimal places, compared by exact equivalence (no tolerance). Part 2: the age rounded to the nearest year and then to 2 significant figures, compared exactly; decimals are refused.
FEEDBACK: Right/wrong only. A worked solution derives k = ln 2/half-life, evaluates the remaining amount, sets up the equation for the age and states the rounded age.
KEYWORDS: exponential decay; half-life and decay constant; logarithms to solve for time; rounding, radiocarbon dating, carbon-14, half-life, exponential decay, decay constant, logarithm, age of artifact

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
