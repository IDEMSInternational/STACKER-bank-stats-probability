GOAL: Read ages from a stem-and-leaf diagram and find their range and the three quartiles.
DESCRIPTION: The student sees a stem-and-leaf diagram of the ages of people at a gambling facility: eight stems with 26 leaves in all, not sorted within some rows. They give the range (an algebraic box that refuses decimals), then \(Q_1\), \(Q_2\) and \(Q_3\) in three string boxes.
STRUCTURE: Four parts shown together, each with its own tree (`prt1` to `prt4`), marked independently.
RANDOMIZATION: The first stem `s_1` is 1 or 2 and the other stems follow on; the first leaf `l_1` is 1 or 2 and the other leaves are fixed offsets from it (`l_4` is always 0). The shape of the data never changes, and the range is always 75.
ANSWER TESTS: Range: `ta1` = maximum - minimum, any equivalent form. The quartiles are compared as text, ignoring spaces and case: `ta2` (for \(Q_1\)) is stem `s_4` with leaf `l_3+2`, `ta3` (for \(Q_2\)) is stem `s_3` with leaf `l_3`, `ta4` (for \(Q_3\)) is stem `s_5` with leaf `l_5`.
FEEDBACK: No mistake is recognised. Penalty 0.1. The worked solution explains the range as maximum minus minimum with the variant's values, then the quartiles by the (n+1)/2 position rule, but it treats the data as 27 values, says the median is `ta2`, calls `ta1` (the range) the first quartile and gives `ta3` as the third quartile.
KEYWORDS: stem-and-leaf diagrams; minimum and maximum; range; quartile positions in ordered data, stem and leaf, range, quartiles, median, ages, ordered data

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
