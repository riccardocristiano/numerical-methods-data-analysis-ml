# LDA, NMF & PCA Comparison

This document summarizes the supervised dimensionality-reduction and matrix-factorization experiments developed in MATLAB.

## Linear Discriminant Analysis

Linear Discriminant Analysis was implemented by constructing the within-class and between-class scatter matrices:

```text
S_w = within-class scatter

S_b = between-class scatter
```

and solving the corresponding generalized eigenvalue problem.

The objective is to identify directions that maximize:

```text
between-class variance
----------------------
 within-class variance
```

---

## LDA on Wine Data

LDA was applied to the Wine dataset containing three known cultivars.

The first two discriminant directions produced substantially clearer separation between the three classes than the original feature representation.

The first discriminant direction was particularly effective at separating the three cultivations.

---

## LDA on Handwritten Digits

A second experiment considered handwritten digits `0` and `4`.

Because there are two classes, only one discriminant direction is theoretically necessary for class separation.

Projection onto the first LDA direction produced a clear separation between the digit classes, while the second direction exhibited substantial overlap.

---

## Non-Negative Matrix Factorization

NMF was applied to handwritten digits `0` and `4`.

The factorization was formulated as:

```text
X ≈ WH
```

subject to:

```text
W ≥ 0
H ≥ 0
```

The optimization objective was:

```text
min ||X - WH||²_F
```

An **Alternating Non-negative Least Squares (ANLS)** approach was implemented.

The algorithm alternately updates `H` and `W` until the relative change falls below a numerical threshold.

Experiments used:

```text
k = 5, 10, 20
```

components.

With smaller values of `k`, learned basis vectors often resembled complete digit structures.

As `k` increased, the basis vectors increasingly represented localized parts or fragments of the digits.

The number of iterations required for convergence also increased with model complexity.

---

## Interpreting NMF Coefficients

The coefficient matrix `H` was analysed to determine how strongly specific learned components contributed to images from different classes.

For one feature visually associated with digit `0`, the experiment reported:

```text
Significant coefficients for digit 0 = 126
Significant coefficients for digit 4 = 0
```

supporting the interpretation that the selected basis vector represented a feature specific to digit `0`.

---

## PCA vs LDA

The final experiment compared PCA and LDA on:

- Iris
- Wine
- handwritten digits

The two methods optimize fundamentally different objectives.

### PCA

PCA does not use labels.

It finds directions capturing the greatest overall variance in the data.

### LDA

LDA uses class labels.

It identifies directions designed specifically to maximize class separation.

### Observed Behaviour

For the Iris dataset, PCA and LDA produced relatively similar structures because the classes were already reasonably separable.

For Wine data, LDA produced much clearer separation between cultivars than PCA.

For the high-dimensional handwritten-digit dataset, the contrast was strongest: PCA projections retained significant class overlap, whereas the LDA projection produced clearly separated groups.

The experiments therefore illustrate why PCA is particularly useful for exploratory structure and variance preservation, while LDA is more appropriate when labelled class separation is the primary objective.
