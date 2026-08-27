# SVD, PCA & Low-Rank Approximation

This document summarizes the dimensionality-reduction and image-reconstruction experiments developed in MATLAB.

## Six-Dimensional Dataset

A data matrix containing 4,000 observations in six dimensions was initially analysed through pairwise scatter plots.

The data was then centered and decomposed using Singular Value Decomposition.

The singular-value spectrum showed that:

```text
First 2 components ≈ 85% of cumulative singular-value contribution
First 3 components > 95%
```

This indicated that the original six-dimensional dataset could be represented effectively in two or three dimensions.

PCA projections of the first components also revealed a visible clustering structure.

---

## Handwritten Digit Reconstruction

A dataset containing 1,707 handwritten digit images represented as 256-dimensional vectors was used for a low-rank reconstruction experiment.

The analysis focused on digits:

```text
0, 1, 3, 7
```

For each digit, five samples were reconstructed using:

```text
k = 5, 10, 15, 20, 25
```

feature vectors.

The reconstruction takes the form:

```text
x ≈ U_k z
```

where the columns of `U_k` are the retained SVD feature vectors and `z` contains the corresponding principal-component coefficients.

The residual was computed as:

```text
error = original - approximation
```

The norm of the reconstruction error decreased systematically as `k` increased.

Different digit shapes showed different approximation behaviour. For example, the digit `1` required fewer feature vectors to obtain a low reconstruction error than more structurally complex shapes such as `0`.

---

## PCA on the Iris Dataset

PCA was also applied to the classic Iris dataset.

The first two principal components revealed visible clustering structure corresponding to the three species:

- Setosa
- Versicolor
- Virginica

Setosa appeared particularly well separated, while Versicolor and Virginica exhibited greater overlap.

---

## Yale Face Dataset

The Yale face-image experiment applied SVD-based low-rank approximation to grayscale facial images.

The analysis included:

- singular-value decay
- cumulative singular-value contribution
- visualization of the first feature vectors
- rank-k reconstruction
- residual-image analysis

Reconstructions were tested for:

```text
k = 5, 20, 40, 80, 150
```

As `k` increased, more facial structure and expression-specific detail became visible.

The analysed image matrix had:

```text
rank(F) = 320
```

while the first:

```text
150 singular values
```

accounted for more than **95% of the cumulative singular-value contribution**.

This demonstrated that substantial dimensionality reduction was possible while retaining most of the visually important information.
