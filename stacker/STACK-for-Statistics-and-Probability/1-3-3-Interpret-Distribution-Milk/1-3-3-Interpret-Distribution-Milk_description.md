GOAL: Read the shape of a stacked dot plot of a herd's milk fat content and pick the practical conclusion it supports.
DESCRIPTION: The student sees a stacked dot plot (JSXGraph) of the milk fat content of {@n@} cows (90 to 130), values roughly 2 to 4, and is asked what they would conclude from the shape. One radio-button choice offers five conclusions: nothing stands out; one cow's value may have been recorded wrongly; the cows split into two groups (age, breed or herd); most are fairly high with a few a fair bit lower; most are fairly low with a few a fair bit higher. The placeholder line "This would be the question about the data" also shows.
STRUCTURE: One part, one tree.
RANDOMIZATION: Raw values start at `dat_min` (40 to 49) and span 20 to 29; five data sets (normal, bimodal, right-skewed, left-skewed, normal with the top value multiplied by 1.5) are built, binned with width (range)/30 and divided by 20 for display. A random permutation picks the one shown (`dist_type`); the options are shuffled.
ANSWER TESTS: The one option matching `dist_type` is right.
FEEDBACK: Right scores 1. For a skewed plot, "recorded wrongly" scores 0.2 with a message that the extremes are within a reasonable range. Other wrong choices score 0 with no message. The general feedback is one sentence describing the shape. One test case checks the right answer.
KEYWORDS: shapes of distributions: symmetric, left and right skew, bimodal, outliers, distribution shape, skewness, bimodal, outlier, stacked dot plot, milk fat, cows

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
