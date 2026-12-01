# What Predicts Adult Obesity Across U.S. States?

Team project for CS251 (Statistical Analysis with R) at City University of Seattle, Spring 2026.

## The question

Which behaviors best predict adult obesity rates at the state level, and do those patterns differ by region?

## Data

CDC Behavioral Risk Factor Surveillance System (BRFSS): Nutrition, Physical Activity, and Obesity dataset. It covers all 50 states and Washington, D.C. across multiple survey years.

Source: https://data.cdc.gov/Nutrition-Physical-Activity-and-Obesity/Nutrition-Physical-Activity-and-Obesity-Behavioral/hn4x-zwk7

## My part

I was the team lead. I handled:
- **Data cleaning:** downloaded the raw CDC data in R, filtered it, mapped 56 survey questions to short variable names, reshaped it from long to wide format, and shared the cleaned dataset with the team
- **Regression analysis:** built and checked the simple and multiple linear regression models

My two teammates handled the descriptive statistics, hypothesis tests, and ANOVA.

## What we found

- Our regression model explained about **58% of the differences in obesity rates** between states (R² = .583, p < .001).
- **Low fruit intake** was the strongest predictor of higher obesity.
- **Meeting aerobic exercise guidelines** was linked to lower obesity.
- **Physical inactivity** was strongly tied to obesity on its own. It stopped being significant once aerobic activity was in the model, because the two measure almost the same thing.
- **The South and Midwest** had significantly higher obesity rates than the Northeast and West.
- Nonparametric tests (Wilcoxon and Kruskal-Wallis) backed up the main results.

## Methods

Descriptive statistics, t-tests, ANOVA with post-hoc comparisons, chi-square tests, correlation analysis, and simple and multiple linear regression with diagnostic checks.

## Files

- `analysis.R`: data cleaning and analysis code
- `brfss_wide_clean.csv`: cleaned dataset
- `CS251_Final_Report.pdf`: final written report

## Tools

R, tidyverse, ggplot2, broom, corrplot, car