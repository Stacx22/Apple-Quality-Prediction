# Apple Quality Prediction

## Overview
This project models perceived apple quality using sensory and physical attributes. Both regression and classification approaches are explored.

## Business Problem
Understanding what drives consumer ratings of fruit quality helps growers and retailers optimize products and quality control.

## Data
- Dataset: `apple_quality.xlsx`
- Features: Sweetness, crunchiness, juiciness, acidity, ripeness, etc.
- Target: Quality score (continuous and/or categorical: Good vs. Bad)

## Methods
- Language: R or Python
- Models:
  - Regression: Random Forest Regressor (for continuous quality score)
  - Classification: Random Forest / Logistic Regression (for quality class)
- Metrics:
  - Regression: RMSE, MAE
  - Classification: Accuracy, F1 Score

## Key Results
- Sweetness and crunchiness were the strongest predictors of quality.
- Tree-based models captured non-linear interactions between flavor and texture.

## Repository Structure
- `code/` – scripts or notebooks for cleaning, EDA, and modeling
- `data/` – apple-quality dataset (or instructions where to download)
- `docs/` – report or slide deck
- `results/` – feature importance plots, residual plots

## How to Run
See instructions in the main notebook or script inside `code/`.

