GOAL: Read deviance, AIC and BIC figures for two rainfall models and judge which model is correct, which explains more variability, and which is better.
DESCRIPTION: The context is a thesis on modelling the chance of rain in Ghana, which compares Model A (no interaction) with Model B (a Markov term interacting with seasonality). Analysis-of-deviance tables give degrees of freedom and deviance (accounted for, residual, total) for each model. Three dropdowns: (1) which is the correct model (A, B, Neither); (2) which accounts for more variability (A, B, It depends); (3) after a table of parameters, AIC and BIC, which model performs better (A, B, It depends).
STRUCTURE: Three independent parts shown together, each with its own tree (`prt1`, `prt2`, `prt3`).
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: (1) "Neither". (2) "B" (smaller residual deviance: 12911 against 13015). (3) "It depends": AIC favours B (12951 against 13036), BIC favours A (13092 against 13106).
FEEDBACK: (1) Right or wrong, the message says that no model is "correct". (2) Choosing A gets a note to look for the smallest residual deviance; "It depends" gets a note that B's residual deviance is smaller. (3) The right answer gets a long explanation of AIC against BIC and of the author's preference for BIC (so Model A); A and B both get a note that the answer depends on the research objectives, with the same explanation. Penalty 0.1.
KEYWORDS: generalised linear models, analysis of deviance, residual deviance, AIC versus BIC, model complexity, all models are wrong, model comparison, deviance, residual deviance, AIC, BIC, GLM, Markov chain, rainfall, Ghana, interaction, model selection, parsimony

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
