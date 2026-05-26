Credit Card Fraud Detection
A Machine Learning classification project that detects fraudulent credit card transactions using real-world transaction data.

Dataset
Source: Kaggle - Credit Card Fraud Detection
File: creditcard.csv.zip
Features: Transaction amount, time, and anonymized features (V1-V28)
Target: 0 = Legitimate, 1 = Fraudulent


Performance Results
DatasetAccuracyTraining Data94.53%Testing Data96.95%

Tech Stack
Language: Python 3.12
Libraries: NumPy, pandas, scikit-learn
Environment: UV virtual environment
Evaluation: Accuracy Score


Workflow
Data Collection — Loaded credit card transaction dataset
Data Processing — Handled class imbalance and cleaned data
Train/Test Split — Split data for training and evaluation
Model Training — Trained classification model
Evaluation — Measured accuracy on both training and testing data
## Dataset
Download from [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)