# Online Job Portal — Predictive Modelling Prototype

An academic Jupyter notebook prototype exploring applicant selection and salary prediction using 1,500 synthetic job applications. The project was developed during a university-supervised internship at Guru Nanak Dev University to experiment with classification, regression and an interactive prediction interface.

[Open the notebook](project.ipynb) · [View the synthetic dataset](dataset.csv)

## Objectives

- Explore patterns in job applications, selection outcomes and salaries.
- Compare statistical and machine learning models for classification and regression.
- Build an interactive form to demonstrate model predictions.

## Dataset and methodology

The supplied synthetic dataset contains company, job title, educational degree, years of experience, number of skills, application source, annual salary (INR) and selection outcome.

The analysis includes descriptive statistics, exploratory visualisations and comparisons of selection rates and salaries. The models use company, job title, degree, experience and skill count as inputs, with categorical encoding and numerical scaling in scikit-learn pipelines.

- **Applicant selection:** Logistic regression and random forest classification; stratified 75/25 train/test split.
- **Salary prediction:** Linear regression and random forest regression; 80/20 train/test split.

Both splits use a fixed random seed of 42.

## Results on held-out synthetic applications

| Task | Model | Test result |
| --- | --- | --- |
| Applicant selection | Logistic regression | 84.8% accuracy |
| Applicant selection | Random forest | 91.2% accuracy |
| Annual salary | Linear regression | R² = 0.9802; RMSE ≈ ₹30,741 |
| Annual salary | Random forest | R² = 0.9577; RMSE ≈ ₹44,917 |

Random forest performed better for the classification task, while linear regression performed better for salary prediction on this dataset. The comparison illustrates that greater model complexity does not necessarily produce better results.

## Run the prototype

Download or clone the repository and open a terminal in its directory. Keep the notebook and CSV together.

```sh
python -m pip install jupyterlab ipywidgets pandas numpy matplotlib seaborn scikit-learn
python -m jupyterlab project.ipynb
```

Run all cells in order. In the final interactive form, choose a company, job title and degree, enter experience and skill count, and select **Predict**. The form displays a simulated selection outcome and estimated annual salary in Indian rupees, using the random forest classifier and linear regression salary model.

A running Jupyter kernel is required for the interactive form; the GitHub notebook preview shows the saved analysis.

## Limitations and next steps

The results reflect patterns in the synthetic dataset and random splits from the same data. They do not establish how the models would perform with real applicants, employers or changing labour-market conditions. The prototype is an academic demonstration, not a deployed recruitment platform or a tool for making hiring decisions.

The subsequent [Resume Callback Analysis](https://github.com/harshsandhu03/resume-callback-analysis) uses a separate field-experiment dataset to examine classification thresholds, grouped model evaluation and demographic differences in model performance.

## Author

Harshwardhan Singh — Computational Statistics and Data Analytics, Guru Nanak Dev University, India.
