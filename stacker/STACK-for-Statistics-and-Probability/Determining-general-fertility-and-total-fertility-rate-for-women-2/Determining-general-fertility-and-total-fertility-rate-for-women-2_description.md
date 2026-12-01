GOAL: The student computes a female gross reproduction rate for 1000 women from births by age group and a sex ratio at birth.
DESCRIPTION: A table gives the number of children born to 1000 women in seven five-year age groups and the total; the male : female ratio of births is given. A note states that the counts are the children born while the women passed through the age groups. The student finds the gross reproduction rate to 4 decimal places, in one box.
STRUCTURE: One box (`ans1`) with one tree (`prt1`).
RANDOMIZATION: The first age `age_group1` is 14, 15 or 16, and the groups are five years wide. `male_ratio` is 40 to 60 and `female_ratio` is 100 minus it. The seven birth counts are 10 to 500 in steps of 10; `total_women` is fixed at 1000.
ANSWER TESTS: The key `grr` = total births × `female_ratio`/100 / 1000, rounded to 4 dp (in fact exact). Full marks for an answer algebraically equivalent to it or to the exact fraction.
FEEDBACK: Full marks come with a "well done" line (for 4 dp or for exact form). An answer within 0.00001 of the key gets 0.5 with no message; otherwise 0. Penalty 0.1. The worked solution adds a column of female births per group, the total and the GRR calculation.
KEYWORDS: demography; gross reproduction rate; sex ratio at birth; proportions, gross reproduction rate, GRR, female births, sex ratio, fertility, demography, reproduction

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
