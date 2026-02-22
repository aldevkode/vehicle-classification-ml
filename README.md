# Vehicle Classification (UCI Statlog Dataset)

Multiclass classification of vehicle silhouettes (4 classes) using classical ML models and ensemble methods.

Dataset: UCI Statlog (Vehicle Silhouettes)  
Samples: 845  
Features: 18 numerical shape descriptors  

---

## Overview

The project includes:

- Data cleaning (NaN removal)
- Train/test split (80/20)
- Feature scaling (StandardScaler)
- Logistic Regression with cross-validation (GridSearchCV, 5-fold)
- PCA and explained variance analysis
- Decision Tree
- Bagging (LogReg & Tree)
- Random Forest
- Gradient Boosting
- ROC curves (multiclass)
- Learning curves and bias–variance analysis

---

## Results

Best model performance:

- **Accuracy ≈ 0.78**
- **Macro-F1 ≈ 0.77**

Gradient Boosting achieved the strongest overall performance.

---

## Tech Stack

Python · NumPy · Pandas · scikit-learn · Matplotlib

---

## Skills Demonstrated

Data preprocessing · Feature scaling · Cross-validation ·  Hyperparameter tuning · Ensemble methods · Boosting ·  PCA · ROC analysis · Learning curve evaluation