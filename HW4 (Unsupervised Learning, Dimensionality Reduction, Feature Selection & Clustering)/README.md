# HW4: Unsupervised Learning, Dimensionality Reduction, Feature Selection & Clustering

## Overview
This homework explores clustering, dimensionality reduction, feature selection, and image segmentation.

## Topics Covered
- K-means: one iteration manual computation
- Agglomerative clustering: single vs. complete linkage, dendrograms
- Dimensionality reduction: PCA, Kernel PCA, LDA – when to use which
- LDA theory: at most C-1 discriminant directions
- Kernel PCA: eigenvalue problem and projections
- Manual LDA computation (2 classes, 2D data)
- Feature selection: SFS, SBS, bidirectional, RFE, Lasso
- PCA and Kernel PCA on Iris and nested circles
- Heart Disease dataset: filter, wrapper, embedded feature selection, RFECV
- Image segmentation with K-means and GMM (color + pixel coordinates)

## Files
- `HW4_answer.pdf` – Solutions and derivations
- `HW4_Description.pdf` – Original problem statement
- `HW4_notebook.ipynb` – Implementations (PCA, Kernel PCA, LDA, feature selection, segmentation)
- `README.md` – This file

## Key Implementations
- PCA + Kernel PCA (RBF) on nonlinear circles
- LDA from scratch (scatter matrices, eigenvalue problem)
- Feature selection: correlation, mutual info, RFE, RFECV, Lasso
- K-means and GMM for image segmentation (2–5 segments)