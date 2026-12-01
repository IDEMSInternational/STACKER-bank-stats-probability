GOAL: Count a farm dataset into a fertiliser-by-variety frequency table with totals and decide whether the design is balanced.
DESCRIPTION: The student downloads a CSV of 99 farms, each listed with a crop variety (1-3) and a fertiliser (1-3). They fill a 3 × 3 table of counts (rows Fertiliser 1-3, columns Variety 1-3) with row and column totals: 15 small algebraic boxes, the grand total 99 being given. Then they answer "Is the data balanced?" with a Yes/No dropdown.
STRUCTURE: The table is marked as a whole by `prt1`; the balanced question by `prt2`. The two trees are independent.
RANDOMIZATION: `is_balanced` is drawn true or false. Balanced data have 11 farms in every cell. Unbalanced data start from 11 per cell and add four random changes of 0, 1 or 2 paired with their negatives, so the cells still sum to 99. The rows are shuffled.
ANSWER TESTS: Each cell and total must equal its key exactly. The balanced question's key is Yes when `is_balanced` is true, otherwise No.
FEEDBACK: `prt1`: all 15 values right scores 1; all nine cell counts right but a total wrong scores 0.5 with a note to check the totals; otherwise 0 with a note to count only farms with that variety and that fertiliser. `prt2`: right or wrong, with an explanation; when the data are unbalanced it quotes the largest and smallest cell. No worked solution. Penalty 0.1.
KEYWORDS: two-way frequency tables; row and column totals; balanced and unbalanced designs; factors and levels, frequency table, two-way table, balanced data, unbalanced, factors, crop variety, fertiliser, counts, experimental design

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
