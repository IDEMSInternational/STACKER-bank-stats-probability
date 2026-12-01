GOAL: (none)
Source: stats-probability/top/STACK-for-Statistics-and-Probability/6-Filtering-to-Clean.xml (not stated)

DESCRIPTION: 3 parts: (1) one algebraic box; (2) one algebraic box; (3) 2 boxes (algebraic, dropdown). Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3)  (answer boxes: ans3, ans4)

RANDOMIZATION: - factor_info: [ ["ID", "Sequential index", [1, [], 0] ], ["Sex", "Option from list", [ ["Male", 0.5, ["M", "m", "male", "man"]], ["Female", 0.5, ["F", "f", "female", "woman", "fem", "femelle"]], rand_with_step(20,40,1) ]], ["Age", "Integer in range", [18, 65, 30, [2023-x], 1] ], ["Variety", "Option from list", [ ["New", 0.5, ["N", "n", "new", "Nouveau", "nouveau", "nouv."]], ["Traditional", 0.5, ["T", "t", "traditional", "Traditionnelle", "traditionnelle", "trad."]], rand_with_step(20,40,1) ]], ["Yield", "Normal distribution", [40000, 10000, [-x], 1] ] ]
- quest3_option: rand({"new", "traditional"})

ANSWER TESTS: Part 1: algebraic answer box; counts as right: within 0.50001 of the answer; right answer decimalplaces(mean_yield_correcting_errors,0)
Part 2: algebraic answer box; counts as right: within 0.00501 of the answer; right answer decimalplaces(mean_age_correcting_errors,2)
Part 3, box ans3: algebraic answer box; counts as right: any equivalent form; right answer tot_corr_names_count + alt_names_count[1] + alt_names_count[2] + alt_names_count[3] + alt_names_count[4] + alt_names_count[5]
Part 3, box ans4: dropdown answer box; counts as right: the right option

FEEDBACK: Part 1: mistake `mean(yield_list)`, scores 0; mistake `sum(yield_list[i],i,1,number_rows)`, scores 0; mistake `(sum(yield_list[i],i,1,number_rows)-first(sort(yield_list)))/100`, scores 0
Part 2: mistake `mean(age_list)`, scores 0; mistake `sum(age_list[i],i,1,number_rows)`, scores 0; mistake `(sum(age_list[i],i,1,number_rows)-last(sort(age_list)))/100`, scores 0; mistake `round(mean_age_correcting_errors)`, scores 0; mistake `round(mean_age_ignoring_errors)`, scores 0
Part 3: box ans3: mistake `corr_names_count[1]`, scores 0; box ans3: mistake `corr_names_count[1] + corr_names_count[2]`, scores 0
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
