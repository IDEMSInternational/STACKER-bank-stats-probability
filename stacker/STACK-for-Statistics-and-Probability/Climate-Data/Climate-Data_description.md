GOAL: The student computes the monthly mean error of satellite sunshine estimates against station readings from a downloaded data set and judges which month agrees best.
DESCRIPTION: A button downloads a CSV of 30 years of monthly sunshine hours (columns `year`, `month`, `sunh`, `sunh_sat`) to analyse in R-Instat or another package. Part 1: the mean error (satellite minus station) for a named month, in a numerical box. Part 2: from a dropdown of the 12 months, the month whose mean bias shows the closest agreement.
STRUCTURE: Two parts shown together, marked independently (`prt1`, `prt2`); both use the same data set.
RANDOMIZATION: The month in part 1 is drawn from the 12. Station values are simulated as normal draws (Box-Muller from `rand(1.0)`) around fixed monthly means and SDs. Satellite values are station values plus a normal error with fixed monthly mean and SD.
ANSWER TESTS: Part 1: `ta1`, the mean of (satellite - station) over the 30 years of that month, within 1% relative tolerance. Part 2: the month with the smallest absolute bias.
FEEDBACK: Part 1: the right size with the wrong sign (station minus satellite) gets 0.5, with a reminder that mean error is estimate minus observation and the correct value to 2 dp. Part 2: choosing the month with the largest absolute bias gets 0 with an explanation that closest means a bias near zero. There is no worked solution.
KEYWORDS: bias and mean error, estimates minus observations, grouping data by month, statistics software such as R-Instat, mean error, bias, satellite data, station data, sunshine hours, climate data, R-Instat, data analysis

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
