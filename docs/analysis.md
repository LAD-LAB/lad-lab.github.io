# Analyzing FoodSeq Data: Start with Patterns

This page is a starting point for analyzing a processed FoodSeq phyloseq object. It explains **why to begin with whole-diet patterns (PCA) instead of testing foods one at a time**, and offers general guidance on our approach to these types of analyses. Adapt it to your own study and question.

!!! tip "The short version"

    1. **Look at overall patterns first,** for example with a PCA on CLR-transformed data.
    2. **Check that the main patterns aren't technical** before interpreting them, for example by checking whether PC1 tracks read depth.
    3. **Ask your question of the patterns,** rather than running many per-food tests.
    4. **Comparing with diet records?** Compare overall patterns or summary scores rather than single foods.

## Why not start taxon-by-taxon?

It is tempting to test foods one at a time, for example asking whether FoodSeq detected chicken in the people who reported eating it. Single-food comparisons usually look disappointing, for reasons that have little to do with whether the data are useful:

* **Some foods leave too little DNA to detect.** This can happen when a food is eaten in a small amount or is heavily processed. Per-food sensitivity can look low as a result, even when the overall data are informative.
* **Timing.** A stool sample reflects recent eating, often taken to be the last one to three days, though transit time varies between people. A record from a different day will not match it.
* **Diet records and FoodSeq count foods differently.** Food records and 24-hour recalls usually list what was eaten as dishes, such as a burger. FoodSeq detects the plants and animals in it: beef, wheat, tomato, lettuce, and onion. To compare the two, each recorded dish has to be broken into its ingredients first, and even then a clean one-to-one match between foods and taxa can be hard to get, for example for mixed dishes where not every ingredient is known.
* **Food frequency questionnaires describe habitual intake.** An FFQ covers months of eating rather than specific days, so it cannot be matched to an individual stool sample, which reflects only recent eating. Comparisons with FFQs make more sense at the person level, ideally with several stool samples per person.
* **Resolution differs between foods.** Some foods share a marker sequence and cannot be told apart, so FoodSeq reports them together as one item, for example "wheat and rye" (see [Assigning Common Names](commonnames.md)).
* **Many sparse tests.** Testing each food separately means running many tests, and foods detected in only a few samples give little to test with. Without correction for multiple testing, false positives add up; with correction, each test has little power.

Patterns average over many foods at once, so a few missed detections barely move them. The main PCA axes often reflect groups of foods that tend to be eaten together, which makes them a more robust starting point than any single food.

## Step 1: Start from processed, CLR-transformed data

Begin with a phyloseq object that has been through the [Post-Phyloseq Processing](processing.md) steps, ending with the [CLR transform](abundance.md). trnL (plants) and 12SV5 (animals) are processed as separate objects, so analyze each marker separately.

A few points from those pages matter most here:

* The CLR transform adds a pseudocount that depends on the data. Do any sample filtering or subsetting before transforming, not after.
* Keep the filtered raw-count object as well. Diversity is calculated on counts, not CLR values.

## Step 2: Look at the main patterns and check them

[Creating a PCA Plot](pca.md) shows how to run a PCA on the CLR-transformed data with `pca_plot()` and how to read the biplot: how much variation each axis explains, and which foods load on each axis.

**Check for technical axes before interpreting anything.** If an axis tracks sequencing depth (or DNA yield or Cq values from qPCR, if you have them), it may reflect sample quality rather than diet. A simple check is to correlate each of the first few PC scores with read depth.

!!! note "Signs of a low-template or contamination axis"

    Be suspicious of an axis driven by many rare, low-abundance taxa that people are unlikely to have eaten (ornamental plants, lab animals, common lab contaminants), especially when samples with little food DNA cluster at one end. Check it against read depth and your negative controls before calling it diet.

## Step 3: Ask your question of the patterns

Which approach fits depends on your question. Some common options:

* **Do groups differ in overall diet?** A PERMANOVA on Aitchison distance (Euclidean distance between CLR-transformed samples), for example with `vegan::adonis2()`, tests whether groups differ across all foods at once.
* **Does a specific diet axis relate to an outcome?** PC scores can go straight into a regression model, with covariates as needed. With repeated samples per person, a mixed model (for example, `lme4::lmer()` with a random effect for subject) accounts for that.
* **Can diet predict a specific outcome?** Supervised methods such as PLSR (continuous outcome) or PLS-DA (groups) find the food patterns most related to that outcome. Report cross-validated performance rather than the in-sample fit. With repeated samples per person, keep each person's samples in the same cross-validation fold; otherwise performance is overestimated.
* **How does your cohort compare with a reference population?** You can project your samples into an existing reference PCA, so both are on the same axes, instead of fitting a new one. See [PCA Projection](projection.md).

**Single foods come after the patterns.** Once a PC or PLS component matters, its loadings show which foods drive it, and those can be reported as drivers of the pattern rather than as separate tests. If you do need per-food tests, use a method built for compositional data (for example ANCOM-BC2 or ALDEx2) and correct for multiple testing.

## Step 4: Comparing FoodSeq with diet records

Here are some key considerations when comparing FoodSeq with diet records.

* **Compare the two PCAs.** Run one PCA on the FoodSeq data and another on the diet-record data, then test whether the two sets of sample positions agree, for example with a Procrustes test (`vegan::protest()`). Permutation tests assume independent samples. With several samples per person, either restrict permutations to within each person or analyze one sample per person.
* **Compare FoodSeq with summary scores from the records.** Some summaries can be compared directly: for example, the number of plant foods recorded against the number FoodSeq detected. For a score built from many foods, such as a diet quality score, you can test whether FoodSeq predicts it, using a supervised method such as PLSR with cross-validation (see Step 3).

??? note "Preparing diet records for taxon-to-food comparisons"

    If you do want to make direct taxon-to-food comparisons, the records need to be put in FoodSeq's terms first. This is rarely perfect, and many foods will need judgment calls or estimates.

    * **Break dishes into ingredients, if needed.** Depending on how the records were collected, this may already be partly done: output from dietary analysis software such as NDSR can break some foods into their components. Otherwise, recipe databases (for example, the [USDA FNDDS](https://www.ars.usda.gov/northeast-area/beltsville-md-bhnrc/beltsville-human-nutrition-research-center/food-surveys-research-group/docs/fndds/) for US foods) can turn each dish into its ingredients. For packaged foods, product databases such as [Open Food Facts](https://world.openfoodfacts.org/) list each product's ingredients.
    * **Map ingredients to FoodSeq foods.** Assign each ingredient to the species or common-name group FoodSeq reports. Databases that link foods to species, such as [FooDB](https://foodb.ca/), can help. You may want to merge ingredients the same way FoodSeq foods were merged (for example, recorded wheat and rye both count as FoodSeq's "wheat and rye").
    * **Leave out foods FoodSeq cannot detect.** FoodSeq currently uses trnL, which targets plants, and 12SV5, which targets vertebrates, so foods such as mushrooms and shellfish fall outside both markers, and foods missing from the reference database may go unidentified. Left in, they show up as missed detections or inflate recorded counts.
