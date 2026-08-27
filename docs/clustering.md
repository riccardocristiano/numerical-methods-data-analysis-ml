# K-Means & K-Medoids

This document summarizes the clustering experiments developed in MATLAB.

## Algorithm Implementation

Both K-means and K-medoids were implemented directly rather than relying exclusively on built-in clustering routines.

### K-Means

The implementation iteratively performs:

1. centroid initialization
2. assignment of each observation to the nearest centroid
3. recomputation of cluster means
4. convergence testing

The stopping condition compares the change in centroid positions with a numerical tolerance.

### K-Medoids

The K-medoids implementation uses actual observations as cluster representatives.

The algorithm performs:

1. medoid initialization
2. nearest-medoid assignment
3. within-cluster distance computation
4. medoid replacement
5. global coherence evaluation
6. convergence testing

---

## Handwritten Digits

The first clustering experiment uses handwritten digits:

```text
1, 6, 7
```

PCA was used to visualize the data before clustering.

With a suitable initialization, both algorithms produced clusterings close to the known digit labels.

The K-means experiment reported an overall classification error of approximately:

```text
2.3%
```

The corresponding K-medoids result was very similar.

---

## Initialization Sensitivity

A deliberately poor initialization was used to investigate algorithm behaviour.

In this experiment:

- K-means converged to an incorrect clustering after 16 iterations.
- K-medoids, using a comparable initialization, recovered the expected clustering after approximately 5 iterations.

This experiment was used to investigate the trade-off between computational efficiency and robustness to initialization.

---

## Execution-Time Comparison

The algorithms were benchmarked repeatedly.

For the handwritten-digit experiment:

```text
Average K-means execution time   ≈ 0.0189 s
Average K-medoids execution time ≈ 0.546 s
```

giving:

```text
0.546 / 0.0189 ≈ 28.9
```

K-medoids was therefore substantially more computationally expensive for this dataset.

---

## Iris Dataset

Both algorithms were also applied to the Iris dataset.

Reported overall clustering errors were approximately:

```text
K-means   ≈ 10.67%
K-medoids ≈ 9.33%
```

The runtime comparison for this smaller dataset gave approximately:

```text
K-medoids / K-means ≈ 16.2
```

---

## Additional Datasets

The clustering pipeline was subsequently applied to datasets with substantially different structures.

### Breast Biopsy

K-medoids was applied to nine-dimensional breast biopsy data.

The resulting clusters showed different degrees of dispersion when visualized using PCA.

### Congressional Voting

A custom dissimilarity measure was constructed from voting disagreements while accounting for missing votes.

K-medoids was then applied to the resulting distance matrix.

### Cardiac SPECT

A dissimilarity matrix was constructed for binary cardiac-image attributes.

The PCA visualization showed substantial overlap between known classes, and the resulting clustering performance was correspondingly weak.

### Wine Dataset

K-means and K-medoids were compared on chemical measurements from three wine cultivars.

The project reported:

```text
K-means error   ≈ 30%
K-medoids error ≈ 28%
```

The overlap visible in PCA space helped explain the higher clustering error relative to more clearly separated datasets.

---

## Main Lesson

The experiments demonstrate that clustering performance depends heavily on:

- data geometry
- cluster separability
- initialization
- distance definition
- dimensionality
- computational cost

No single algorithm consistently dominates across all datasets.
