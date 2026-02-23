# Loan Approval Prediction

A machine learning project that predicts loan approval status using Decision Tree and Random Forest classifiers.

## Dataset

This project uses the [Loan Approval Prediction Dataset](https://www.kaggle.com/datasets/architsharma01/loan-approval-prediction-dataset) from Kaggle.

## Project Overview

This project implements and compares two machine learning models for loan approval prediction:
- **Decision Tree Classifier**
- **Random Forest Classifier**

Both models achieve high accuracy (~97-98%) in predicting whether a loan application will be approved or rejected.

## Features

The dataset includes the following features:
- Loan ID
- Number of dependents
- Education level
- Self-employment status
- Annual income
- Loan amount
- Loan term
- Credit score
- Residential assets value
- Commercial assets value
- Luxury assets value
- Bank asset value
- Loan status (target variable)

## Model Performance

### Decision Tree Classifier
- **Accuracy**: 97.54%
- **Precision**: 98% (Approved), 97% (Rejected)
- **Recall**: 98% (Approved), 97% (Rejected)

### Random Forest Classifier
- **Accuracy**: 97.66%
- **Precision**: 98% (Approved), 97% (Rejected)
- **Recall**: 99% (Approved), 96% (Rejected)

## Requirements

```bash
pandas
numpy
scikit-learn
```

## Usage

1. Clone the repository
2. Install the required dependencies
3. Run the Jupyter notebook `loan-approval-prediction.ipynb`

## File Structure

```
├── README.md
├── .gitignore
├── loan-approval-prediction.ipynb
└── loan_approval_dataset.csv
```

## Methodology

1. **Data Loading**: Load the dataset using pandas
2. **Data Preprocessing**: Handle missing values using mode imputation
3. **Feature Engineering**: Convert categorical variables to dummy variables
4. **Model Training**: Split data and train both Decision Tree and Random Forest models
5. **Evaluation**: Compare model performance using accuracy and classification reports