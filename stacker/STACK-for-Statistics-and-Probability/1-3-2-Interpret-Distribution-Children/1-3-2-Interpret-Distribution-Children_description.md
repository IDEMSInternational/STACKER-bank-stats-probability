GOAL: Read the shape of a stacked dot plot of children's heights and pick the practical conclusion it supports.
DESCRIPTION: The student sees a stacked dot plot (JSXGraph) of the heights of {@n@} children (90 to 130) and is asked what they would conclude from the shape. One radio-button choice offers five conclusions: nothing stands out beyond a reasonable spread; one height may have been recorded wrongly; there may be two groups, perhaps two age groups; most are fairly tall with a few shorter; most are fairly short with a few taller. The placeholder line "This would be the question about the data" also shows.
STRUCTURE: One part, one tree.
RANDOMIZATION: Heights start at `dat_min` (130 to 139) and span 20 to 29 cm, in 1 cm bins. Five data sets are built (normal, bimodal, right-skewed, left-skewed, normal with the top value multiplied by 1.3); a random permutation picks the one shown, named by `dist_type`. The options are shuffled.
ANSWER TESTS: The one option matching `dist_type` is right.
FEEDBACK: Right scores 1. For a skewed plot, choosing "recorded wrongly" scores 0.2 with a message that the extreme values are still within a reasonable range. Other wrong choices score 0 with no message. The general feedback is one sentence describing the shape shown.
KEYWORDS: shapes of distributions: symmetric, left and right skew, bimodal, outliers, distribution shape, skewness, bimodal, outlier, stacked dot plot, children heights

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
