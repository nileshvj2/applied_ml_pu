# This document covers summarized notes of Unsupervised Learning and Clustering.



# Unsupervised Learning

## What is Unsupervised Learning?

**Unsupervised Learning** is a type of machine learning where the model learns from **unlabeled data** — there are no predefined correct outputs.

> **The model discovers hidden patterns, structures, and relationships in data without being told what to look for.**

### Two main types
1. **Clustering** — grouping similar data points together
2. **Dimensionality Reduction** — reducing the number of features while preserving structure

---

## Why Unsupervised Learning?

Unsupervised learning is used when:
- You have **no labeled data** (labels are expensive or unavailable)
- You want to **discover hidden structure** in data
- You need to **explore data** before applying supervised methods
- You want to **reduce dimensionality** for visualization or efficiency

---

## Core Idea (Intuition)

Instead of learning a mapping from input → output (supervised), unsupervised learning finds **structure within the inputs themselves**:

- Which data points are **similar** to each other? → Clustering
- What are the **underlying factors** that explain the data? → Dimensionality Reduction
- What does a **normal** data point look like? → Anomaly Detection

---

## Key Characteristics

| Property | Unsupervised Learning |
|--------|------|
| Training data | Unlabeled (inputs only) |
| Goal | Discover patterns / structure |
| Types | Clustering, Dimensionality Reduction, Anomaly Detection |
| Evaluation | Often subjective (silhouette score, inertia, visual inspection) |
| Feedback | ❌ No ground truth to compare against |

---

## Supervised vs Unsupervised Learning

| Aspect | Supervised Learning | Unsupervised Learning |
|------|---------------------|----------------------|
| Labels | ✅ Required | ❌ Not needed |
| Goal | Predict outcomes | Discover patterns |
| Output | Known target variable | Clusters / components / anomalies |
| Training signal | Error between prediction and label | Internal structure (distance, variance) |
| Evaluation | Accuracy, MSE, F1 | Silhouette score, inertia, explained variance |
| Examples | Regression, Classification | Clustering, PCA, Anomaly Detection |
| Data requirement | Labeled data (expensive) | Unlabeled data (abundant) |
| Use case | Predict house price, classify email | Segment customers, compress images |

---

## Typical Use Cases

- Customer segmentation
- Market basket analysis
- Image compression
- Anomaly / fraud detection
- Topic modeling in text
- Gene expression analysis
- Exploratory data analysis

---

## One-Liner Summary (Interview-Ready)

> **Unsupervised learning discovers hidden patterns and structures in unlabeled data, commonly through clustering and dimensionality reduction.**

---

---

# Clustering

## What is Clustering?

**Clustering** is an unsupervised learning technique that groups data points into **clusters** such that points within the same cluster are more **similar** to each other than to points in other clusters.

> **The goal is to partition data into meaningful groups without any prior labels.**

### Basic concept
```
Data Points → Clustering Algorithm → Groups (Clusters)
```

No labels are provided — the algorithm discovers the groupings on its own.

---

## Why Clustering?

Clustering is used when:
- You want to **segment** data into natural groups
- You need to **understand structure** in your data
- Labels are **unavailable** or too expensive to obtain
- You want to **summarize** large datasets into representative groups

---

## Core Idea (Intuition)

Clustering algorithms use a **similarity or distance measure** to determine which data points belong together:

- **Similar points** → same cluster
- **Dissimilar points** → different clusters

Common distance measures:
- **Euclidean distance** — straight-line distance (most common)
- **Manhattan distance** — sum of absolute differences
- **Cosine similarity** — angle between vectors (used in text/NLP)

---

## Applications of Clustering

| Domain | Application |
|--------|-------------|
| Marketing | Customer segmentation based on behavior |
| Healthcare | Grouping patients by symptoms or genetic profiles |
| Retail | Market basket analysis, product categorization |
| Image Processing | Image compression, color quantization |
| Biology | Gene expression clustering, species grouping |
| Social Media | Community detection, user profiling |
| Cybersecurity | Anomaly detection, network intrusion grouping |
| Document Analysis | Topic clustering, news article grouping |
| Geography | Spatial data analysis, urban planning |

---

## Key Characteristics

| Property | Clustering |
|--------|------|
| Learning type | Unsupervised |
| Input | Unlabeled data |
| Output | Cluster assignments |
| Relationship modeled | Similarity / distance |
| Number of clusters | Predefined or discovered |

---

---

# Flat vs Hierarchical Clustering

## Overview

Clustering algorithms can be broadly divided into two categories based on how they form clusters:

| Aspect | Flat (Partitional) Clustering | Hierarchical Clustering |
|------|------|------|
| Structure | Single-level partition | Tree-like hierarchy (dendrogram) |
| Number of clusters | Must be specified in advance | Can be determined after the fact |
| Output | Cluster assignments | Nested cluster tree |
| Scalability | ✅ Fast, scales well | ❌ Slower, O(n²) or worse |
| Flexibility | Fixed \(k\) | Cut dendrogram at any level |
| Example algorithms | K-Means, K-Medoids | Agglomerative, Divisive |

---

## Flat (Partitional) Clustering

### How it works
- Divides data into **k non-overlapping groups** in a single step
- Each data point belongs to **exactly one cluster**
- Requires the number of clusters \(k\) to be specified beforehand

### Characteristics
- ✅ Fast and efficient — O(n × k × iterations)
- ✅ Scales to large datasets
- ❌ Must choose \(k\) in advance
- ❌ Sensitive to initialization
- ❌ No hierarchy — cannot explore different granularities

### Examples
- **K-Means** — most popular flat clustering algorithm
- **K-Medoids (PAM)** — uses actual data points as centers
- **Mini-Batch K-Means** — faster variant for large datasets

---

## Hierarchical Clustering

### How it works
- Builds a **tree of clusters** (dendrogram) that shows how clusters merge or split
- Two approaches:
  - **Agglomerative (bottom-up)** — starts with each point as its own cluster, merges closest pairs
  - **Divisive (top-down)** — starts with one cluster, recursively splits

### Characteristics
- ✅ No need to specify \(k\) in advance
- ✅ Produces a dendrogram — visual and interpretable
- ✅ Can cut at any level to get different numbers of clusters
- ❌ Slower — O(n²) time, O(n²) space
- ❌ Not suitable for very large datasets
- ❌ Once merged/split, cannot be undone (greedy)

### Linkage Methods (Agglomerative)

| Linkage | Distance Between Clusters |
|---------|--------------------------|
| **Single** | Minimum distance between any two points |
| **Complete** | Maximum distance between any two points |
| **Average** | Average distance between all pairs of points |
| **Ward's** | Minimizes total within-cluster variance |

---

## When to Use Which?

✅ Use **Flat Clustering** when:
- You know the number of clusters
- Dataset is large
- Speed is important

✅ Use **Hierarchical Clustering** when:
- You don't know the number of clusters
- You want to explore cluster structure at multiple levels
- Dataset is small to medium-sized
- You need a visual dendrogram

---

---

# Types of Clustering Algorithms

## Overview of Popular Methods

| Algorithm | Type | Key Idea | Cluster Shape | Requires k? |
|-----------|------|----------|---------------|-------------|
| **K-Means** | Flat | Minimize within-cluster variance | Spherical | ✅ Yes |
| **K-Medoids (PAM)** | Flat | Uses actual data points as centers | Spherical | ✅ Yes |
| **DBSCAN** | Density-based | Groups dense regions, marks outliers | Arbitrary | ❌ No |
| **Agglomerative** | Hierarchical | Bottom-up merging | Depends on linkage | ❌ No |
| **Gaussian Mixture Model (GMM)** | Model-based | Fits Gaussian distributions | Elliptical | ✅ Yes |
| **Mean Shift** | Density-based | Moves points toward density peaks | Arbitrary | ❌ No |
| **Spectral Clustering** | Graph-based | Uses eigenvectors of similarity matrix | Arbitrary | ✅ Yes |

---

## 1. DBSCAN (Density-Based Spatial Clustering)

### Core Idea
Groups points that are **densely packed together** and marks points in low-density regions as **outliers (noise)**.

### Key Parameters
- **eps (ε)** — maximum distance between two points to be considered neighbors
- **min_samples** — minimum number of points to form a dense region

### Characteristics
- ✅ Discovers clusters of **arbitrary shape**
- ✅ Automatically detects **outliers**
- ✅ Does **not require** number of clusters
- ❌ Struggles with **varying density** clusters
- ❌ Sensitive to eps and min_samples parameters

### Best for
- Spatial data, geographic analysis
- Data with noise and outliers
- Non-spherical cluster shapes

---

## 2. Agglomerative Hierarchical Clustering

### Core Idea
Starts with each point as its own cluster, then **iteratively merges** the two closest clusters until one cluster remains.

### Characteristics
- ✅ Produces a **dendrogram** for visual analysis
- ✅ Flexible — cut at any level for different \(k\)
- ✅ Works with any distance metric
- ❌ O(n²) complexity — slow for large datasets
- ❌ Greedy — merges cannot be undone

### Best for
- Exploratory analysis
- Gene expression data
- Small to medium datasets

---

## 3. Gaussian Mixture Model (GMM)

### Core Idea
Assumes data is generated from a **mixture of Gaussian distributions**. Each cluster is modeled as a Gaussian with its own mean and covariance.

### Characteristics
- ✅ **Soft clustering** — assigns probabilities to each cluster
- ✅ Handles **elliptical** cluster shapes
- ✅ More flexible than K-Means
- ❌ Requires number of clusters
- ❌ Can converge to poor solutions (sensitive to initialization)

### Best for
- Data with overlapping clusters
- When probabilistic assignments are needed
- Elliptically shaped clusters

---

## 4. Mean Shift

### Core Idea
Iteratively shifts each point toward the **mode (peak)** of the local density. Points that converge to the same peak form a cluster.

### Characteristics
- ✅ Does **not require** number of clusters
- ✅ Finds clusters of **arbitrary shape**
- ❌ Computationally expensive — O(n²)
- ❌ Requires bandwidth parameter

### Best for
- Image segmentation
- Object tracking
- When number of clusters is unknown

---

## 5. Spectral Clustering

### Core Idea
Builds a **similarity graph** from the data, then uses the **eigenvectors** of the graph Laplacian to reduce dimensionality before applying K-Means.

### Characteristics
- ✅ Handles **non-convex** cluster shapes
- ✅ Works well when clusters are defined by connectivity
- ❌ Requires number of clusters
- ❌ Expensive for large datasets — O(n³)

### Best for
- Image segmentation
- Community detection in social networks
- Non-linearly separable data

---

## Algorithm Comparison

| Aspect | K-Means | DBSCAN | Hierarchical | GMM |
|------|---------|--------|-------------|-----|
| Speed | ✅ Fast | ⚠️ Medium | ❌ Slow | ⚠️ Medium |
| Cluster shape | Spherical | Arbitrary | Depends | Elliptical |
| Handles noise | ❌ No | ✅ Yes | ❌ No | ⚠️ Somewhat |
| Requires k | ✅ Yes | ❌ No | ❌ No | ✅ Yes |
| Soft assignment | ❌ No | ❌ No | ❌ No | ✅ Yes |
| Scalability | ✅ High | ⚠️ Medium | ❌ Low | ⚠️ Medium |

---

---

# K-Means Clustering

## What is K-Means?

**K-Means** is the most popular flat clustering algorithm. It partitions data into **k clusters** by iteratively assigning points to the nearest cluster center and updating the centers.

> **K-Means minimizes the within-cluster sum of squared distances (inertia) by iterating between assignment and update steps.**

---

## How K-Means Works (Algorithm)

### Step-by-step

1. **Initialize** — randomly select \(k\) initial centroids
2. **Assign** — assign each data point to the nearest centroid
3. **Update** — recalculate each centroid as the mean of its assigned points
4. **Repeat** — iterate steps 2-3 until centroids stop moving (convergence)

```
Initialize k centroids randomly
Repeat until convergence:
    For each point: assign to nearest centroid
    For each centroid: update to mean of assigned points
```

---

## Core Idea (Intuition)

K-Means minimizes the **within-cluster sum of squares (WCSS / Inertia)**:

\[
J = \sum_{i=1}^{k} \sum_{x \in C_i} \|x - \mu_i\|^2
\]

Where:
- \(k\) = number of clusters
- \(C_i\) = set of points in cluster \(i\)
- \(\mu_i\) = centroid (mean) of cluster \(i\)
- \(\|x - \mu_i\|^2\) = squared Euclidean distance

---

## Key Characteristics

| Property | K-Means |
|--------|------|
| Type | Flat / Partitional |
| Distance metric | Euclidean |
| Cluster shape | Spherical (convex) |
| Complexity | O(n × k × iterations) |
| Deterministic | ❌ No (depends on initialization) |
| Requires k | ✅ Yes |

---

## How to Choose k (Number of Clusters)

### 1. Elbow Method
- Plot inertia (WCSS) vs. number of clusters
- Look for the **"elbow"** — where the rate of decrease sharply changes
- The elbow point suggests the optimal \(k\)

### 2. Silhouette Score
- Measures how well each point fits its cluster vs. the nearest neighbor cluster
- Range: −1 to 1 (higher is better)
- Choose \(k\) that maximizes the average silhouette score

### 3. Gap Statistic
- Compares inertia to that of a random uniform distribution
- Choose \(k\) where the gap is largest

### 4. Domain Knowledge
- Sometimes the number of clusters is known from the business context

---

## Advantages of K-Means

### ✅ 1. Simplicity
- Easy to understand and implement
- Intuitive assign-and-update logic

### ✅ 2. Speed
- Very fast — O(n × k × iterations)
- Scales well to large datasets

### ✅ 3. Scalability
- Works with millions of data points
- Mini-Batch K-Means makes it even faster

### ✅ 4. Guaranteed Convergence
- Always converges (though possibly to a local minimum)

---

## Limitations of K-Means

### ❌ 1. Must Specify k
- Number of clusters must be chosen in advance
- Wrong \(k\) leads to poor results

### ❌ 2. Sensitive to Initialization
- Different initial centroids → different results
- **Solution:** K-Means++ initialization (smarter centroid seeding)

### ❌ 3. Assumes Spherical Clusters
- Struggles with non-convex, elongated, or irregular shapes
- All clusters assumed to have similar size

### ❌ 4. Sensitive to Outliers
- Outliers can pull centroids away from the true center
- **Solution:** use K-Medoids or remove outliers first

### ❌ 5. Only Hard Assignment
- Each point belongs to exactly one cluster
- No probability of membership (unlike GMM)

---

## K-Means Variants

| Variant | Improvement |
|---------|-------------|
| **K-Means++** | Smarter initialization — spreads initial centroids apart |
| **Mini-Batch K-Means** | Uses random subsets for faster training on large data |
| **K-Medoids (PAM)** | Uses actual data points as centers — robust to outliers |
| **Bisecting K-Means** | Hierarchical approach — repeatedly splits the largest cluster |

---

## Typical Use Cases

- Image color quantization (reduce number of colors)
- Customer segmentation
- Document clustering
- Market segmentation
- Anomaly detection (points far from all centroids)
- Feature learning (as a preprocessing step)
- Data compression

---

## Evaluation Metrics for Clustering

| Metric | Description | Range |
|--------|-------------|-------|
| **Inertia (WCSS)** | Sum of squared distances to centroids | Lower is better |
| **Silhouette Score** | Cohesion vs. separation | −1 to 1 (higher is better) |
| **Davies-Bouldin Index** | Ratio of within-cluster to between-cluster distance | Lower is better |
| **Calinski-Harabasz Index** | Ratio of between-cluster to within-cluster variance | Higher is better |
| **Adjusted Rand Index** | Agreement with ground truth (if available) | −1 to 1 |

---

## When to Use K-Means (Rule of Thumb)

✅ Use **K-Means** when:
- Clusters are roughly **spherical and similar in size**
- You know or can estimate **k**
- Dataset is **large** and speed matters
- You need a **simple baseline** clustering

❌ Avoid K-Means when:
- Clusters have **irregular shapes** → use DBSCAN
- Data has many **outliers** → use K-Medoids or DBSCAN
- You don't know **k** and cannot estimate it → use DBSCAN or Hierarchical
- You need **soft assignments** → use GMM

---

## One-Liner Summary (Interview-Ready)

> **K-Means partitions data into k spherical clusters by iteratively assigning points to the nearest centroid and updating centroids to minimize within-cluster variance.**

---
