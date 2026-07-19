# Yulu Business Analysis

This repository contains a Jupyter notebook that explores Yulu’s bike-sharing demand data and investigates which factors are associated with higher usage of shared electric cycles.

## Project goal
The notebook addresses the business question of identifying variables that significantly influence bike demand in the Indian market and assessing how well those variables explain observed demand patterns.

## What is covered
The analysis in [yulu.ipynb](yulu.ipynb) includes:
- loading and inspecting the bike-sharing dataset
- checking data shape, schema, missing values, and summary statistics
- separating categorical and numerical features for analysis
- detecting outliers and reviewing distributions of key variables
- performing univariate and bivariate exploratory data analysis
- examining correlations between numerical variables
- applying statistical tests such as Shapiro-Wilk, Levene’s test, ANOVA, and chi-squared tests
- interpreting the results to draw business-relevant conclusions

## Key findings highlighted in the notebook
- bike demand is generally higher on working days than on non-working days
- demand tends to be higher in summer and lower during adverse weather conditions
- weather and season appear to be associated, and the notebook evaluates this relationship statistically

## Notebook
Open the analysis here: [yulu.ipynb](yulu.ipynb)
