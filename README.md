# Task 02 - Job Posting with Skill Thresholds

## Project Overview

This project implements an AI-powered Job Posting with Skill Thresholds system. It matches students with suitable jobs based on their verified skill scores using cosine similarity and validates whether they satisfy the required job skill thresholds. A Logistic Regression model is used to evaluate candidate eligibility.

---

## Objectives

- Generate match vectors for students and jobs.
- Calculate similarity between students and job requirements.
- Validate job skill thresholds.
- Rank candidates based on match score.
- Evaluate the model using machine learning metrics.

---

## Features

- Student and Job dataset processing
- Data preprocessing and normalization
- Match vector generation
- Cosine similarity matching
- Candidate ranking
- Skill-wise threshold validation
- Explainable eligibility results
- Logistic Regression model
- Baseline comparison
- Accuracy, Precision, Recall and F1 Score evaluation
- Confusion Matrix visualization
- CSV report generation
- Model serialization using Joblib

---

## Project Structure

```
Task_02_Job_Posting_Skill_Thresholds/
│
├── data/
│   ├── students.csv
│   ├── jobs.csv
│   └── thresholds.csv
│
├── models/
│   └── logistic_regression_model.pkl
│
├── outputs/
│   ├── match_results.csv
│   ├── ranked_candidates.csv
│   ├── threshold_validation.csv
│   └── evaluation_report.csv
│
├── task02.ipynb
├── requirements.txt
└── README.md
```

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Joblib
- Jupyter Notebook

---

## Machine Learning Workflow

1. Load datasets
2. Perform data preprocessing
3. Normalize skill scores
4. Generate match vectors
5. Calculate cosine similarity
6. Rank candidates
7. Validate skill thresholds
8. Train Logistic Regression model
9. Evaluate model performance
10. Save reports and trained model

---

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

## Output Files

- match_results.csv
- ranked_candidates.csv
- threshold_validation.csv
- evaluation_report.csv
- logistic_regression_model.pkl

---

## Results

The model successfully:

- Generated match vectors
- Ranked candidates
- Validated job thresholds
- Predicted eligibility using Logistic Regression
- Produced evaluation metrics and reports

---

## Future Improvements

- Integrate real-world job datasets
- Deploy using FastAPI
- Add recommendation engine
- Improve matching using embeddings
- Connect with a database

---

## Author

**Amar Jaiswal**