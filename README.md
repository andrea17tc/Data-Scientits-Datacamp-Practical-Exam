# Recipe Site Traffic Prediction

This project is a DataCamp Data Scientist Professional Practical Exam submission. It analyzes recipe data and builds a binary classification model to predict whether a recipe will generate high website traffic.

## Project Overview

The goal is to help a product team decide which recipes to feature on the homepage by predicting the likelihood of a recipe becoming high traffic. The notebook compares a baseline Logistic Regression model with a tuned Random Forest model and evaluates them using precision, since false positives are the most costly business error.

## Dataset

The analysis uses `recipe_site_traffic_2212.csv`, which contains:

- `recipe`: recipe identifier
- `calories`, `carbohydrate`, `sugar`, `protein`: nutritional values
- `category`: recipe category
- `servings`: number of servings
- `high_traffic`: target label indicating whether a recipe is popular

## Methodology

The notebook follows this workflow:

1. Data validation and cleaning
2. Exploratory data analysis
3. Model development
4. Model evaluation
5. Business metric definition
6. Final recommendations

### Data Cleaning

- Removed the `recipe` identifier before modeling to avoid leakage.
- Standardized the `servings` field and removed non-standard values such as `4 as a snack` and `6 as a snack`.
- Reassigned `Chicken Breast` into the main category structure used in the analysis.
- Imputed missing nutritional values using category-and-serving group means.
- Converted `high_traffic` into a binary target where `1 = High` and `0 = Low`.

### Modeling

- Baseline model: Logistic Regression
- Comparison model: Random Forest Classifier

The modeling pipeline uses one-hot encoding for category features and standard scaling for numeric features. The Random Forest variant also uses a category success-rate feature and a probability threshold tuned for higher precision.

## Key Findings

- Recipe category is the strongest signal for homepage traffic.
- Vegetables, Potatoes, and Pork perform especially well.
- Beverages and Breakfast recipes are less likely to be high traffic.
- Nutritional values alone are weaker predictors than category.

## Results

The business objective is to predict high-traffic recipes with at least 80% precision.

- Logistic Regression provides a baseline for comparison.
- The tuned Random Forest reaches about 88% precision on the test set.

That makes the Random Forest the preferred model for production use because it better minimizes false positives.

## Business Metric

The recommended business metric is homepage selection precision:

$$ Precision = \frac{High\ Traffic\ Recipes}{Total\ Recipes\ Displayed} $$

The historical baseline is about 60.6%, while the optimized model improves projected precision to about 88%.

## Repository Structure

- `notebook.ipynb`: full analysis, plots, and model training
- `recipe_site_traffic_2212.csv`: source dataset
- `DS0025645893848.pdf`: obtained certificate
- `Practical+-+DSP+-+Recipe+Site+Traffic+-+2212.pdf`: project requirements
- `Data Scientist in Python Certificate.pdf`: certificate for completing all courses.

## How to Run

1. Open `notebook.ipynb` in Jupyter or VS Code.
2. Make sure the CSV file is in the same folder as the notebook.
3. Run the notebook cells from top to bottom.

## Recommendation

Use the tuned Random Forest model to guide homepage recipe selection, then validate it with an A/B test before full deployment.