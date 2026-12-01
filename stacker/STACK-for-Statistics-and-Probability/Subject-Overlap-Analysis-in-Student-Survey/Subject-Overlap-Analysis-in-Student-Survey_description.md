GOAL: Use inclusion-exclusion for three sets to find how many students in a survey study all three subjects.
DESCRIPTION: The student is told the total number of students surveyed, how many study Mathematics, Physics and Chemistry, how many study each pair (Mathematics and Physics, Physics and Chemistry, Chemistry and Mathematics) and how many study none of them. They type one whole number: how many study all three. One algebraic box.
STRUCTURE: One part, one box, marked by `prt1`.
RANDOMIZATION: The seven regions of the Venn diagram are drawn in steps of 10: `a1` from 40..70, `a2` from 10..30, `a3` from 30..50, `a4` from 20..50, `a5` (all three) from 20..60, `a6` and `a7` from 10..30. The "none" count `a8` is `a5`-10. The totals, single counts and pairwise counts are built from these regions, so the data always fit together and the answer is always `a5`.
ANSWER TESTS: The right answer is `ta` = `a5`, accepted in any equivalent form (AlgEquiv). Decimals are forbidden.
FEEDBACK: None beyond right or wrong. The worked solution draws a three-set Venn diagram with JSXGraph, lists the given counts, finds n(M ∪ P ∪ C) as the total minus "none", then solves the inclusion-exclusion formula for the triple intersection. Penalty 0.1.
KEYWORDS: Venn diagrams with three sets; inclusion-exclusion principle; complement of a union, Venn diagram, three sets, inclusion-exclusion, intersection, union, complement, survey, counting

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
