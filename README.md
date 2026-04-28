# Applied Machine Learning

A collection of machine learning projects covering regression, classification, clustering, dimensionality reduction, and deep learning.

## Notebooks

### Week 1 — Regression & Classification

📖 [Summarized Notes: Supervised Learning — Linear & Logistic Regression](wk1_supervised_learning.md)

| Notebook | Description |
|----------|-------------|
| `wk1_linear_ad_revenue_prediction.ipynb` | Uses **Linear Regression** to predict revenue from advertising spend. Models the relationship between ad budget and revenue for a smartwatch startup. |
| `wk1_ad_revenue_prediction.ipynb` | Alternate approach to the ad spend vs. revenue prediction problem using **Linear Regression**. Explores the impact of increasing advertising budget on expected revenue. |
| `wk1_logistic_subscription_renewal_prediction.ipynb` | Applies **Logistic Regression** to predict whether fitness platform users will renew their subscriptions based on weekly usage hours. |
| `wk1_subscription_renewal_prediction.ipynb` | Another take on the subscription renewal prediction problem using **Logistic Regression**. Recommends targeting thresholds for at-risk users. |

### Week 2 — Linear Algebra

| Notebook | Description |
|----------|-------------|
| `wk2_linear_algebra.ipynb` | Explores **linear algebra** fundamentals including matrix operations, eigenvalues, and transformations using multivariate Gaussian distributions. |

### Week 3 — Clustering

📖 [Summarized Notes: Unsupervised Learning & Clustering](wk3_unsupervised_learning_clustering.md)

| Notebook | Description |
|----------|-------------|
| `wk3_k-means_clustering.ipynb` | Applies **K-Means Clustering** for image color quantization. Reduces the number of colors in an image by grouping similar pixel values into clusters. |

### Week 4 — Dimensionality Reduction

📖 [Summarized Notes: Dimensionality Reduction & PCA](wk4_dimensionality_reduction.md)

| Notebook | Description |
|----------|-------------|
| `wk4_dimensionality_reduction.ipynb` | Demonstrates **PCA (Principal Component Analysis)** on the MNIST handwritten digits dataset. Explores how high-dimensional image data can be projected into lower dimensions while preserving structure. |

### Week 5 — Support Vector Machines

📖 [Summarized Notes: Support Vector Machines (SVM)](wk5_support_vector_machines.md)

| Notebook | Description |
|----------|-------------|
| `wk5_support_vector_machine_iris.ipynb` | Uses a **Support Vector Machine (SVM)** to classify Iris plant species (Setosa vs. Versicolor) based on sepal and petal measurements. Includes model evaluation with confusion matrix and classification report. |

### Week 7 — Deep Learning

📖 [Summarized Notes: Neural Networks — FCNN, CNN, RNN & GAN](wk7_neural_networks.md)

| Notebook | Description |
|----------|-------------|
| `wk7_fcnn_mnist.ipynb` | Builds a **Fully-Connected Neural Network (FCNN)** with Dense layers to classify MNIST handwritten digits (10-class classification). Serves as a baseline deep learning approach for image recognition. |
| `wk7_cnn_mnist.ipynb` | Designs a **Convolutional Neural Network (CNN)** with two Conv2D and two MaxPooling2D layers for MNIST digit recognition. Leverages spatial feature extraction to improve accuracy over the FCNN baseline. |
| `wk7_lstm_imdb.ipynb` | Implements an **LSTM-based Recurrent Neural Network** for binary sentiment classification on the IMDB movie reviews dataset (positive vs. negative). Processes sequential text data using word embeddings and long short-term memory units. |
