# Online Job Portal

This academic prototype uses a Jupyter notebook to explore 1,500 synthetic job applications. Its interactive form takes a company, job title, degree, years of experience and skill count, then displays a simulated selection outcome and an estimated annual salary in Indian rupees.

[Open the notebook](project.ipynb) · [View the synthetic dataset](dataset.csv)

## Run the prototype

Download or clone the repository and open a terminal in its directory. Keep the notebook and CSV together.

```sh
python -m pip install jupyterlab ipywidgets pandas numpy matplotlib seaborn scikit-learn
python -m jupyterlab project.ipynb
```

Run all cells in order. In the final form, choose a company, job title and degree, enter experience and skill count, then select **Predict**. The GitHub preview shows the saved analysis. The form requires a running Jupyter kernel.

## Results on held-out synthetic applications

| Task | Model | Test result |
| --- | --- | --- |
| Applicant selection | Logistic regression | 84.8% accuracy |
| Applicant selection | Random forest | 91.2% accuracy |
| Annual salary | Linear regression | R² of 0.9802 and RMSE of approximately ₹30,741 |
| Annual salary | Random forest | R² of 0.9577 and RMSE of approximately ₹44,917 |

The classification comparison used a stratified 25% test split. The salary comparison used a separate 20% test split. Both used a fixed random seed of 42. The form uses the random forest classifier and the linear salary model.

## Interpretation

These results describe patterns in the supplied synthetic dataset. The evaluation uses random splits of the same dataset, so performance on real applicants or at new employers remains unknown. The form illustrates model behaviour for an academic exercise.

The subsequent [Résumé Callback Analysis](https://github.com/harshsandhu03/resume-callback-analysis) examines a separate field-experiment dataset.
