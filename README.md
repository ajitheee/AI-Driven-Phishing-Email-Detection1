# Phishing URL Classification

A machine learning project for detecting phishing URLs using tabular URL-based features. This repository trains and evaluates classification models on the `Phishing_Legitimate_full.csv` dataset and saves reusable model artifacts and evaluation plots.

## Project Overview

This project focuses on binary classification of URLs into:

- `0` = legitimate
- `1` = phishing

The codebase includes:

- a quick dataset inspection script
- a baseline Logistic Regression pipeline
- a 3-way train/validation/test Logistic Regression pipeline with plots
- a Random Forest pipeline with evaluation visualizations
- saved artifacts for trained models and preprocessing objects

The dataset is read from `data/Phishing_Legitimate_full.csv`, and the target label column is `CLASS_LABEL`. The training scripts also handle cases where the label may be stored as `-1` for one class by converting `-1` to `0`. citeturn364352view3turn906640view0turn906640view1

## Repository Structure

```text
phishing-url-clf/
├── artifacts_3split/
│   ├── model.joblib
│   ├── scaler.joblib
│   ├── test_confusion_matrix.png
│   ├── test_roc.png
│   ├── validation_confusion_matrix.png
│   └── validation_roc.png
├── artifacts_rf/
│   ├── feature_cols.joblib
│   ├── model.joblib
│   ├── test_rf_confusion_matrix.png
│   ├── test_rf_roc.png
│   ├── validation_rf_confusion_matrix.png
│   └── validation_rf_roc.png
├── artifacts_uploaded/
│   ├── model.joblib
│   └── scaler.joblib
├── data/
│   └── Phishing_Legitimate_full.csv
├── check.py
├── train.py
├── train_eval_3split.py
└── train_rf.py
```

The repository contains one dataset file, three training/evaluation outputs folders, and four Python scripts. The artifact folders already include trained model files and evaluation images. citeturn206777view0turn364352view3turn837325view0turn915657view0turn915657view1

## What Each Script Does

### `check.py`

Performs a quick sanity check on the dataset:

- loads the CSV file
- prints the dataset shape
- shows the first few columns and sample rows
- detects whether `CLASS_LABEL` exists
- prints label distribution
- flags ID-like columns that should be dropped before training

This is useful before model training to confirm the dataset is readable and properly formatted. citeturn364352view2

### `train.py`

Trains a baseline **Logistic Regression** model using an 80/20 train/validation split.

Pipeline steps:

1. load the CSV
2. convert `CLASS_LABEL` to numeric
3. replace `-1` labels with `0` when needed
4. drop ID-like columns such as `id`, `Id`, or `ID`
5. split the data with stratification
6. standardize features using `StandardScaler`
7. compute balanced class weights
8. train `LogisticRegression` with `solver="liblinear"`
9. evaluate using Accuracy, Precision, Recall, F1, ROC-AUC, and a classification report
10. save the scaler and model into `artifacts_uploaded/`

This script is the simplest end-to-end training pipeline in the folder. citeturn906640view0

### `train_eval_3split.py`

Trains and evaluates **Logistic Regression** using a proper three-way split:

- 70% training
- 15% validation
- 15% test

It also:

- standardizes features using a fitted `StandardScaler`
- computes balanced class weights
- evaluates both validation and test splits
- saves confusion matrix images
- saves ROC curve images
- stores the trained model and scaler in `artifacts_3split/`

This script is better suited for a report or academic demo because it separates validation and final testing. citeturn906640view1turn837325view0

### `train_rf.py`

Trains and evaluates a **Random Forest** classifier using a 70/15/15 split.

Main behavior:

- reads the same dataset
- identifies the label column as `CLASS_LABEL`
- removes ID-like columns
- trains `RandomForestClassifier` with `n_estimators=300`
- evaluates validation and test performance
- saves confusion matrix and ROC plots
- stores the trained model and feature column list in `artifacts_rf/`

Unlike the Logistic Regression scripts, Random Forest does not use feature scaling. It also saves `feature_cols.joblib`, which helps keep inference-time feature ordering consistent. citeturn906640view2turn915657view0

## Requirements

Based on the imports used in the scripts, the project requires:

```txt
pandas
numpy
scikit-learn
matplotlib
joblib
```

Python 3.9+ is a safe choice for this project.

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/ajitheee/AI-Driven-Phishing-Email-Detection1.git
cd AI-Driven-Phishing-Email-Detection1/phishing-url-clf
pip install pandas numpy scikit-learn matplotlib joblib
```

## How to Run

### 1. Check the dataset

```bash
python check.py
```

### 2. Train the baseline Logistic Regression model

```bash
python train.py
```

Saved output:

- `artifacts_uploaded/model.joblib`
- `artifacts_uploaded/scaler.joblib`

### 3. Train and evaluate Logistic Regression with train/validation/test split

```bash
python train_eval_3split.py
```

Saved output:

- `artifacts_3split/model.joblib`
- `artifacts_3split/scaler.joblib`
- validation/test confusion matrix images
- validation/test ROC curve images

### 4. Train and evaluate Random Forest

```bash
python train_rf.py
```

Saved output:

- `artifacts_rf/model.joblib`
- `artifacts_rf/feature_cols.joblib`
- validation/test confusion matrix images
- validation/test ROC curve images

The scripts are written to use the local dataset path `data/Phishing_Legitimate_full.csv`. citeturn364352view2turn906640view0turn906640view1turn906640view2

## Model Outputs

The project currently saves several reusable artifacts:

### Logistic Regression baseline

Folder: `artifacts_uploaded/`

- trained model
- fitted scaler

### Logistic Regression with 3-way split

Folder: `artifacts_3split/`

- trained model
- fitted scaler
- validation confusion matrix
- validation ROC curve
- test confusion matrix
- test ROC curve

### Random Forest

Folder: `artifacts_rf/`

- trained model
- saved feature column list
- validation confusion matrix
- validation ROC curve
- test confusion matrix
- test ROC curve

These folders are already present in the repository, which suggests the models were trained and outputs were committed along with the code. citeturn837325view0turn915657view0turn915657view1

## Strengths of the Repo

- Clear separation between dataset checking, baseline training, and extended evaluation
- Includes both linear and tree-based models
- Uses stratified splits for class balance during train/test partitioning
- Saves artifacts that can be reused later for inference or demos
- Includes ROC and confusion matrix visualizations for the more complete pipelines

## Gaps and Suggested Improvements

The repo works as a training project, but it is still missing a few things that would make it stronger:

1. No root README in this folder explaining setup, dataset, and outputs.
2. No `requirements.txt` or `environment.yml` for reproducible installation.
3. No inference or prediction script for testing a new sample.
4. No saved evaluation metrics file such as JSON or CSV.
5. No feature description for the columns in `Phishing_Legitimate_full.csv`.
6. No notebook or report comparing Logistic Regression vs Random Forest.
7. No web app or API layer for deployment.

## Recommended Next Steps

To improve this project, add:

- `requirements.txt`
- `README.md`
- `predict.py` for loading artifacts and predicting on new data
- `results/metrics.json` or `results/summary.csv`
- feature importance plot for Random Forest
- cross-validation or hyperparameter tuning
- a small Streamlit or Flask app for demo use

## Sample `requirements.txt`

```txt
numpy
pandas
scikit-learn
matplotlib
joblib
```

## Conclusion

This repository is a solid phishing URL detection ML project built around a structured CSV dataset and standard scikit-learn workflows. It demonstrates dataset checking, baseline model training, three-way evaluation, artifact saving, and visualization generation using Logistic Regression and Random Forest models. The next big improvement is not the model code itself. It is packaging, reproducibility, and inference usability. citeturn906640view0turn906640view1turn906640view2
