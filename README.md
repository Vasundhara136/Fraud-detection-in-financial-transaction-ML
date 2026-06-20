# Fraud Detection in Financial Transactions Using Machine Learning

## Project Overview
This project detects fraudulent financial transactions using Machine Learning. Since fraud cases are very rare compared to legitimate transactions, the dataset is highly imbalanced. To improve fraud detection performance, the SMOTE (Synthetic Minority Over-sampling Technique) algorithm is used to balance the training data.

## Features
- Data preprocessing and cleaning
- Exploratory Data Analysis (EDA)
- Handling imbalanced data using SMOTE
- Multiple Machine Learning models
  - Logistic Regression
  - Decision Tree
  - Random Forest
  - K-Nearest Neighbors (KNN)
  - Support Vector Machine (SVM)
  - Gradient Boosting
- Performance comparison before and after SMOTE
- Evaluation using Accuracy, Precision, Recall, F1-Score, ROC-AUC
- Confusion Matrix
- ROC Curve
- Feature Importance Analysis

## Dataset
This project uses the Kaggle Credit Card Fraud Detection Dataset.

Dataset Link:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

Download the dataset and upload the 'creditcard.csv' file to Google Colab before running the notebook.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)

## Project Workflow
1. Load the dataset
2. Data preprocessing
3. Exploratory Data Analysis (EDA)
4. Train-Test Split
5. Feature Scaling
6. Handle class imbalance using SMOTE
7. Train multiple Machine Learning models
8. Evaluate model performance
9. Compare results before and after SMOTE

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

## How to Run
1. Clone this repository.
2. Open the notebook in Google Colab.
3. Upload the 'creditcard.csv' dataset.
4. Run all cells in order.

## Results
The results show that applying SMOTE significantly improves the detection of fraudulent transactions by increasing Recall and F1-Score. Among the evaluated models, Random Forest and Gradient Boosting achieved the best overall performance.

## Repository Structure

Fraud-Detection-ML/
│── machine_learning.ipynb
│── README.md


## Author
M.Vasundhara
