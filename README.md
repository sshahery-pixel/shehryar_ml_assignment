# Introduction to Machine Learning Methods – Exercise Projects

This repository contains my coursework and Jupyter notebooks for the **Introduction to Machine Learning Methods** course.

## Notebooks

- [`exercise_project_1.ipynb`](exercise_project_1.ipynb) — Linear Regression (`smartphones_data.csv`, predicting `Price`)
- [`exercise_project_2.ipynb`](exercise_project_2.ipynb) — Logistic Regression (`Coderush-26-ML-Train.csv`, 3-class `label` classification)
- [`exercise_project_3_svr.ipynb`](exercise_project_3_svr.ipynb) — Support Vector Regression, `SVR` (`smartphones_data.csv`, with `GridSearchCV` tuning)
- [`exercise_project_3_svc.ipynb`](exercise_project_3_svc.ipynb) — Support Vector Classification, `SVC` (`Coderush-26-ML-Train.csv`)
- [`exercise_project_4_decision_tree.ipynb`](exercise_project_4_decision_tree.ipynb) — Decision Tree (`Coderush-26-ML-Train.csv`, exports `decision_tree.svg`)
- [`exercise_project_4_random_forest.ipynb`](exercise_project_4_random_forest.ipynb) — Random Forest (`Coderush-26-ML-Train.csv`, plus `RandomForestRegressor` on `smartphones_data.csv`)
- [`exercise_project_5_knn_smartphone_5g.ipynb`](exercise_project_5_knn_smartphone_5g.ipynb) — K-Nearest Neighbors for `has_5g`, plus `KNeighborsRegressor` for `Price` (`smartphones_data.csv`)
- [`exercise_project_5_knn_coderush.ipynb`](exercise_project_5_knn_coderush.ipynb) — K-Nearest Neighbors classification (`Coderush-26-ML-Train.csv`, 3,000-row sample)
- [`decision_tree.svg`](decision_tree.svg) — Exported decision tree visualization from Project 4

## Running the Notebooks

The course datasets (`smartphones_data.csv`, `Coderush-26-ML-Train.csv`, `Coderush-26-ML-test.csv`) are not included in this repository. Place them in the same folder as the notebooks.

Required packages: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn` and Jupyter.

## Note on AI Assistance

I built these project files and implementations, and then used AI tools to formalize, structure, comment and clean up the Jupyter notebooks for clarity. Gemini was also used for the labeled optimization/advanced experiment cells (`# AI-assisted ... (Gemini):`) inside the notebooks.
