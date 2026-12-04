# Unit 3

## Question 1: Differentiate Between Underfitting and Overfitting. Explain Techniques to Reduce Them. (6 Marks)

**Underfitting**

Underfitting occurs when a model is too simple to learn the underlying patterns in training data.

- Has high training error.
- Has high testing error.
- Model has high bias.
- Fails to capture important data patterns.
- Example: Using a straight line to represent highly nonlinear data.

**Overfitting**

Overfitting occurs when a model learns training data too closely, including noise and unnecessary details.

- Has very low training error.
- Has high testing error.
- Model has high variance.
- Performs poorly on unseen data.
- Example: A complex polynomial model fitting every training point.

**Techniques to Reduce Underfitting**

1. Use a more complex model.
2. Add relevant input features.
3. Reduce excessive regularization.
4. Train the model for more iterations.
5. Improve feature representation.

**Techniques to Reduce Overfitting**

1. Use regularization such as L1 and L2.
2. Apply cross-validation.
3. Collect more training data.
4. Use feature selection.
5. Apply pruning or reduce model complexity.
6. Use dropout in neural networks.

Conclusion: Underfitting occurs when a model is too simple, whereas overfitting occurs when it is too complex and fails to generalize.

---

## Question 2: Explain Bias, Variance and Bias-Variance Trade-off. (6 Marks)

**Bias**

Bias is the error caused by overly simple assumptions made by a machine learning model.

- High bias leads to underfitting.
- Model fails to learn important patterns.
- Example: Using a linear model for nonlinear data.

**Variance**

Variance measures how much a model's predictions change when trained on different datasets.

- High variance leads to overfitting.
- Model learns noise and small variations in training data.
- Example: A highly complex decision tree.

**Bias-Variance Trade-off**

It is the balance between bias and variance to achieve good prediction performance.

1. High Bias: Model is too simple and underfits.
2. High Variance: Model is too complex and overfits.
3. Model Complexity: Increasing complexity generally reduces bias but may increase variance.
4. Optimization: Choose suitable model complexity to balance both errors.
5. Generalization: A balanced model performs well on unseen data.

Conclusion: The bias-variance trade-off helps select a model that avoids both underfitting and overfitting.

---

## Question 3: Explain Linear Regression and Find the Regression Line Using the Least Square Method. (6/8/9 Marks)

**Linear Regression**

Linear regression is a supervised machine learning algorithm used to predict a continuous numerical value by identifying a linear relationship between independent variable X and dependent variable Y.

**Regression Equation**

\[
Y=a+bX
\]

Where:

- Y = Predicted output.
- X = Input variable.
- a = Intercept.
- b = Slope of the regression line.

**Least Square Method**

The least square method finds the best-fit regression line by minimizing the sum of squared differences between actual and predicted values.

**Formulas**

\[
b=\frac{n\sum XY-\sum X\sum Y}
{n\sum X^2-(\sum X)^2}
\]

\[
a=\frac{\sum Y-b\sum X}{n}
\]

**Example**

Given:

| X | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Y | 3 | 4 | 5 | 7 |

Calculate:

- \(n=4\)
- \(\sum X=10\)
- \(\sum Y=19\)
- \(\sum XY=54\)
- \(\sum X^2=30\)

**Step 1: Calculate slope (b)**

\[
b=\frac{4(54)-(10)(19)}{4(30)-10^2}
\]

\[
b=\frac{216-190}{120-100}
=\frac{26}{20}=1.3
\]

**Step 2: Calculate intercept (a)**

\[
a=\frac{19-(1.3)(10)}{4}
\]

\[
a=\frac{6}{4}=1.5
\]

**Final Regression Equation**

\[
\boxed{Y=1.5+1.3X}
\]

For \(X=5\):

\[
Y=1.5+1.3(5)=8
\]

Conclusion: The regression equation predicts the dependent variable using the best-fit linear relationship.

---

## Question 4: Explain Ridge Regression and Lasso Regression. (6 Marks)

Ridge and Lasso regression are regularization techniques used to reduce overfitting by adding a penalty term to the linear regression cost function.

**1. Ridge Regression (L2 Regularization)**

- Adds the sum of squared coefficients as a penalty.
- Shrinks coefficient values towards zero.
- Usually does not make coefficients exactly zero.
- Helps reduce model complexity and overfitting.
- Useful when input features are highly correlated.

Cost Function:

\[
J=\sum (y_i-\hat y_i)^2+\lambda\sum w_j^2
\]

**2. Lasso Regression (L1 Regularization)**

- Adds the sum of absolute coefficient values as a penalty.
- Can make some coefficients exactly zero.
- Performs automatic feature selection.
- Reduces unnecessary input features.
- Helps create simpler models.

Cost Function:

\[
J=\sum (y_i-\hat y_i)^2+\lambda\sum |w_j|
\]

Where:

- \(J\) = Cost function.
- \(w_j\) = Model coefficients.
- \(\lambda\) = Regularization parameter.

Conclusion: Ridge reduces coefficient magnitude, while Lasso can eliminate unnecessary features by making coefficients zero.

---

## Question 5: Explain Evaluation Metrics: MAE, RMSE and R². (6 Marks)

Evaluation metrics measure how accurately a regression model predicts output values.

**1. Mean Absolute Error (MAE)**

MAE calculates the average absolute difference between actual and predicted values.

\[
MAE=\frac{1}{n}\sum |y_i-\hat y_i|
\]

- Measures average prediction error.
- Easy to understand.
- Lower MAE indicates better performance.

**2. Root Mean Square Error (RMSE)**

RMSE calculates the square root of the average squared prediction errors.

\[
RMSE=\sqrt{\frac{1}{n}\sum(y_i-\hat y_i)^2}
\]

- Gives higher penalty to large errors.
- Sensitive to outliers.
- Lower RMSE indicates better performance.

**3. R² Score (Coefficient of Determination)**

R² measures how much variation in the dependent variable is explained by the model.

\[
R^2=1-\frac{SS_{res}}{SS_{tot}}
\]

- \(SS_{res}\) = Sum of squared residuals.
- \(SS_{tot}\) = Total sum of squares.
- Higher R² generally indicates better model fit.
- R² = 1 represents a perfect fit.

Conclusion: MAE and RMSE measure prediction errors, while R² measures how well the model explains variation in the data.

---

## Question 6: Explain the Cost Function and Its Role in Gradient Descent. (6 Marks)

**Cost Function**

A cost function measures the difference between actual output and predicted output of a machine learning model.

For linear regression, Mean Squared Error (MSE) is commonly used.

\[
J(w)=\frac{1}{n}\sum(y_i-\hat y_i)^2
\]

**Gradient Descent**

Gradient descent is an optimization algorithm used to minimize the cost function by repeatedly updating model parameters.

**Steps**

1. Initialize model parameters with initial values.
2. Calculate predicted output.
3. Calculate the cost function.
4. Calculate the gradient of the cost function.
5. Update parameters in the opposite direction of the gradient.
6. Repeat until the cost becomes minimum or convergence is reached.

**Update Rule**

\[
w_{new}=w_{old}-\alpha\frac{\partial J}{\partial w}
\]

Where:

- \(w\) = Model parameter.
- \(\alpha\) = Learning rate.
- \(J\) = Cost function.

**Role of Cost Function**

- Measures model prediction error.
- Guides parameter optimization.
- Helps identify the best model parameters.
- Provides a basis for comparing model performance.

Conclusion: The cost function measures prediction error, while gradient descent minimizes that error by updating model parameters.

---

## Question 7: Explain Generalization, Training Error and Generalization Error in Machine Learning. (6 Marks)

**Generalization**

Generalization is the ability of a machine learning model to perform accurately on new, unseen data after learning from training data.

**Training Error**

Training error is the difference between actual and predicted outputs on the data used to train the model.

- Measures how well the model learns training data.
- Low training error indicates a good fit to training data.
- Very low training error alone does not guarantee good performance on new data.

**Generalization Error**

Generalization error is the difference between actual and predicted outputs on unseen data.

- Measures the model's performance on new data.
- Low generalization error indicates good generalization.
- High generalization error may indicate overfitting.

**Factors Affecting Generalization**

1. Model Complexity: Highly complex models may overfit.
2. Training Data: More representative data improves learning.
3. Regularization: Controls unnecessary model complexity.
4. Feature Selection: Relevant features improve prediction.
5. Cross-Validation: Helps estimate performance on unseen data.

Conclusion: A good machine learning model should achieve low training error and low generalization error.