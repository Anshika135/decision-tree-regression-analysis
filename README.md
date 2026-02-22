# 🌳 Decision Tree Regression with Pre-Pruning

## 📌 Overview

This project implements a **Decision Tree Regressor** using Scikit-learn with a focused analysis on controlling model complexity through **pre-pruning techniques**.

The objective is to study how limiting tree growth reduces overfitting and improves generalization performance in regression problems.

---

## 🎯 Project Objectives

- Implement a Decision Tree Regressor using `sklearn`
- Analyze overfitting in regression trees
- Apply pre-pruning techniques to control model complexity
- Compare training and testing performance
- Evaluate model performance using regression metrics

---

## 🧠 Core Concepts Applied

- Recursive Binary Splitting
- Variance Reduction
- Tree Depth Control
- Overfitting vs Underfitting
- Bias–Variance Tradeoff
- Model Generalization in Regression

---

## ⚙️ Methodology

### 1️⃣ Baseline Model (Fully Grown Tree)

- Trained an unconstrained Decision Tree Regressor
- Observed very high training performance
- Identified overfitting due to performance gap on test data

---

### 2️⃣ Pre-Pruning Techniques Applied

To control excessive tree growth, the following hyperparameters were used:

- `max_depth`
- `min_samples_split`
- `min_samples_leaf`
- `max_features`

These constraints limited unnecessary branching and reduced model variance.

---

## 📊 Model Evaluation

Evaluation Metrics Used:

- R² Score
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Training vs Testing Performance Comparison

### Example Performance Pattern

| Model Type      | Train R² | Test R² |
|----------------|----------|---------|
| No Pruning     | Very High | Lower |
| Pre-Pruned     | Reduced  | Improved |

Pre-pruning reduced overfitting and improved generalization on unseen data.

---

## 🛠 Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn




## 🔍 Key Insights

- Fully grown regression trees are highly prone to overfitting.
- Limiting tree depth reduces model variance.
- Proper hyperparameter tuning improves predictive stability.
- Controlled complexity leads to better generalization.

---

## 📈 Future Improvements

- Hyperparameter tuning using GridSearchCV
- K-Fold Cross Validation
- Feature importance analysis
- Comparison with ensemble models (Random Forest, Gradient Boosting)

---

## 📌 Conclusion

This project demonstrates practical understanding of regression tree behavior and the importance of controlling model complexity through pre-pruning techniques to reduce overfitting and improve generalization performance.
