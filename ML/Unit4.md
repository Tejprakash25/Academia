# Unit 4

## Question 1: Explain Support Vector Machine (SVM). Define Support Vectors, Margin and Optimal Hyperplane. (5/6 Marks)

Support Vector Machine (SVM) is a supervised machine learning algorithm used mainly for classification. It separates data points belonging to different classes by finding the best possible decision boundary.

**Important Terms**

1. **Hyperplane:** A decision boundary that separates data points of different classes.
2. **Support Vectors:** Data points closest to the hyperplane. They determine the position of the decision boundary.
3. **Margin:** Distance between the hyperplane and the nearest data points of each class.
4. **Optimal Hyperplane:** The hyperplane that maximizes the margin between different classes.

**Working of SVM**

1. Plot the training data points in a feature space.
2. Identify possible hyperplanes that separate the classes.
3. Find the support vectors closest to the hyperplane.
4. Calculate the margin between the classes.
5. Select the hyperplane with the maximum margin.
6. Use this hyperplane to classify new data points.

**Kernel Methods**

When data cannot be separated using a straight line, SVM uses kernel functions to handle nonlinear classification.

- Linear Kernel: Used for linearly separable data.
- Polynomial Kernel: Handles curved decision boundaries.
- RBF Kernel: Handles complex nonlinear relationships.
- Sigmoid Kernel: Uses a sigmoid function for classification.

Conclusion: SVM classifies data by finding an optimal hyperplane with the maximum margin.

---

## Question 2: Explain K-Nearest Neighbors (KNN) Algorithm with an Example. (5/6 Marks)

K-Nearest Neighbors (KNN) is a supervised machine learning algorithm used for classification and regression. It predicts the class of a new data point based on the nearest K training data points.

**Working of KNN**

1. Select the value of K.
2. Calculate the distance between the new data point and all training data points.
3. Sort the distances in ascending order.
4. Select the K nearest neighbors.
5. For classification, assign the majority class among the neighbors.
6. For regression, calculate the average value of the neighbors.

**Example**

Suppose a student has Physics = 6 and Chemistry = 8, and K = 3.

The three nearest students have results:

- Pass
- Pass
- Fail

Since the majority result is Pass, KNN predicts that the student will Pass.

**Advantages**

- Simple and easy to implement.
- No explicit model training is required.
- Supports classification and regression.
- Works well for smaller datasets.

**Disadvantages**

- Slow for large datasets.
- Sensitive to irrelevant features.
- Requires feature scaling.
- Performance depends on the choice of K.

Conclusion: KNN predicts results using the majority class or average value of its nearest neighbors.

---

## Question 3: Explain Different Distance Metrics Used in KNN. (5/6 Marks)

Distance metrics are used in KNN to calculate how close two data points are.

1. **Euclidean Distance:** Measures the straight-line distance between two points.

\[
d=\sqrt{\sum_{i=1}^{n}(x_i-y_i)^2}
\]

2. **Manhattan Distance:** Measures distance by adding the absolute differences between coordinates.

\[
d=\sum_{i=1}^{n}|x_i-y_i|
\]

3. **Minkowski Distance:** A generalized distance metric that includes Euclidean and Manhattan distance.

\[
d=\left(\sum_{i=1}^{n}|x_i-y_i|^p\right)^{1/p}
\]

4. **Hamming Distance:** Counts the number of positions where two categorical or binary values differ.

5. **Cosine Distance:** Measures the difference in direction between two vectors using cosine similarity.

**Example**

For points A(2,3) and B(5,7):

Euclidean Distance:

\[
d=\sqrt{(5-2)^2+(7-3)^2}
=\sqrt{9+16}=5
\]

Manhattan Distance:

\[
d=|5-2|+|7-3|=3+4=7
\]

Conclusion: KNN uses distance metrics to identify the nearest data points and make predictions.

---

## Question 4: Explain Methods Used for Evaluating Classification Models. Explain Confusion Matrix, Accuracy, Precision, Recall and F1-Score. (6/8 Marks)

Classification evaluation metrics measure how accurately a model predicts the classes of data.

**Confusion Matrix**

A confusion matrix compares actual and predicted classifications.

- True Positive (TP): Model correctly predicts the positive class.
- True Negative (TN): Model correctly predicts the negative class.
- False Positive (FP): Model incorrectly predicts positive.
- False Negative (FN): Model incorrectly predicts negative.

**Evaluation Metrics**

1. **Accuracy:** Measures the proportion of total correct predictions.

\[
Accuracy=\frac{TP+TN}{TP+TN+FP+FN}
\]

2. **Precision:** Measures how many predicted positive cases are actually positive.

\[
Precision=\frac{TP}{TP+FP}
\]

3. **Recall:** Measures how many actual positive cases are correctly identified.

\[
Recall=\frac{TP}{TP+FN}
\]

4. **F1-Score:** Harmonic mean of precision and recall.

\[
F1=2\times\frac{Precision\times Recall}{Precision+Recall}
\]

**Example**

Given TP = 120, TN = 45, FP = 10 and FN = 5:

\[
Accuracy=\frac{120+45}{180}=91.67\%
\]

\[
Precision=\frac{120}{120+10}=92.31\%
\]

\[
Recall=\frac{120}{120+5}=96\%
\]

\[
F1=2\times\frac{0.9231\times0.96}{0.9231+0.96}
\approx94.12\%
\]

Conclusion: These metrics help evaluate classification performance from different perspectives.

---

## Question 5: Differentiate Between Binary Classification and Multiclass Classification. Explain Variants of Multiclass Classification. (5/6 Marks)

**Binary Classification**

Binary classification is a classification problem in which the model predicts one of two possible classes.

Example: Email classification as Spam or Not Spam.

**Multiclass Classification**

Multiclass classification is a classification problem in which the model predicts one class from three or more possible classes.

Example: Classifying an image as Cat, Dog or Bird.

**Variants of Multiclass Classification**

1. **One-vs-Rest (OvR):**
   - One classifier is trained for each class.
   - Each classifier distinguishes one class from all remaining classes.
   - The class with the highest prediction score is selected.

2. **One-vs-One (OvO):**
   - A separate classifier is trained for every pair of classes.
   - Each classifier predicts between two classes.
   - The class receiving the maximum votes is selected.

3. **Direct Multiclass Classification:**
   - A single model is trained to predict among all classes.
   - Example: Decision trees and neural networks.

Conclusion: Binary classification predicts between two classes, while multiclass classification handles three or more classes.

---

## Question 6: What is Ensemble Learning? Explain Its Types: Bagging and Boosting. (6/9 Marks)

Ensemble learning is a machine learning technique that combines multiple models to produce better predictions than an individual model.

**Why Ensemble Learning is Used**

- Improves prediction accuracy.
- Reduces errors.
- Improves model stability.
- Reduces overfitting in certain methods.
- Combines the strengths of multiple models.

**1. Bagging (Bootstrap Aggregating)**

Bagging trains multiple models independently using different random samples of the training dataset.

Steps:

1. Create multiple random samples from the original dataset.
2. Train a separate model on each sample.
3. Generate predictions from all models.
4. Combine predictions using majority voting or averaging.

Example: Random Forest.

**2. Boosting**

Boosting trains multiple models sequentially. Each new model focuses on correcting errors made by previous models.

Steps:

1. Train the first model on the training dataset.
2. Identify incorrectly predicted data points.
3. Give more importance to difficult or misclassified points.
4. Train the next model to reduce previous errors.
5. Combine the predictions of all models.

Examples: AdaBoost, Gradient Boosting and XGBoost.

Conclusion: Ensemble learning combines multiple models to improve prediction performance. Bagging trains models independently, while boosting trains them sequentially.

---

## Question 7: Explain K-Fold Cross-Validation. Discuss the Effect of Choosing Too Large or Too Small K. (6 Marks)

K-Fold Cross-Validation is a model evaluation technique used to measure how well a machine learning model performs on unseen data.

**Working**

1. Divide the complete dataset into K equal-sized subsets called folds.
2. Select one fold for validation.
3. Use the remaining K-1 folds for training.
4. Repeat the process until every fold has been used for validation.
5. Calculate the evaluation score for each iteration.
6. Take the average of all scores as the final performance.

**Example**

For K = 5:

- Divide the dataset into 5 folds.
- Train using 4 folds and validate using 1 fold.
- Repeat this process 5 times.
- Calculate the average validation score.

**Effect of K Value**

1. **K Too Large:**
   - Requires more training iterations.
   - Increases computational cost.
   - Each validation fold contains fewer samples.
   - Can produce higher variance in the evaluation.

2. **K Too Small:**
   - Requires fewer training iterations.
   - Reduces computational cost.
   - Each training iteration uses less training data.
   - Can produce higher bias in the evaluation.

**How to Select K**

- Common values are K = 5 and K = 10.
- Select K according to dataset size and computational resources.
- Use stratified K-fold for classification problems with imbalanced classes.

Conclusion: K-Fold Cross-Validation provides a more reliable estimate of model performance by evaluating it across multiple data splits.