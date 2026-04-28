# This document covers summarized notes of Dimensionality Reduction and PCA.



# Dimensionality Reduction

## What is Dimensionality Reduction?

**Dimensionality Reduction** is the process of reducing the number of features (dimensions) in a dataset while preserving as much meaningful information as possible.

> **It transforms high-dimensional data into a lower-dimensional representation, keeping the essential structure and patterns.**

### Basic concept
```
High-Dimensional Data (d features) → Dimensionality Reduction → Low-Dimensional Data (k features, k << d)
```

---

## Why Dimensionality Reduction?

Dimensionality reduction is used when:
- Data has **too many features** (hundreds or thousands)
- Many features are **redundant or correlated**
- You need to **visualize** high-dimensional data in 2D or 3D
- You want to **speed up** training of ML models
- You need to fight the **curse of dimensionality**

---

## The Curse of Dimensionality

As the number of dimensions increases:
- Data becomes **increasingly sparse**
- Distance metrics become **less meaningful** (all points become equidistant)
- Models require **exponentially more data** to generalize
- Overfitting risk **increases**

Dimensionality reduction directly combats these problems.

---

## Core Idea (Intuition)

High-dimensional data often lies on or near a **lower-dimensional structure** (manifold). Dimensionality reduction finds this structure:

- **Linear methods** — project data onto lower-dimensional subspaces (PCA, LDA)
- **Non-linear methods** — unfold curved manifolds (t-SNE, UMAP, autoencoders)

---

## Key Characteristics

| Property | Dimensionality Reduction |
|--------|------|
| Learning type | Unsupervised (usually) |
| Input | High-dimensional data |
| Output | Low-dimensional representation |
| Goal | Preserve structure, remove redundancy |
| Evaluation | Explained variance, reconstruction error |

---

## Types of Dimensionality Reduction

| Type | Method | Approach |
|------|--------|----------|
| **Feature Selection** | Select a subset of original features | Keeps original features, discards the rest |
| **Feature Extraction** | Create new features from combinations | Transforms features into a new space |

### Feature Selection vs Feature Extraction

| Aspect | Feature Selection | Feature Extraction |
|------|-------------------|-------------------|
| Original features | ✅ Preserved | ❌ Transformed |
| Interpretability | ✅ High | ⚠️ Lower |
| Optimality | ⚠️ May miss interactions | ✅ Captures correlations |
| Examples | Filter, Wrapper, Embedded | PCA, t-SNE, Autoencoders |

---

## Popular Dimensionality Reduction Methods

| Method | Type | Linear? | Preserves | Best For |
|--------|------|---------|-----------|----------|
| **PCA** | Extraction | ✅ Yes | Global variance | General-purpose, compression |
| **LDA** | Extraction | ✅ Yes | Class separability | Supervised classification |
| **t-SNE** | Extraction | ❌ No | Local neighborhoods | 2D/3D visualization |
| **UMAP** | Extraction | ❌ No | Local + global structure | Visualization, clustering |
| **Autoencoders** | Extraction | ❌ No | Learned features | Complex non-linear data |
| **Random Projection** | Extraction | ✅ Yes | Pairwise distances | Very high dimensions |

---

## When to Use Dimensionality Reduction

✅ Use when:
- Dataset has **many correlated features**
- You need to **visualize** high-dimensional data
- Models are **overfitting** due to too many features
- Training is **too slow** with all features
- You want to **compress** data for storage

❌ Avoid when:
- You have **few features** already
- **Interpretability** of individual features is critical
- Information loss is unacceptable

---

---

# PCA (Principal Component Analysis)

## What is PCA?

**PCA** is the most widely used linear dimensionality reduction technique. It finds the directions (principal components) along which the data **varies the most** and projects the data onto those directions.

> **PCA transforms correlated features into a smaller set of uncorrelated components that capture the maximum variance in the data.**

---

## How PCA Works (Algorithm)

### Step-by-step

1. **Center the data** — subtract the mean from each feature
2. **Compute the covariance matrix** — measures how features vary together
3. **Compute eigenvectors and eigenvalues** — eigenvectors are the principal components, eigenvalues indicate their importance
4. **Sort by eigenvalue** — largest eigenvalue = most important direction
5. **Select top k components** — choose how many dimensions to keep
6. **Project the data** — multiply original data by the selected eigenvectors

```
Center data → Covariance matrix → Eigendecomposition → Select top k → Project
```

---

## Core Idea (Intuition)

PCA finds the axes along which the data has the **maximum spread (variance)**:

\[
\text{Maximize: } \text{Var}(Xw) = w^T \Sigma w
\]

Where:
- \(X\) = centered data matrix
- \(w\) = principal component direction (unit vector)
- \(\Sigma\) = covariance matrix
- Subject to: \(\|w\| = 1\)

The first principal component captures the **most variance**, the second captures the next most (orthogonal to the first), and so on.

---

## Key Components

### 1. Principal Components
- New axes that are **linear combinations** of original features
- Each component is **orthogonal** (perpendicular) to all others
- Ordered by the amount of variance they explain

### 2. Eigenvalues
- Indicate **how much variance** each principal component captures
- Larger eigenvalue = more important component

### 3. Explained Variance Ratio
- Proportion of total variance captured by each component

\[
\text{Explained Variance Ratio}_i = \frac{\lambda_i}{\sum_{j=1}^{d} \lambda_j}
\]

### 4. Cumulative Explained Variance
- Sum of explained variance ratios up to component \(k\)
- Used to decide how many components to keep (e.g., keep 95% of variance)

---

## Key Characteristics

| Property | PCA |
|--------|------|
| Type | Linear, unsupervised |
| Input | Centered numerical data |
| Output | Uncorrelated principal components |
| Preserves | Maximum variance |
| Interpretability | ⚠️ Components are linear combinations (not individual features) |
| Scalability | ✅ Efficient for large datasets |

---

## How to Choose the Number of Components

### 1. Cumulative Explained Variance Plot
- Plot cumulative variance vs. number of components
- Choose \(k\) where the curve **plateaus** or reaches a threshold (e.g., 95%)

### 2. Scree Plot
- Plot eigenvalues in descending order
- Look for the **"elbow"** — where eigenvalues drop sharply

### 3. Kaiser's Rule
- Keep components with eigenvalues **> 1** (when using correlation matrix)

### 4. Reconstruction Error
- Measure how well reduced data reconstructs the original
- Choose \(k\) that keeps reconstruction error below a threshold

---

## Advantages of PCA

### ✅ 1. Reduces Dimensionality
- Compresses data while retaining most information
- Reduces storage, computation, and overfitting

### ✅ 2. Removes Correlation
- Components are uncorrelated — eliminates multicollinearity
- Beneficial for models that assume feature independence

### ✅ 3. Noise Reduction
- Discarding low-variance components removes noise
- Improves signal-to-noise ratio

### ✅ 4. Visualization
- Projects high-dimensional data to 2D or 3D for plotting
- Reveals cluster structure and outliers

### ✅ 5. Speed
- Computationally efficient (eigendecomposition or SVD)
- Scales well to large datasets

---

## Limitations of PCA

### ❌ 1. Linear Only
- Cannot capture **non-linear relationships**
- Use Kernel PCA, t-SNE, or UMAP for non-linear data

### ❌ 2. Reduced Interpretability
- Principal components are **mixtures of original features**
- Hard to explain what each component represents in domain terms

### ❌ 3. Sensitive to Scaling
- Features must be **standardized** before PCA
- Otherwise, features with larger scales dominate

### ❌ 4. Variance ≠ Importance
- Maximum variance direction is not always the most **informative** for the task
- Supervised methods like LDA may be better for classification

### ❌ 5. Information Loss
- Discarding components always loses some information
- Important patterns in low-variance directions may be lost

---

## PCA vs Other Methods

| Aspect | PCA | LDA | t-SNE | UMAP |
|------|-----|-----|-------|------|
| Type | Unsupervised | Supervised | Unsupervised | Unsupervised |
| Linear | ✅ Yes | ✅ Yes | ❌ No | ❌ No |
| Preserves | Variance | Class separation | Local neighborhoods | Local + global |
| Output dims | Any k | At most (classes − 1) | 2–3 | 2–3 |
| Scalability | ✅ High | ✅ High | ❌ Slow | ✅ Fast |
| Use case | Compression, preprocessing | Classification | Visualization | Visualization |

---

## Typical Use Cases

- Image compression (e.g., MNIST digits from 784 → 75 dimensions)
- Preprocessing before training ML models
- Visualization of high-dimensional datasets
- Noise reduction in signals and images
- Gene expression analysis
- Financial portfolio analysis
- Face recognition (Eigenfaces)

---

## Evaluation Metrics

| Metric | Description |
|--------|-------------|
| **Explained Variance Ratio** | Fraction of variance captured by each component |
| **Cumulative Explained Variance** | Total variance retained with \(k\) components |
| **Reconstruction Error** | Difference between original and reconstructed data |
| **Number of Components** | How many dimensions are needed for a given variance threshold |

---

## When to Use PCA (Rule of Thumb)

✅ Use **PCA** when:
- Data has **many correlated features**
- You need to **reduce dimensions** for speed or to fight overfitting
- You want to **visualize** high-dimensional data
- You need to **remove multicollinearity**

❌ Avoid PCA when:
- Features are already **uncorrelated and few**
- **Interpretability** of individual features is critical
- Relationships are **highly non-linear** → use t-SNE or UMAP
- You have **labeled data** and want class-aware reduction → use LDA

---

## One-Liner Summary (Interview-Ready)

> **PCA reduces dimensionality by projecting data onto the directions of maximum variance, transforming correlated features into a smaller set of uncorrelated principal components.**

---
