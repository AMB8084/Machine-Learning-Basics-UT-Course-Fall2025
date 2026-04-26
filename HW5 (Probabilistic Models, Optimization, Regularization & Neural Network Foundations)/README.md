# HW5: Probabilistic Models, Optimization, Regularization & Neural Network Foundations

## Overview
This homework covers MLE, logistic regression, regularization, polynomial regression, perceptron convergence, neural network representations, loss functions, initialization strategies, and transfer learning.

## Topics Covered
- MLE for Pareto-type distribution
- SGD derivation for logistic regression with one feature
- Newton's method for L2-regularized linear regression (one-step convergence)
- Polynomial regression: underfitting, overfitting, ridge regularization
- Perceptron convergence and feature transformations (XOR problem)
- Neural network representations (computational graphs)
- Cross-entropy vs. MLE, robust loss for label noise
- Dead ReLU problem: probability of activation, zero-gradient
- Xavier initialization: variance propagation, stability bound
- Transfer learning: MLP vs. frozen/fine-tuned VGG-11 on CIFAR-10

## Files
- `HW5_answer.pdf` – Solutions and derivations
- `HW5_Description.pdf` – Original problem statement
- `HW5_notebook.ipynb` – Implementations (polynomial regression, perceptron, neural nets, transfer learning)
- `README.md` – This file

## Key Implementations
- Polynomial regression with ridge regularization (MSE vs. degree/lambda)
- Perceptron with feature transformations (XOR)
- MLP, frozen VGG-11, fine-tuned VGG-11 on CIFAR-10
- Training curves (loss, accuracy) and discussion
- Dead ReLU and Xavier initialization analysis