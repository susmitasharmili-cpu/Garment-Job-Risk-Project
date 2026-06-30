# Garment Job Risk Prediction

## Project Overview

This project focuses on professional data cleaning and machine learning preparation for a garment industry job risk dataset.

The main goal is to clean the dataset according to the provided helper notebook and build a machine learning pipeline to predict job risk levels.

The target column is:

`Job_Risk`

Possible job risk classes:

- Low
- Medium
- High

---

## Dataset

The dataset contains garment worker/job-related information such as:

- Worker name
- Garment name
- Experience years
- Job role
- Working hours per week
- Exposure to chemicals
- Machine use
- Workstation ergonomics
- Injury history
- Health condition
- Safety training
- Shift type
- Task rotation frequency
- Job risk

---

## Helper Notebook Requirements Implemented

This solution follows all major points mentioned in the provided professional data cleaning helper notebook:

1. Missing values handling
2. Duplicate data removal
3. Wrong format fixing
4. Inconsistent label correction
5. Outlier detection and handling
6. Noisy data filtering
7. Data type consistency check
8. Schema validation
9. Data range validation
10. Imbalanced data check

---

## Project Workflow

### 1. Data Loading

The dataset is loaded from the `data` folder using Pandas.

### 2. Data Understanding

Basic dataset checks are performed:

- Shape
- Column names
- Data types
- Missing values
- Duplicate rows

### 3. Data Cleaning

The notebook applies cleaning operations including:

- Filling missing values
- Removing duplicate records
- Cleaning text formatting
- Standardizing categorical labels
- Validating numeric ranges

### 4. Outlier and Noise Handling

Numeric columns are checked using the IQR method. Invalid or unrealistic values are filtered using domain-based rules.

### 5. Schema Validation

The notebook checks whether all required columns are present in the dataset.

### 6. Imbalanced Data Check

The target column `Job_Risk` is analyzed to check class distribution.

### 7. Machine Learning

A Random Forest Classifier is trained to predict job risk levels.

### 8. Model Evaluation

The model is evaluated using:

- Accuracy score
- Classification report
- Confusion matrix

---

## Folder Structure

```text
Garment-Job-Risk-Project/
│
├── data/
│   ├── Garment_Job_Risk_bulk_dataset.xlsx
│   └── cleaned_garment_job_risk.csv
│
├── notebook/
│   └── data_cleaning_pipeline.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore