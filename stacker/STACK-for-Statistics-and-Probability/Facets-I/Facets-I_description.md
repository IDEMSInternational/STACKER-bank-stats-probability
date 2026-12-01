GOAL: The student rebuilds a faceted scatter plot of crop yield from a downloaded data set and decides which explanatory variables affect the yield.
DESCRIPTION: The text describes simulated crop-yield data and an example plot: yield against Soil Quality Index, coloured by crop, sized by pest density, with Control and New fertiliser panels. It explains what the example plot shows. The student downloads a different data set (an .xlsx file), makes a similar plot and ticks which of Crop Type, Fertiliser Type, Pest Density and Soil Quality Index Score affect the yield in their plot. The keyed answer is Crop Type and Soil Quality Index Score.
STRUCTURE: One part, one checkbox input, one tree (`prt1`).
RANDOMIZATION: Only the order of the four options is shuffled; the data file is fixed.
ANSWER TESTS: Node 0 gives full marks for exactly {Crop Type, Soil Quality}. Otherwise, ticking Crop Type gives 0.5 and ends the marking. If Crop Type is not ticked, ticking Soil Quality gives 0.5. With neither ticked, the student gets 0, with messages on any fertiliser or pest ticks.
FEEDBACK: The full-marks node is quiet, so its explanation is never shown. The partial routes explain why crop type or soil quality matters, and why fertiliser or pest density does not appear to. Penalty 0.
KEYWORDS: data visualisation; faceted plots; aesthetics such as colour and size; explanatory and outcome variables, facets, data visualisation, scatter plot, crop yield, soil quality, fertiliser, pest density, aesthetics

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
