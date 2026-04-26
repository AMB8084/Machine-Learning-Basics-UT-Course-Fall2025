# FINAL_CA: Multilingual Speech Classification & Clustering

## Overview
This project processes real-world audio data (audiobook clips in Spanish, Korean, Italian, and German) to perform both supervised classification and unsupervised clustering based on spoken language.

## Project Structure
- `Data_Cleaning_and_Feature_Extraction.ipynb` – Audio preprocessing, augmentation, and feature extraction
- `Classification.ipynb` – Training and evaluating supervised classifiers
- `Clustering.ipynb` – Unsupervised clustering analysis (K-Means, Hierarchical, etc.)
- `Evaluation.ipynb` – Metrics, visualizations, and model comparison
- `processed_features.csv` – Extracted feature vectors ready for modeling
- `ML2025FinalProject_Description.pdf` – Original project 
- `README.md` – This file


## Key Steps

### 1. Data Cleaning
- Preprocess raw audio clips (~1 minute each)
- Apply augmentation techniques for diversity
- Ensure consistent input format across all languages

### 2. Feature Extraction
- Extract time-domain, frequency-domain, or time-frequency features
- Use libraries like librosa, python_speech_features, or custom methods
- Features should be discriminative for language identification

### 3. Classification (Supervised)
- **Data Split**: 80/20 train/test with stratified sampling
- **Preprocessing**: Normalization, optional PCA/LDA for dimensionality reduction
- **Models** (at least 3 from):
  - K-Nearest Neighbors
  - Support Vector Machines
  - Multi-Layer Perceptron
  - Decision Trees / Random Forest
  - Logistic Regression
  - Naive Bayes

### 4. Clustering (Unsupervised)
- Apply at least two: K-Means, Hierarchical, DBSCAN, or GMM
- Find optimal k using Elbow Method or Silhouette Score
- Visualize clusters with PCA or t-SNE

### 5. Metrics & Evaluation
- **Classification**: Accuracy, Precision, Recall, F1-Score (weighted/macro), Confusion Matrix
- **Clustering**: Silhouette Score, Cluster Purity, composition analysis
- Compare models and discuss why some perform better

## Key Questions Answered in Report
- Why specific preprocessing and feature extraction methods?
- Why chosen classification/clustering models?
- Which languages are most confused? (from confusion matrix)
- Does optimal cluster count match actual number of languages?
- How do PCA/t-SNE visualizations reveal language separation?

## Libraries Used
- `librosa` – Audio feature extraction
- `scikit-learn` – Models, metrics, PCA, t-SNE
- `matplotlib` / `seaborn` – Visualizations
- `pandas` / `numpy` – Data handling