# breast-cancer-classification


**Overview**

A supervised machine learning classification project built in Python using Google Colab to predict whether breast tumors are malignant or benign based on diagnostic measurements.

**Dataset**

• Source: Scikit-learn built-in Breast Cancer Wisconsin (Diagnostic) dataset (load_breast_cancer).
• Structure: 569 patient records across 30 numerical diagnostic features.

**Tools & Libraries**

• Language: Python
• Environment: Google Colab
• Libraries: Pandas, Scikit-learn (RandomForestClassifier, train_test_split, classification_report)

**Methodology**

1. Data Preparation: Loaded the dataset into a Pandas DataFrame and separated the 30 diagnostic features (X) from the binary target diagnosis (y).
2. Train-Test Split: Partitioned the data into 80% training and 20% testing sets using stratified sampling (stratify=y) to preserve class balance.
3. Model Training: Trained a Random Forest Classifier (n_estimators=100) to classify tumors as either Malignant (0) or Benign (1).
4. Evaluation: Assessed model performance on unseen test data using precision, recall, and F1-score metrics via Scikit-learn's classification_report.
