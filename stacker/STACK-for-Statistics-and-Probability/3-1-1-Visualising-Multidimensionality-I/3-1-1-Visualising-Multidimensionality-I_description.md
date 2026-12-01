GOAL: Build a multi-aesthetic ggplot2 scatter plot of a downloaded crop data set and decide which explanatory variables crop yield is related to.
DESCRIPTION: The student reads a description of simulated crop data (soil quality 1 to 10, crop type, region, pest density, pest susceptibility), a table of how a sample ggplot2 plot maps soil quality to x, yield to y, crop to colour and pest density to dot size, a reading of that sample plot, and the plot itself. They then download a different spreadsheet, make a similar plot, and choose with radio buttons which variables yield is correlated with, from six statements (pest density only; pest density and crop type; pest density and soil quality; all three; none; pest density for rice only).
STRUCTURE: One part, one tree.
RANDOMIZATION: None: the values are fixed; only the order of the six options is shuffled.
ANSWER TESTS: Option 3, "correlated to the pest density, and independent to crop type and soil quality index", is right.
FEEDBACK: Right scores 1. Each wrong option scores 0 with its own message: the crop-type option is told the trend looks the same for all crops; the soil-quality options are told the soil trend is random in their own plot; "nothing" is told to look at how point size changes with yield; the rice-only option is asked whether it holds for the other crops too. No general feedback. Penalty 0, and six test cases cover every option.
KEYWORDS: scatter plots, mapping variables to colour and size aesthetics, ggplot2, correlation versus independence, ggplot2, aesthetics, multidimensional data, scatter plot, crop yield, soil quality, pest density, correlation

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
