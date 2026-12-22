# Credit Risk Management Using Machine Learning

## Project Overview

This project focuses on credit risk assessment and loan default prediction using Python, Data Analytics and Machine Learning.

It analyses borrower and loan-related information to identify potential default risks and estimate expected credit losses.

Two Machine Learning algorithms, Logistic Regression and Random Forest, are implemented and compared to evaluate their ability to identify potential loan defaulters.

The project also applies the Expected Loss framework using Probability of Default (PD), Loss Given Default (LGD) and Exposure at Default (EAD).

## Objectives

- Understand credit risk in financial institutions.
- Analyse borrower and loan-related information.
- Identify potential loan default cases.
- Perform data cleaning and preprocessing.
- Develop Machine Learning classification models.
- Compare Logistic Regression and Random Forest.
- Evaluate model performance.
- Calculate Expected Credit Loss.
- Identify customers with higher estimated expected losses.

## Dataset

**Dataset Name:** Credit Risk Dataset

**Source:** Kaggle

**Dataset Author:** laotse

**Dataset Link:**
https://www.kaggle.com/datasets/laotse/credit-risk-dataset

The dataset includes borrower and loan-related variables such as:

- Person Age
- Person Income
- Home Ownership
- Employment Length
- Loan Intent
- Loan Grade
- Loan Amount
- Loan Interest Rate
- Loan Status
- Loan Percent Income
- Previous Credit Default Information
- Credit History Length

The target variable is `loan_status`, which represents whether the borrower defaulted.

- 0 = Non-default
- 1 = Default

## Technologies and Libraries

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- KaggleHub

## Project Workflow

1. Import required Python libraries.
2. Download and load the credit risk dataset.
3. Examine dataset structure and missing values.
4. Remove duplicate records.
5. Clean and validate the target variable.
6. Separate independent and dependent variables.
7. Identify numerical and categorical variables.
8. Perform train-test splitting.
9. Apply data preprocessing and feature encoding.
10. Train Logistic Regression.
11. Train Random Forest.
12. Compare model performance.
13. Estimate Probability of Default (PD).
14. Calculate Expected Loss.
15. Identify the top 10 customers with the highest estimated expected loss.
16. Export model metrics and expected loss reports.

## Machine Learning Algorithms

### 1. Logistic Regression

Used as a classification model to estimate the probability of loan default.

### 2. Random Forest Classifier

Uses an ensemble of decision trees to classify borrowers and estimate default probabilities.

## Model Evaluation

Both models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

The models are compared using their test-set performance.

## Expected Loss Calculation

The project applies the Expected Loss formula:

**Expected Loss = PD × LGD × EAD**

Where:

- PD = Probability of Default
- LGD = Loss Given Default
- EAD = Exposure at Default

The notebook uses an illustrative LGD assumption of 40%.

Expected losses are calculated for test-set customers and ranked in descending order to identify the highest estimated loss exposures.

## Output Files

The notebook generates:

- `credit_expected_loss.csv`
- `credit_model_metrics.csv`

These files contain customer-level expected loss estimates and model performance comparison results.

## Key Learning Outcomes

- Understanding credit risk management.
- Analysing borrower credit information.
- Applying classification algorithms.
- Comparing Logistic Regression and Random Forest.
- Understanding Probability of Default.
- Understanding Loss Given Default.
- Understanding Exposure at Default.
- Calculating Expected Credit Loss.
- Identifying high-risk loan exposures.

## How to Run the Project

1. Open the notebook using Google Colab or Jupyter Notebook.
2. Install the required Python libraries.
3. Configure Kaggle dataset access.
4. Run the notebook cells sequentially.
5. Review model evaluation results.
6. Analyse expected loss estimates.
7. Download the generated CSV reports.

## Important Disclaimer

This project is developed for educational and academic purposes.

The dataset and model outputs are used for classroom analysis. The LGD assumption of 40% is illustrative and not an institution-specific validated estimate. Model predictions should not be treated as actual lending decisions or guaranteed credit loss forecasts.

## Author

Developed as an academic Financial Technology practical project.
