# This document covers summarized notes of Support Vector Machines (SVM).



# Support Vector Machines (SVM)

## What is an SVM?

A **Support Vector Machine (SVM)** is a supervised learning algorithm used primarily for **classification** (and sometimes regression). It finds the **optimal hyperplane** that separates data points of different classes with the **maximum margin**.

> **SVM finds the decision boundary that maximizes the distance between the closest points of each class, called support vectors.**

### Basic concept
```
Data Points → Find Optimal Hyperplane → Classify New Points
```

---

## Why SVM?

SVMs are used when:
- You need a **robust classifier** that generalizes well
- Data is **high-dimensional** (many features)
- You have a **small to medium-sized** dataset
- You need a model that handles **non-linear boundaries** (via kernels)

---

## Core Idea (Intuition)

SVM looks for the **hyperplane** that best separates two classes:

\[
f(x) = w \cdot x + b
\]

Where:
- \(w\) = weight vector (normal to the hyperplane)
- \(x\) = input feature vector
- \(b\) = bias term
- Decision: if \(f(x) > 0\) → Class 1, if \(f(x) < 0\) → Class 0

The **margin** is the distance between the hyperplane and the nearest data points from each class. SVM **maximizes this margin**.

\[
\text{Margin} = \frac{2}{\|w\|}
\]

---

## Key Components

### 1. Hyperplane
- The decision boundary that separates classes
- In 2D: a line; in 3D: a plane; in higher dimensions: a hyperplane

### 2. Support Vectors
- The **closest data points** to the hyperplane from each class
- These points **define** the margin and the hyperplane
- Removing non-support-vector points does not change the model

### 3. Margin
- The gap between the hyperplane and the support vectors
- **Hard margin** — no misclassifications allowed (requires linearly separable data)
- **Soft margin** — allows some misclassifications for better generalization

### 4. Regularization Parameter (C)
- Controls the trade-off between **maximizing margin** and **minimizing errors**
- **Large C** — narrow margin, fewer errors (may overfit)
- **Small C** — wide margin, more errors allowed (better generalization)

---

## Key Characteristics

| Property | SVM |
|--------|------|
| Type | Supervised (classification / regression) |
| Decision boundary | Hyperplane with maximum margin |
| Key elements | Support vectors, margin, kernel |
| Works best with | Small to medium datasets, high-dimensional data |
| Output | Class label (or distance to hyperplane) |

---

## The Kernel Trick

### Problem
Many real-world datasets are **not linearly separable** in the original feature space.

### Solution
The **kernel trick** maps data into a **higher-dimensional space** where a linear separator exists, without explicitly computing the transformation.

\[
K(x_i, x_j) = \phi(x_i) \cdot \phi(x_j)
\]

### Common Kernels

| Kernel | Formula | Best For |
|--------|---------|----------|
| **Linear** | \(K(x_i, x_j) = x_i \cdot x_j\) | Linearly separable data |
| **Polynomial** | \(K(x_i, x_j) = (x_i \cdot x_j + c)^d\) | Moderate non-linearity |
| **RBF (Gaussian)** | \(K(x_i, x_j) = e^{-\gamma \|x_i - x_j\|^2}\) | Most common, handles complex boundaries |
| **Sigmoid** | \(K(x_i, x_j) = \tanh(\alpha x_i \cdot x_j + c)\) | Neural network-like behavior |

### RBF Kernel Parameter (γ)
- **Large γ** — tight Gaussian, complex boundary (may overfit)
- **Small γ** — broad Gaussian, smoother boundary (may underfit)

---

## Hard Margin vs Soft Margin

| Aspect | Hard Margin | Soft Margin |
|------|-------------|-------------|
| Misclassifications | ❌ Not allowed | ✅ Some allowed |
| Data requirement | Must be linearly separable | Any data |
| Overfitting risk | Higher | Lower |
| Controlled by | N/A | C parameter |
| Practical use | Rare | Standard |

---

## SVM for Multi-Class Classification

SVM is inherently a **binary classifier**. For multi-class problems, two strategies are used:

| Strategy | Description |
|----------|-------------|
| **One-vs-One (OvO)** | Train \(\binom{k}{2}\) classifiers for each pair of classes; final class = majority vote |
| **One-vs-Rest (OvR)** | Train \(k\) classifiers, each separating one class from all others; final class = highest confidence |

---

## Advantages of SVM

### ✅ 1. Effective in High Dimensions
- Works well when number of features exceeds number of samples
- Common in text classification, gene expression analysis

### ✅ 2. Robust to Overfitting
- Margin maximization provides built-in regularization
- Especially effective with proper kernel and C selection

### ✅ 3. Versatile via Kernels
- Linear, polynomial, RBF — handles different data geometries
- The kernel trick avoids expensive explicit transformations

### ✅ 4. Memory Efficient
- Only **support vectors** are stored (not the full dataset)
- Model size depends on support vectors, not dataset size

### ✅ 5. Clear Geometric Interpretation
- Decision boundary and margin are visually intuitive
- Easy to understand the classification logic

---

## Limitations of SVM

### ❌ 1. Slow on Large Datasets
- Training complexity: O(n² to n³)
- Not practical for datasets with millions of samples

### ❌ 2. Sensitive to Feature Scaling
- Features must be **standardized** before training
- Unscaled features can distort the margin

### ❌ 3. Difficult Hyperparameter Tuning
- C, γ, and kernel choice significantly affect performance
- Requires cross-validation (grid search)

### ❌ 4. No Direct Probability Output
- Standard SVM outputs class labels, not probabilities
- Probabilities can be estimated via Platt scaling (but adds computation)

### ❌ 5. Not Ideal for Noisy Data
- Overlapping classes with lots of noise can degrade performance
- Soft margin helps but doesn't fully solve the problem

---

## SVM vs Other Classifiers

| Aspect | SVM | Logistic Regression | Decision Tree | KNN |
|------|-----|---------------------|---------------|-----|
| Decision boundary | Maximum margin hyperplane | Linear (sigmoid) | Axis-aligned splits | Distance-based |
| Handles non-linear | ✅ Via kernels | ❌ No (without engineering) | ✅ Naturally | ✅ Naturally |
| Scalability | ⚠️ Medium | ✅ High | ✅ High | ❌ Slow at prediction |
| Interpretability | ⚠️ Medium | ✅ High | ✅ High | ❌ Low |
| Overfitting risk | Low (with margin) | Medium | High (without pruning) | High (small k) |

---

## Typical Use Cases

- Text classification and spam detection
- Image classification
- Bioinformatics (gene expression, protein classification)
- Handwriting recognition
- Medical diagnosis
- Face detection
- Anomaly detection (One-Class SVM)
- Iris species classification

---

## Important Preprocessing Steps

1. **Feature Scaling** — standardize features to zero mean and unit variance (critical for SVM)
2. **Train-Test Split** — evaluate generalization on unseen data
3. **Cross-Validation** — tune C and γ using grid search with cross-validation
4. **Handle Class Imbalance** — use `class_weight='balanced'` if classes are imbalanced

---

## Evaluation Metrics

| Metric | Description |
|--------|-------------|
| **Accuracy** | Proportion of correct predictions |
| **Precision** | Of predicted positives, how many are actually positive |
| **Recall** | Of actual positives, how many were correctly predicted |
| **F1 Score** | Harmonic mean of precision and recall |
| **Confusion Matrix** | Table of TP, TN, FP, FN |
| **Support Vectors Count** | Number of support vectors (fewer = simpler model) |

---

## When to Use SVM (Rule of Thumb)

✅ Use **SVM** when:
- Dataset is **small to medium** sized
- Data is **high-dimensional**
- You need a **non-linear decision boundary** (use RBF kernel)
- Clear margin of separation exists

❌ Avoid SVM when:
- Dataset is **very large** (millions of samples) → use neural networks or ensemble methods
- You need **probabilistic outputs** → use Logistic Regression
- You need **interpretability** → use Decision Trees
- Data is **very noisy** with heavy overlap

---

## One-Liner Summary (Interview-Ready)

> **SVM finds the optimal hyperplane that maximizes the margin between classes, using support vectors and the kernel trick to handle linear and non-linear classification tasks.**

---
