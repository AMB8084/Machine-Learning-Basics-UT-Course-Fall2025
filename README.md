# Machine Learning Basics — University of Tehran (Fall 2025)

A complete collection of all homework assignments and the final project for the Machine Learning Basics course at the University of Tehran.

## Course Overview

This course covers fundamental concepts in probabilistic modeling, optimization, supervised/unsupervised learning, and neural network foundations. All implementations are from scratch using standard Python libraries (NumPy, scikit-learn, etc.).

## Topics Covered

### Probability & Bayesian Methods
- Bayes decision rules, posterior maximization
- Gaussian classifiers, decision boundaries
- Maximum Likelihood Estimation (MLE)

### Optimization
- Gradient Descent (batch, stochastic)
- Newton's method, line search (Armijo, Wolfe, exact)
- Genetic Algorithms, Simulated Annealing (TSP)

### Supervised Learning
- Support Vector Machines (linear, RBF, polynomial, primal-dual)
- Decision Trees (ID3, pruning, continuous features)
- Logistic Regression, Perceptron, k-NN, Random Forest, Naive Bayes

### Unsupervised Learning
- K-Means, GMM, Hierarchical (single/complete linkage)
- PCA, Kernel PCA, LDA, t-SNE
- Feature selection (filter, wrapper, RFE, Lasso)

### Neural Networks
- Backpropagation, ReLU dead neurons, Xavier initialization
- MLP, VGG-11 (fine-tuning, frozen features)
- Cross-entropy, robust loss functions

### Final Project
- Audio preprocessing (librosa)
- Feature extraction (MFCCs, etc.)
- Classification (SVM, MLP, Random Forest, etc.)
- Clustering (K-Means, Hierarchical)
- Evaluation & visualization

## Tech Stack

- Python 3.8+
- NumPy, Pandas, Matplotlib, Seaborn
- scikit-learn, librosa (final project)
- cvxpy (optional QP for SVM)
- PyTorch (optional for VGG-11 transfer learning)

## How to Use

Each homework folder contains:
- `HW*_notebook.ipynb` – Executable implementation
- `HW*_Description.pdf` – Original problem statement
- `HW*_answer.pdf` – Written solutions (derivations, proofs)
- `README.md` – Specific breakdown for that assignment

## Key Takeaways

- Implemented 20+ ML algorithms from scratch or using fundamental libraries
- Worked with real-world datasets (spam, diabetes, audio, heart disease, CIFAR-10)
- Understood the trade-offs: bias-variance, overfitting, regularization, kernel trick, curse of dimensionality
- Built end-to-end pipelines: preprocessing → feature extraction → modeling → evaluation

## Acknowledgments

Course Instructors & Teaching Assistants  
University of Tehran — Fall 2025