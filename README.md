# 🚢 Titanic Survival Prediction using Machine Learning

This project focuses on predicting passenger survival on the Titanic dataset using multiple machine learning classification models. The workflow includes data preprocessing, feature engineering, dimensionality reduction using PCA, and model building with algorithms such as Logistic Regression, KNN, SVM, XGBoost, and LightGBM.

---

## 📂 Project Structure

```
Data/
 └── titanic.csv  
README.md   
Titanic Project.ipynb  
```

---

## 🎯 Problem Statement

The objective is to build a **binary classification model** that predicts whether a passenger survived the Titanic disaster.

* **Target Variable:** `Survived`

  * `0` → Not Survived
  * `1` → Survived

---

## 🛠️ Technologies & Libraries Used

* **Python**
* **NumPy, Pandas** – Data manipulation
* **Matplotlib, Seaborn** – Data visualization
* **Scikit-learn** – Preprocessing, PCA, ML models, evaluation
* **XGBoost** – Gradient boosting model
* **LightGBM** – Efficient boosting classifier

---

## 🔄 Workflow

### 1️⃣ Data Loading

* Titanic dataset is loaded from a CSV file.
* A backup copy of the dataset is maintained.

### 2️⃣ Data Preprocessing

* Handling missing values
* Encoding categorical variables
* Feature selection
* Splitting data into training and testing sets

### 3️⃣ Feature Scaling

* Standardization applied using `StandardScaler`
* Scaling performed **before PCA**, which is a best practice

### 4️⃣ Dimensionality Reduction (PCA)

```python
PCA(n_components=0.95)
```

* Retains **95% variance**
* Reduces dimensionality while preserving important information
* PCA is fitted on training data and applied to test data

### 5️⃣ Model Building

The following classification models are implemented and evaluated:

* K-Nearest Neighbors (KNN)
* Support Vector Machine (SVM)
* XGBoost Classifier
* LightGBM Classifier (used with PCA-transformed features)

### 6️⃣ LightGBM with PCA (Final Model)

* Uses `LGBMClassifier`
* Optimized hyperparameters such as:

  * `max_depth`
  * `num_leaves`
  * `n_estimators`
  * `learning_rate`

### 7️⃣ Model Evaluation

* Accuracy Score
* Confusion Matrix
* Classification Report

Class labels are interpreted as:

* **0 → Not Survived**
* **1 → Survived**

---

## 📊 Results

* PCA helped in reducing feature space while maintaining performance
* LightGBM achieved strong classification accuracy
* Comparison across models helps identify the best-performing algorithm

---

## 🧠 Key Learnings

* Importance of scaling before PCA
* Difference between regression and classification models
* Proper handling of prediction probabilities vs class labels
* Practical use of ensemble models like XGBoost and LightGBM

---

## 🚀 Future Improvements

* Hyperparameter tuning using GridSearchCV / RandomizedSearchCV
* ROC-AUC analysis
* Feature importance visualization
* Cross-validation for robustness

---

## 👩‍💻 Author

**Inderpreet Kaur**  
Aspiring Machine Learning Engineer | Data Science Enthusiast     
📧 Email: inderpreetkaur0649@gmail.com    
🔗 LinkedIn:https://www.linkedin.com/in/inderpreet-kaur-613b1437b/

---

⭐ If you like this project, feel free to star the repository!
