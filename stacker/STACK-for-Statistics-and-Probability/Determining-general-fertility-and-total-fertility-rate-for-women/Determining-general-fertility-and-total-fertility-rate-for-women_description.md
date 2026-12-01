GOAL: The student computes a female gross reproduction rate from births by age group, a group of women and a sex ratio at birth.
DESCRIPTION: A table gives the number of children born to N women in seven age groups and the total; the male : female ratio of births is given (for example 45:55). The student finds the gross reproduction rate, the female births divided by the number of women, to 4 decimal places, in one box.
STRUCTURE: One box (`ans1`) with one tree (`prt1`).
RANDOMIZATION: The age-group width `age` is 5 to 9 and the first age `age_group1` 10 to 20; seven groups follow. `male_ratio` is 30 to 60 and `female_ratio` is 100 minus it. `total_women` is 1000 to 2000 in steps of 100. The seven birth counts are 10 to 500 in steps of 10.
ANSWER TESTS: The key `grr` = (total births × `female_ratio`/100) / `total_women`, rounded to 4 dp. Full marks for an answer algebraically equivalent to it, or for a decimal correct to exactly 4 dp.
FEEDBACK: Full marks come with "Well done for giving your answer correct to 4 decimal places". An answer within 0.00001 of the rounded key, but not matching otherwise, gets 0.5 with no message; otherwise 0. Penalty 0.1. The worked solution adds a column of female births per group, the total, the GRR calculation and a note that the births are those of the women over their whole passage through the age groups.
KEYWORDS: demography; gross reproduction rate; sex ratio at birth; proportions, gross reproduction rate, GRR, female births, sex ratio, fertility, demography, reproduction

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
