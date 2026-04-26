# HW3: Kernel Methods, Decision Trees, Optimization Theory & Supervised Learning Pipelines

## Overview
This homework covers kernel methods (SVM), decision trees (ID3), optimization geometry, and end-to-end classification pipelines.

## Topics Covered
- Why dual SVM is preferred for kernels
- Support vectors and dual coefficients
- Kernel trick and infinite-dimensional spaces
- RBF kernel intuition (infinite Hilbert space)
- Hard-margin SVM dual on 4-point symmetric dataset
- Cubic polynomial kernel: explicit feature map (10D)
- ID3 algorithm: entropy, information gain, tree construction
- Concavity of entropy and Jensen's inequality
- XOR problem and greedy search failure
- Diabetes classification with SVM (preprocessing, scaling, kernels, tuning, PCA, class imbalance)
- Soft-margin SVM primal via QP (cvxpy)
- Decision Tree from scratch (ID3 with continuous features, pruning)

## Files
- `HW3_answer.pdf` – Solutions and derivations
- `HW3_Description.pdf` – Original problem statement
- `HW3_notebook.ipynb` – Implementations (SVM, ID3, diabetes pipeline, QP-SVM)
- `README.md` – This file

## Key Implementations
- SVM with linear, RBF, polynomial kernels + GridSearchCV
- PCA visualization and class imbalance handling
- QP-SVM using cvxpy (primal formulation)
- Decision Tree ID3 from scratch (discrete + continuous features, pruning)