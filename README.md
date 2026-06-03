Heart Disease Prediction
![Python](https://img.shields.io/badge/Python-3.9+-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-Classification-green) ![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
---
Project Objective
Build a binary classification model to predict whether a patient is at risk of heart disease based on clinical health data. This project covers the full ML pipeline: data cleaning, exploratory data analysis (EDA), model training, and evaluation using medical metrics like ROC-AUC and confusion matrix.
---
Dataset Used
Property	Details
Name	Heart Disease UCI Dataset
Source	OpenML via `sklearn.datasets.fetch_openml(name='heart-c')`
Original Source	UCI Machine Learning Repository / Kaggle
Samples	303 rows
Features	13 clinical features + 1 target
Target	Binary — `0` = No Disease, `1` = Heart Disease
Features Description
Feature	Description
`age`	Age of the patient
`sex`	Sex (1 = male, 0 = female)
`cp`	Chest pain type (0–3)
`trestbps`	Resting blood pressure (mm Hg)
`chol`	Serum cholesterol (mg/dl)
`fbs`	Fasting blood sugar > 120 mg/dl
`restecg`	Resting ECG results
`thalach`	Maximum heart rate achieved
`exang`	Exercise-induced angina
`oldpeak`	ST depression induced by exercise
`slope`	Slope of the peak exercise ST segment
`ca`	Number of major vessels colored by fluoroscopy
`thal`	Thalassemia type
---
Models Applied
Model	Library	Type
Logistic Regression	`sklearn.linear_model`	Binary classification (baseline)
Decision Tree Classifier	`sklearn.tree`	Rule-based classification
Training Strategy
Split: 80% training / 20% testing with stratification
Scaling: StandardScaler applied
Cross-validation: 5-fold CV for robust accuracy estimation
Missing values: `?` replaced with `NaN`, then filled with median/mode
---
Key Results and Findings
Model Performance
Metric	Logistic Regression	Decision Tree
Accuracy	~85%	~80%
AUC-ROC	~0.91	~0.84
Cross-Val Accuracy	~84%	~78%
Confusion Matrix Insights
Logistic Regression achieves balanced precision and recall on both classes — critical in medical diagnosis to minimize false negatives (missed disease cases).
Decision Tree has higher variance and slightly more false negatives.
Feature Importance (Top Predictors)
cp (Chest Pain Type) — strongest predictor of heart disease
thal (Thalassemia) — highly significant clinical indicator
ca (Major Vessels Count) — directly related to coronary artery blockage
thalach (Max Heart Rate) — lower max HR correlates with higher disease risk
oldpeak (ST Depression) — key ECG-based indicator
Key Findings
Logistic Regression is preferred for medical datasets — it is interpretable, generalizes well, and provides probability scores.
The ROC-AUC of ~0.91 indicates the model strongly distinguishes between disease and non-disease patients.
Chest pain type and thalassemia are the most clinically significant features.
The dataset is slightly imbalanced; stratified splitting ensures fair evaluation.
---
How to Run
```bash
# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn

# Open the notebook
jupyter notebook heart_disease.ipynb
```
> **Note:** The dataset is loaded automatically via scikit-learn's OpenML interface. Internet connection required for first download; it is cached locally after that.
---
Files
```
Heart_Disease/
├── heart_disease.ipynb   # Main Jupyter Notebook
└── README.md                   # This file
```
