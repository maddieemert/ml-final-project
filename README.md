# DS 4021 Final Project: Predicting Counseling or Therapy Use

## Research question

Among U.S. undergraduates with elevated depressive symptoms, how well do demographic characteristics and symptom severity predict whether they report using counseling or therapy in the past 12 months?

## Software and platform

The project uses Python 3.13.18 and Jupyter notebooks (`.ipynb`) in Google Colab on a Linux runtime.

**Packages:** pandas, NumPy, scikit-learn, Matplotlib, seaborn, and PyTorch.

## Repository contents

The tree below shows the planned final structure. The descriptive analysis notebook, final evaluation notebook, `OUTPUT/` folder, and final report are pending upload.

```text
.
├── .gitignore
├── README.md
├── Data/
│   ├── HMS_dev_set.csv
│   └── HMS_reporting_set.csv
├── NOTEBOOKS/
│   ├── DS4021_individual_finalproject.ipynb
│   ├── DS4021_individual_finalproject_logistic_and_svm.ipynb
│   ├── DS4021_individual_finalproject_neural_network.ipynb
│   ├── README.md
│   ├── descriptive_analysis.ipynb
│   └── final_reporting_set_evaluation.ipynb
├── OUTPUT/
└── final_report.pdf
```

- **`Data/`** contains the development and reporting sets from the 2025–26 Healthy Minds Study. We use the development set for descriptive analysis, model training, tuning, and cross-validation. We reserve the reporting set for the final evaluation.
- **`NOTEBOOKS/`** includes three individual modeling notebooks, a group descriptive analysis notebook, and a final reporting-set evaluation notebook.
- **`OUTPUT/`** is for figures and tables saved separately from the notebooks. It can be empty when all outputs are shown in the notebooks.
- **`final_report.pdf`** summarizes the research question, methods, model comparison, and final reporting-set results.

## Group Member Responsibilities

| Student | Assigned modeling task |
| --- | --- |
| Clairice Lou | Random Forest (bagging) and Gradient Boosting (boosting) |
| Maddie Emert | Neural Network |
| Syd Nguyen | L2-penalized Logistic Regression and Support Vector Machine |
