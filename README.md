# Numerical Methods for Data Analysis & Machine Learning

Individual academic project developed entirely in **MATLAB** as part of the Numerical Methods course in the BSc in Data Analytics.

The project consists of two extensive assignments covering numerical linear algebra, dimensionality reduction, image reconstruction, clustering, supervised dimensionality reduction and matrix factorization.

## Overview

The work explores how numerical methods can be used to uncover structure in high-dimensional datasets and build practical data-analysis and machine-learning algorithms.

Main topics include:

- Singular Value Decomposition (SVD)
- Principal Component Analysis (PCA)
- low-rank approximation
- image reconstruction
- K-means
- K-medoids
- Linear Discriminant Analysis (LDA)
- Non-negative Matrix Factorization (NMF)
- clustering evaluation
- algorithm initialization sensitivity
- computational-efficiency analysis

All implementations and experiments were developed in **MATLAB**.

---

## 1. SVD & Principal Component Analysis

The first part investigates dimensionality reduction using Singular Value Decomposition and Principal Component Analysis.

For a six-dimensional dataset, the singular-value spectrum showed that the first three components captured more than **95% of the cumulative singular-value contribution**, allowing the dataset to be represented effectively in a lower-dimensional subspace.

![PCA dimensionality analysis](figures/pca_dimensionality.png)

*Singular-value decay and cumulative contribution used to identify the effective dimensionality of the dataset.*

PCA projections were also used to investigate latent clustering structure in the data.

More details:

[`docs/dimensionality_reduction.md`](docs/dimensionality_reduction.md)

---

## 2. Low-Rank Image Reconstruction

SVD/PCA was applied to handwritten-digit images to investigate the trade-off between dimensionality reduction and reconstruction quality.

Images of digits `0`, `1`, `3`, and `7` were reconstructed using:

```text
k = 5, 10, 15, 20, 25
```

feature vectors.

As the number of retained components increased, reconstruction error decreased.

![Handwritten digit reconstruction error](figures/digit_reconstruction_error.png)

*Reconstruction-error norm as a function of the number of retained feature vectors.*

The experiment also showed that different digit shapes require different numbers of components to achieve comparable reconstruction quality.

---

## 3. Face Images & Low-Rank Approximation

Low-rank approximation was also applied to the Yale face dataset.

The analysis investigated:

- singular-value decay
- cumulative information captured
- feature-vector visualization
- face reconstruction
- residual images

![Yale face low-rank approximation](figures/yale_low_rank.png)

*Low-rank approximations of facial images using increasing numbers of singular components.*

In the analysed matrix, the first **150 singular values captured more than 95% of the cumulative singular-value contribution**, despite the matrix having rank 320.

This demonstrates the possibility of substantial dimensionality reduction while preserving most of the visually relevant information.

---

## 4. K-Means & K-Medoids

The second assignment focuses on unsupervised clustering.

Both **K-means and K-medoids were implemented directly in MATLAB**, including their iterative assignment and update procedures.

The algorithms were initially tested on handwritten digits and then applied to several datasets.

A specific experiment investigated sensitivity to initialization.

![K-means and K-medoids initialization comparison](figures/clustering_initialization1.png)
![K-means and K-medoids initialization comparison](figures/clustering_initialization.png)

*Comparison of K-means and K-medoids under a deliberately poor initialization.*

In the handwritten-digit experiment, K-means could converge to an incorrect clustering under poor initialization, while the corresponding K-medoids experiment recovered the expected grouping.

More details:

[`docs/clustering.md`](docs/clustering.md)

---

## 5. Computational Efficiency

The implementations were also benchmarked to compare computational cost.

For the handwritten-digit experiment:

```text
Average K-means execution time   ≈ 0.0189 s
Average K-medoids execution time ≈ 0.546 s
```

giving an execution-time ratio of approximately:

```text
K-medoids / K-means ≈ 28.9
```

![K-means vs K-medoids runtime](figures/clustering_runtime.png)

*Execution-time comparison between the MATLAB K-means and K-medoids implementations.*

The experiment illustrates an important practical trade-off: K-medoids can offer greater robustness in some clustering situations but at a substantially higher computational cost.

---

## 6. Clustering Across Multiple Datasets

The clustering algorithms were tested on datasets with different dimensionalities and structures, including:

- handwritten digits
- Iris
- breast biopsy data
- congressional voting data
- cardiac SPECT data
- Wine data

PCA was frequently used to visualize the resulting clusters in two or three dimensions.

The experiments demonstrate how clustering effectiveness depends strongly on the intrinsic separability and structure of the dataset.

---

## 7. Linear Discriminant Analysis

Linear Discriminant Analysis was implemented to identify projections that maximize separation between labelled classes.

The method was applied to:

- Wine data
- handwritten digits
- Iris data

LDA was compared directly with PCA to investigate the difference between:

- **PCA:** maximizing overall variance
- **LDA:** maximizing class separability

---

## 8. Non-Negative Matrix Factorization

NMF was implemented for handwritten digits using an **Alternating Non-negative Least Squares (ANLS)** procedure.

The optimization problem was:

```text
min ||X - WH||²_F
W,H ≥ 0
```

Experiments were performed with:

```text
k = 5, 10, 20
```

components.

![NMF feature decomposition](figures/nmf_components.png)

*Example NMF basis vectors and convergence behaviour as the number of components increases.*

With smaller `k`, basis vectors tended to resemble complete digit structures. As the number of components increased, they increasingly represented localized parts of the digits.

The implementation also analysed the coefficients in `H` to investigate which learned features contributed to particular digit classes.

More details:

[`docs/lda_nmf.md`](docs/lda_nmf.md)

---

## 9. PCA vs LDA

A final set of experiments compared PCA and LDA on Iris, Wine and handwritten-digit datasets.

![PCA vs LDA](figures/pca_vs_lda.png)

*Comparison between PCA and LDA projections for handwritten-digit classes.*

The experiments highlight the different objectives of the two approaches:

- PCA is useful for identifying directions of maximum variance without using labels.
- LDA uses class labels explicitly to identify directions that maximize class separation.

The difference becomes particularly visible in higher-dimensional datasets such as handwritten digits and Wine data.

---

## Tools & Methods

- **MATLAB**
- Numerical Linear Algebra
- Singular Value Decomposition
- Principal Component Analysis
- Low-Rank Approximation
- K-Means
- K-Medoids
- Linear Discriminant Analysis
- Non-negative Matrix Factorization
- Alternating Non-negative Least Squares
- Clustering
- Dimensionality Reduction
- Image Reconstruction
- Data Visualization
- Algorithm Benchmarking

---

## Repository Structure

```text
numerical-methods-data-analysis-ml/
│
├── README.md
│
├── figures/
│   ├── pca_dimensionality.png
│   ├── digit_reconstruction_error.png
│   ├── yale_low_rank.png
│   ├── clustering_initialization.png
│   ├── clustering_runtime.png
│   ├── nmf_components.png
│   └── pca_vs_lda.png
│
└── docs/
    ├── dimensionality_reduction.md
    ├── clustering.md
    └── lda_nmf.md
```

---

## Academic Context

**Course:** Numerical Methods — Data Analytics  
**Institution:** University of Campania "Luigi Vanvitelli"  
**Project type:** Individual academic project  
**Language:** MATLAB
