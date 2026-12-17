# High vs. Low Vehicle Carbon Emissions Using Logistic Regression (R)

## Overview
This project fits and evaluates a binary logistic regression model (`glm(..., family = binomial)`) in R to predict whether a vehicle has high (`1`) or low (`0`) carbon dioxide emissions based on engine size, cylinder count, and fuel consumption.

## Dataset Description
- **Dataset:** Vehicle carbon emissions dataset (`679` observations).
- **Source:** Kaggle dataset selected from (https://www.kaggle.com/datasets?tags=13404-Logistic+Regression)
- **Predictor Variables:**
  - `ENGINE_SIZE`: Vehicle engine size (numeric).
  - `CYLINDERS`: Number of engine cylinders (numeric).
  - `FUEL_CONSUMPTION`: Vehicle fuel consumption level (numeric).
- **Response Variable:**
  - `HighEmission`: Binary indicator defined relative to the median of `CO2_EMISSIONS` (`1` = above median / high emissions, `0` = at or below median / low emissions).
- **Class Balance:** `348` observations coded `0` (`51.3%`) and `331` coded `1` (`48.7%`). Because the two classes are nearly balanced, overall accuracy is not distorted by a skewed majority class.

## Methodology & Workflow
1. **Target Creation:** Computed the median of `CO2_EMISSIONS`, created the binary `HighEmission` indicator (`1` if above median, `0` otherwise), and converted it to a factor.
2. **Model Fitting:** Fitted a logistic regression model using `glm(HighEmission ~ ENGINE_SIZE + CYLINDERS + FUEL_CONSUMPTION, data = data, family = binomial)`.
3. **Inference & Prediction:** Examined regression estimates, standard errors, z-statistics, p-values, null/residual deviance, AIC, odds ratios (`exp(coef(model))`), predicted probabilities (`predict(model, type = "response")`), confusion matrix, and classification accuracy using a `0.5` probability threshold.

## Results & Interpretation

### Fitted Model Equation
$$\text{logit}(p) = -36.6398 - 0.1655(\text{ENGINE\_SIZE}) + 0.7146(\text{CYLINDERS}) + 2.2769(\text{FUEL\_CONSUMPTION})$$

### Model Fit & Convergence
- **Null Deviance:** `940.87` on `678` degrees of freedom
- **Residual Deviance:** `214.73` on `675` degrees of freedom
- **Deviance Reduction:** `726.14` points using only `3` predictor degrees of freedom, showing strong improvement over the intercept-only baseline.
- **AIC:** `222.73`
- **Fisher Scoring Iterations:** `8` (clean convergence)

### Coefficients, P-Values & Odds Ratios
- **`(Intercept)`** (`Estimate = -36.6398`, `p < 2e-16`, `OR = 1.22e-16`): Baseline log-odds when all predictors equal `0`. Since a vehicle cannot realistically have zero fuel consumption or zero cylinders, this serves as a mathematical baseline rather than a real-world vehicle case.
- **`FUEL_CONSUMPTION`** (`Estimate = 2.2769`, `p < 2e-16`, `OR = 9.75`): Highly statistically significant and the strongest driver in the model. Holding `ENGINE_SIZE` and `CYLINDERS` constant, each 1-unit increase in fuel consumption multiplies the odds of high emissions by approximately `9.75`.
- **`CYLINDERS`** (`Estimate = 0.7146`, `p = 0.029`, `OR = 2.04`): Statistically significant at the `0.05` level. Holding `ENGINE_SIZE` and `FUEL_CONSUMPTION` constant, each additional cylinder multiplies the odds of high emissions by approximately `2.04`.
- **`ENGINE_SIZE`** (`Estimate = -0.1655`, `p = 0.647`, `OR = 0.85`): Not statistically significant (`p > 0.05`). Once `FUEL_CONSUMPTION` and `CYLINDERS` are included, engine size does not add statistically meaningful explanatory power in this model.

### Sample Predicted Probabilities
First six observations from `predict(model, type = "response")`:
- Row 1: `2.53e-06` (very low probability of high emissions)
- Row 2: `1.02e-06` (very low probability of high emissions)
- Row 3: `0.1559` (low-to-moderate)
- Row 4: `0.1883` (low-to-moderate)
- Row 5: `0.7723` (high probability of high emissions)
- Row 6: `2.97e-04` (very low probability of high emissions)

### Classification Performance (at `0.5` Threshold)
| | Actual Low (`0`) | Actual High (`1`) |
| :--- | :---: | :---: |
| **Predicted Low (`0`)** | `336` (TN) | `12` (FN) |
| **Predicted High (`1`)** | `12` (FP) | `319` (TP) |

- **Overall Accuracy:** `96.47%` (`0.9646539`) — `655` out of `679` vehicles correctly classified.
- **Error Symmetry:** Only `24` misclassifications total, split evenly between `12` false positives and `12` false negatives, meaning neither error type dominates at the `0.5` threshold.

## Limitations & Next Steps
- **In-sample evaluation:** Accuracy (`96.47%`) was measured on the same `679` observations used to fit the model. Adding a train/test split or cross-validation would verify out-of-sample generalization on unseen vehicles.
- **Potential collinearity:** `ENGINE_SIZE` and `CYLINDERS` often move together; checking correlations or Variance Inflation Factors (VIF) is a worthwhile follow-up to confirm whether collinearity is masking the effect of `ENGINE_SIZE`.
- **Threshold sensitivity:** Because `HighEmission` is defined by splitting `CO2_EMISSIONS` at the median, exploring alternative thresholds or additional vehicle attributes could provide deeper insight.

## How to Run
1. Place your CSV dataset inside `data/` and update the filename in `scripts/logistic_regression_emissions.R`.
2. Open the project folder in R or RStudio and run `scripts/logistic_regression_emissions.R`.
