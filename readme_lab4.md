# Lab 4: Regression Analysis with Regularization Techniques

**Course:** Advanced Big Data and Data Mining  
**Name:** 	Mohan Malla
**Date:** November 2025

## Purpose

This lab explores different regression techniques to predict disease progression using the Diabetes dataset from scikit-learn. The main goals were to:

- Implement and compare various regression models (Simple Linear, Multiple Linear, Polynomial)
- Apply regularization techniques (Ridge and Lasso) to prevent overfitting
- Evaluate model performance using metrics like MAE, MSE, RMSE, and R²
- Visualize results to understand model behavior and data patterns

## Key Insights

### 1. **Simple Linear Regression (R² = 0.23)**
- Using only BMI as a predictor gives limited accuracy
- Shows that disease progression depends on multiple factors, not just one

### 2. **Multiple Linear Regression (R² = 0.45)**
- Using all 10 features significantly improves performance
- Most important features: s1 (serum measurement), s5, BMI, s2, and blood pressure
- Nearly doubles the predictive power compared to simple linear regression

### 3. **Polynomial Regression (R² = 0.23-0.23)**
- Higher polynomial degrees (2, 3, 5) didn't improve performance
- All polynomial models performed similarly to simple linear regression
- Shows that the relationship between BMI and disease progression is fairly linear

### 4. **Ridge Regression (R² = 0.45)**
- Performs similarly to Multiple Linear Regression
- Reduces coefficient magnitudes without eliminating any features
- Best with alpha = 10.0 or 100.0 for this dataset

### 5. **Lasso Regression (R² = 0.47) - BEST MODEL**
- Achieved the highest R² score of 0.467
- Automatically performs feature selection by setting some coefficients to zero
- With alpha = 1.0, it kept 9 out of 10 features (removed one less important feature)
- Best balance between model complexity and prediction accuracy

### Overall Findings:
- **Regularization helps**: Both Ridge and Lasso improved upon standard linear regression
- **Lasso is the winner**: Feature selection capability gave Lasso a slight edge
- **More features = better predictions**: Models using all 10 features significantly outperformed single-feature models
- **Linear relationships work well**: Polynomial features didn't help, suggesting the data has mostly linear patterns

## Challenges and Decisions

### Challenges Faced:

1. **Choosing the right features for Simple Linear Regression**
   - Decision: Used BMI as it's intuitively related to diabetes and easy to visualize

2. **Selecting optimal alpha values for regularization**
   - Tested multiple alpha values: 0.01, 0.1, 1.0, 10.0, 100.0
   - Found that moderate alpha values (1.0-10.0) worked best for this dataset

3. **Balancing model complexity with interpretability**
   - Higher polynomial degrees didn't improve performance
   - Kept polynomial degree low (2-5) to avoid overfitting

### Key Decisions:

1. **Used 80-20 train-test split** with `random_state=42` for reproducibility
2. **Standardized features** for Ridge and Lasso regression (required for fair regularization)
3. **Focused on R² as primary metric** while also reporting MAE, MSE, and RMSE for completeness
4. **Created comprehensive visualizations** to understand model behavior:
   - Scatter plots for predictions vs actual values
   - Residual plots to check for patterns
   - Coefficient comparison charts
   - Alpha parameter effect plots

## Results Summary

| Model | MAE | RMSE | R² |
|-------|-----|------|-----|
| Simple Linear (BMI) | 52.26 | 63.73 | 0.233 |
| Multiple Linear | 42.79 | 53.85 | 0.453 |
| Polynomial (deg=2) | 52.38 | 63.91 | 0.229 |
| Polynomial (deg=3) | 52.18 | 63.75 | 0.233 |
| Ridge (α=1.0) | 42.81 | 53.78 | 0.454 |
| **Lasso (α=1.0)** | **42.80** | **53.15** | **0.467** ✓ |


## Conclusion

This lab demonstrated that regularization techniques, particularly Lasso regression, can improve model performance on the Diabetes dataset. The key takeaway is that using all available features with appropriate regularization provides the best predictive power while maintaining model simplicity through automatic feature selection.