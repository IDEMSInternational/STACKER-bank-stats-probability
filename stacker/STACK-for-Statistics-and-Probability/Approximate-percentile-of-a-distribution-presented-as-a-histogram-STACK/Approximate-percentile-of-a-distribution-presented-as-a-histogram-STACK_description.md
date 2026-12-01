GOAL: The student estimates the 75th percentile of a data set from its histogram by accumulating bar areas.
DESCRIPTION: A JSXGraph histogram of 100 plant heights is shown, with six classes of width 1 cm and class boundaries labelled on the x-axis. Bars are scaled so the tallest has height 5, with faint guide lines but no frequency labels. The student types an estimate of the 75th percentile in cm in one numerical box.
STRUCTURE: One part.
RANDOMIZATION: The first class centre `xstart` is a whole number 4 to 11, giving boundaries from xstart - 0.5 to xstart + 5.5. 100 heights are drawn from a normal distribution with mean xstart + 2.5 and sd 1.2 (Box-Muller, 3 decimal places), and values outside the range are moved to its edges. The bar heights come from these data.
ANSWER TESTS: The key `ta` is the sample 75th percentile of the raw data, interpolated at position 75.25. Within 4% relative error gets full marks.
FEEDBACK: Within 4%: 1, "Great estimation." Within 7%: 0.5, "Good estimation, but you could be improved." Otherwise 0, "Your estimate is not close enough." Penalty 0.1 per wrong try. The general feedback explains accumulating bar areas to 75% and gives the percentile to 1 decimal place.
KEYWORDS: histograms, percentiles and quartiles, cumulative proportion, interpolation within a class, histogram, percentile, 75th percentile, upper quartile, estimate, plant heights, cumulative area

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
