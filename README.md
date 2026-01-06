### Project Summary

This project aims to develop a Machine Learning model to predict the median value of owner-occupied homes in the Boston metropolitan area, USA, using the well-known Boston Housing dataset. The dataset contains multiple explanatory variables representing physical, socioeconomic, and environmental characteristics of residential properties.

Given that the target variable is numerical and influenced by multiple independent variables, the problem is formulated as a Multiple Linear Regression task. The objective is not only to generate accurate predictions, but also to understand which factors most strongly impact housing values.

To address the issue of multicollinearity among explanatory variables, Principal Component Analysis (PCA) was applied as a dimensionality reduction and feature extraction technique. PCA transforms correlated variables into a new set of orthogonal (uncorrelated) components, improving numerical stability, reducing redundancy, and enhancing the interpretability of the regression model.

The final regression model was trained using a Gradient Descent optimization approach, allowing efficient parameter estimation while leveraging the most informative components identified through PCA.

## Role of PCA in the Model

Mitigated multicollinearity by transforming correlated predictors into orthogonal components

Reduced dimensionality while preserving most of the data variance

Improved model stability and generalization

Supported informed feature selection prior to regression modeling

## Key Results

R² = 0.635
The model explains 63.5% of the variance in housing prices using the selected variables (LSTAT, RM, DIS, PTRATIO). While this indicates reasonable explanatory power, the remaining variability suggests that additional variables or nonlinear relationships may further improve performance.

RMSE = 5.175
On average, the model’s predictions differ from actual values by approximately $5,175, with this metric being more sensitive to larger errors and outliers.

MAE = 3.340
The mean absolute error indicates that predictions deviate from actual values by about $3,340, providing a more interpretable and robust measure of model accuracy.

## Conclusion

This project demonstrates how PCA can be effectively used to address multicollinearity in real-world datasets and, when combined with Multiple Linear Regression and Gradient Descent, produces a model that balances predictive performance, numerical stability, and interpretability.
