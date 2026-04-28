# This document covers summarized notes of Supervised Learning - Linear Regression and Logistic Regression.



# Supervised Learning

## What is Supervised Learning?

**Supervised Learning** is a type of machine learning where the model learns from **labeled data** — each training example has an input and a known correct output.

> **The model learns a mapping from inputs to outputs by training on labeled examples, then uses that mapping to predict outputs for unseen inputs.**

### Two main types
1. **Regression** — predicting a continuous value
2. **Classification** — predicting a discrete category

---

## Why Supervised Learning?

Supervised learning is used when:
- You have **labeled training data**
- You need to **predict a specific outcome**
- There is a clear **input → output relationship**

It is the most widely used category of machine learning in practice.

---

## Key Characteristics

| Property | Supervised Learning |
|--------|-----|
| Training data | Labeled (inputs + outputs) |
| Goal | Learn input → output mapping |
| Types | Regression, Classification |
| Evaluation | Compare predictions to known labels |
| Examples | Predicting prices, classifying emails |

---

## Supervised vs Unsupervised Learning

| Aspect | Supervised | Unsupervised |
|------|------------|--------------|
| Labels | ✅ Required | ❌ Not needed |
| Goal | Predict outcomes | Discover patterns |
| Output | Known target variable | Clusters / structure |
| Examples | Regression, Classification | Clustering, PCA |
| Evaluation | Accuracy, MSE, F1 | Silhouette score, inertia |

---

---

# Linear Regression

## What is Linear Regression?

**Linear Regression** is a supervised learning algorithm that models the relationship between a **continuous dependent variable** (target) and one or more **independent variables** (features) using a linear equation.

> **It fits a straight line (or hyperplane) through the data to predict continuous numerical outcomes.**

### The equation

\[
y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_n x_n
\]

Where:
- \(y\) = predicted value (target)
- \(\beta_0\) = intercept (y-value when all features are 0)
- \(\beta_1, \dots, \beta_n\) = coefficients (weights for each feature)
- \(x_1, \dots, x_n\) = input features

For simple linear regression (one feature):
\[
y = mx + b
\]

---

## Why Linear Regression?

Linear regression is used when:
- The target variable is **continuous**
- There is an approximate **linear relationship** between features and target
- You need an **interpretable** model
- You want a **baseline model** to compare against more complex methods

---

## Core Idea (Intuition)

Linear regression finds the **line of best fit** by minimizing the **sum of squared residuals** (errors):

\[
\text{Cost Function (MSE)} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2
\]

Where:
- \(y_i\) = actual value
- \(\hat{y}_i\) = predicted value
- \(n\) = number of data points

The algorithm adjusts \(\beta_0\) and \(\beta_1\) to **minimize this cost**.

---

## Key Components

### 1. Slope (Coefficient)
- Represents the **rate of change** in the target per unit change in the feature
- A slope of 14.5 means: for every 1-unit increase in \(x\), \(y\) increases by 14.5

### 2. Intercept
- The predicted value when all features are 0
- Represents the **baseline** value

### 3. Residuals
- The difference between actual and predicted values
- Good models have small, randomly distributed residuals

### 4. R² Score (Coefficient of Determination)
- Measures how well the model explains the variance in the target
- Range: 0 to 1 (1 = perfect fit)

\[
R^2 = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}
\]

---

## Key Characteristics

| Property | Linear Regression |
|--------|------|
| Output type | Continuous |
| Relationship assumed | Linear |
| Loss function | Mean Squared Error (MSE) |
| Interpretability | ✅ High |
| Complexity | Low |

---

## Types of Linear Regression

| Type | Description |
|------|-------------|
| **Simple Linear Regression** | One feature, one target — fits a line in 2D |
| **Multiple Linear Regression** | Multiple features, one target — fits a hyperplane |
| **Polynomial Regression** | Adds polynomial terms for non-linear relationships |
| **Ridge Regression (L2)** | Adds L2 regularization to prevent overfitting |
| **Lasso Regression (L1)** | Adds L1 regularization; can zero out coefficients (feature selection) |

---

## Assumptions of Linear Regression

1. **Linearity** — relationship between features and target is linear
2. **Independence** — observations are independent of each other
3. **Homoscedasticity** — constant variance of residuals
4. **Normality** — residuals are approximately normally distributed
5. **No multicollinearity** — features are not highly correlated with each other

---

## Advantages of Linear Regression

### ✅ 1. Simplicity and Interpretability
- Easy to understand, implement, and explain
- Coefficients directly reveal feature importance

### ✅ 2. Fast Training
- Closed-form solution (Normal Equation) or efficient gradient descent
- Scales well to large datasets

### ✅ 3. Strong Baseline
- Good starting point for any regression problem
- Easy to compare against more complex models

### ✅ 4. Low Risk of Overfitting (with few features)
- Simple model is less likely to overfit on small datasets

---

## Limitations of Linear Regression

### ❌ 1. Assumes Linearity
- Cannot capture non-linear relationships without feature engineering

### ❌ 2. Sensitive to Outliers
- Outliers can significantly distort the regression line

### ❌ 3. Multicollinearity Issues
- Highly correlated features can make coefficients unstable

### ❌ 4. Only Continuous Outputs
- Not suitable for classification tasks → use Logistic Regression

---

## Evaluation Metrics

| Metric | Formula / Meaning |
|--------|-------------------|
| **MSE** | Mean of squared errors — penalizes large errors |
| **RMSE** | Square root of MSE — in same units as target |
| **MAE** | Mean of absolute errors — robust to outliers |
| **R² Score** | Proportion of variance explained (0 to 1) |

---

## Typical Use Cases

- Revenue prediction from ad spend
- House price prediction
- Sales forecasting
- Demand estimation
- Risk scoring (insurance, finance)

---

## One-Liner Summary (Interview-Ready)

> **Linear Regression fits a straight line to data to predict continuous outcomes, minimizing the sum of squared errors between predictions and actual values.**

---

---

# Logistic Regression

## What is Logistic Regression?

**Logistic Regression** is a supervised learning algorithm used for **classification tasks**. Despite its name, it is a **classification** model, not a regression model.

> **It predicts the probability that an input belongs to a particular class using the logistic (sigmoid) function.**

### The equation

\[
P(y=1) = \frac{1}{1 + e^{-(\beta_0 + \beta_1 x)}}
\]

Where:
- \(P(y=1)\) = probability of the positive class
- \(\beta_0\) = intercept
- \(\beta_1\) = coefficient
- \(e\) = Euler's number
- The sigmoid function maps any real number to the range (0, 1)

---

## Why Logistic Regression?

Logistic regression is used when:
- The target variable is **categorical** (usually binary: 0 or 1)
- You need **probabilistic output** (not just a label)
- You need an **interpretable** classification model
- You want a **baseline classifier**

---

## Core Idea (Intuition)

Logistic regression transforms a linear combination of features through the **sigmoid function** to produce a probability:

```
Linear part:     z = β₀ + β₁x
Sigmoid:         P = 1 / (1 + e^(-z))
Decision:        If P ≥ 0.5 → Class 1, else → Class 0
```

The S-shaped sigmoid curve squashes any input to a value between 0 and 1, making it interpretable as a probability.

---

## Key Components

### 1. Sigmoid (Logistic) Function
- Maps linear output to probability (0, 1)
- Smooth, differentiable curve
- Output = 0.5 at the decision boundary

### 2. Log-Odds (Logit)
The linear part predicts the **log-odds** of the positive class:

\[
\log\left(\frac{P}{1-P}\right) = \beta_0 + \beta_1 x
\]

### 3. Decision Threshold
- Default: 0.5
- Can be adjusted based on the cost of false positives vs. false negatives
- Lower threshold → more positive predictions (higher recall)
- Higher threshold → fewer positive predictions (higher precision)

### 4. Loss Function (Log Loss / Binary Cross-Entropy)

\[
\text{Loss} = -\frac{1}{n} \sum [y_i \log(\hat{y}_i) + (1 - y_i) \log(1 - \hat{y}_i)]
\]

---

## Key Characteristics

| Property | Logistic Regression |
|--------|------|
| Output type | Probability → class label |
| Relationship | Linear decision boundary |
| Loss function | Binary Cross-Entropy (Log Loss) |
| Interpretability | ✅ High |
| Output range | (0, 1) via sigmoid |

---

## Linear Regression vs Logistic Regression

| Aspect | Linear Regression | Logistic Regression |
|------|-------------------|---------------------|
| Task | Regression | Classification |
| Output | Continuous value | Probability (0 to 1) |
| Target variable | Continuous | Categorical (binary) |
| Function | Linear | Sigmoid |
| Loss function | MSE | Log Loss |
| Decision boundary | N/A | Linear |
| Output range | (−∞, +∞) | (0, 1) |
| Example | Predict revenue | Predict renewal (Yes/No) |

---

## Types of Logistic Regression

| Type | Description |
|------|-------------|
| **Binary** | Two classes (0 or 1) — most common |
| **Multinomial** | More than two classes (e.g., Red/Blue/Green) |
| **Ordinal** | Ordered categories (e.g., Low/Medium/High) |

---

## Advantages of Logistic Regression

### ✅ 1. Probabilistic Output
- Returns probabilities, not just labels
- Useful for risk scoring and ranking

### ✅ 2. Interpretability
- Coefficients show feature importance and direction
- Odds ratios are easy to explain to stakeholders

### ✅ 3. Efficient Training
- Fast to train even on large datasets
- No iterative tuning of hyperparameters needed (basic form)

### ✅ 4. Strong Baseline Classifier
- Often performs surprisingly well
- Good benchmark for comparing complex models

### ✅ 5. Works Well with Small Datasets
- Less prone to overfitting than complex models

---

## Limitations of Logistic Regression

### ❌ 1. Assumes Linear Decision Boundary
- Cannot capture complex non-linear patterns
- Needs feature engineering for non-linear relationships

### ❌ 2. Sensitive to Outliers
- Extreme values can shift the sigmoid curve

### ❌ 3. Not Suitable for Complex Tasks
- Deep learning and ensemble methods outperform it on complex data

### ❌ 4. Requires Feature Independence
- Highly correlated features can make coefficients unreliable

---

## Evaluation Metrics for Classification

| Metric | Description |
|--------|-------------|
| **Accuracy** | Proportion of correct predictions |
| **Precision** | Of predicted positives, how many are actually positive |
| **Recall (Sensitivity)** | Of actual positives, how many were correctly predicted |
| **F1 Score** | Harmonic mean of precision and recall |
| **Confusion Matrix** | Table of TP, TN, FP, FN |
| **ROC-AUC** | Area under the receiver operating characteristic curve |

---

## Typical Use Cases

- Subscription renewal prediction
- Email spam detection
- Medical diagnosis (disease present / not present)
- Customer churn prediction
- Credit default prediction
- Fraud detection

---

## When to Use (Rule of Thumb)

✅ Use **Linear Regression** when:
- Target is continuous
- Relationship is approximately linear
- Interpretability is important

✅ Use **Logistic Regression** when:
- Target is categorical (binary)
- You need probabilities
- Interpretability is important
- You need a fast baseline classifier

❌ Avoid both when:
- Relationships are highly non-linear → use tree-based or neural network models
- Data has spatial structure → use CNN
- Data is sequential → use RNN / LSTM

---

## One-Liner Summary (Interview-Ready)

> **Logistic Regression uses the sigmoid function to model the probability of binary outcomes, providing an interpretable and efficient baseline classifier.**

---

## Complete Comparison: Linear vs Logistic Regression

| Aspect | Linear Regression | Logistic Regression |
|------|-------------------|---------------------|
| Type | Regression | Classification |
| Output | Continuous | Probability → Label |
| Function | y = mx + b | σ(z) = 1/(1+e⁻ᶻ) |
| Loss | MSE | Log Loss |
| Target | Continuous | Binary / Categorical |
| Metrics | R², RMSE, MAE | Accuracy, F1, AUC |
| Interpretability | ✅ High | ✅ High |
| Use case example | Predict revenue | Predict renewal |

---
