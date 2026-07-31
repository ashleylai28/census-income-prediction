# Census Income Prediction Using Machine Learning

## Overview

This project develops and compares machine learning models to classify whether an individual's annual income exceeds **$50,000** using demographic and employment information from the **UCI Adult Census Income Dataset**.

The project demonstrates a complete supervised machine learning workflow, including exploratory data analysis, data preprocessing, feature engineering, model training, hyperparameter tuning, and model evaluation.

---

## Business Context

Accurately classifying income levels can support a variety of downstream applications such as:

- Customer segmentation
- Demographic and economic analysis
- Financial planning support
- Preliminary eligibility screening

Rather than focusing on a specific business application, this project evaluates different machine learning approaches for binary income classification and compares their performance on an imbalanced dataset.

---

## Dataset

**Source:** UCI Machine Learning Repository

- Adult Census Income Dataset
- Derived from the 1994 U.S. Census Database

Target Variable:

- `>50K`
- `<=50K`

The dataset contains demographic and employment-related attributes including:

- Age
- Workclass
- Education
- Occupation
- Marital Status
- Relationship
- Capital Gain/Loss
- Hours Worked Per Week
- Native Country

---

## Project Workflow

- Exploratory Data Analysis (EDA)
- Missing value handling
- Feature selection
- One-hot encoding of categorical variables
- Feature scaling using StandardScaler
- Train-test split
- Logistic Regression with GridSearchCV hyperparameter tuning
- Feedforward Neural Network using TensorFlow/Keras
- Model evaluation using multiple classification metrics

---

## Models

### Logistic Regression

- StandardScaler preprocessing
- Hyperparameter tuning using GridSearchCV
- Balanced class weights evaluated to address class imbalance

### Neural Network

Architecture:

- Input Layer
- Hidden Layer (128 ReLU)
- Hidden Layer (64 ReLU)
- Hidden Layer (32 ReLU)
- Output Layer (Sigmoid)

Training:

- Adam Optimizer
- Binary Cross-Entropy Loss
- Validation Split
- 43 training epochs (selected after experimentation to reduce overfitting)

---

## Evaluation Metrics

Because the dataset is moderately imbalanced, multiple evaluation metrics were used instead of relying solely on accuracy.

Metrics reported include:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Confusion Matrix
- Classification Report

---

## Results

| Metric    | Logistic Regression | Neural Network |
| --------- | ------------------: | -------------: |
| Accuracy  |              0.8122 |     **0.8532** |
| Precision |              0.5854 |     **0.7178** |
| Recall    |          **0.8426** |         0.6764 |
| F1 Score  |              0.6908 |     **0.6964** |
| ROC-AUC   |              0.9074 |     **0.9105** |

The Neural Network achieved the strongest overall performance across Accuracy, Precision, F1 Score, and ROC-AUC.

Logistic Regression achieved higher Recall, demonstrating the tradeoff between identifying more positive cases and reducing false positives.

---

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow / Keras

---

## Repository Structure

```
census-income-prediction/
│
├── census-income-prediction.ipynb
├── README.md
├── requirements.txt
│
├── data/
│   ├── adult.data
│   ├── adult.names
│   └── adult.test
```

---

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/ashleylai28/census-income-prediction.git
```

2. Install the required packages.

```bash
pip install -r requirements.txt
```

3. Open the notebook.

```bash
jupyter notebook census-income-prediction.ipynb
```

---

## Future Improvements

Potential future enhancements include:

- Compare additional models such as Random Forest and Gradient Boosting
- Optimize classification thresholds for different business objectives
- Explore feature importance and model explainability
- Evaluate additional feature engineering techniques

---

## Author

Ashley [Last Name]
