# Visual Pattern Mining for XAI in Healthcare Analytics

An end-to-end exploratory data analysis, dimensionality reduction, and Explainable AI (XAI) project analyzing clinical heart disease records to uncover hidden patient subgroups and interpret model predictions.

## Project Overview
Healthcare datasets often contain complex, non-linear relationships across clinical measurements. This project combines **visual pattern mining** with **interpretable machine learning** to:
1. Explore distributions, correlations, and clinical feature relationships through structured **EDA**.
2. Visualize high-dimensional patient clusters and separability using **PCA** and **t-SNE**.
3. Train a hyperparameter-tuned **Random Forest** classifier to predict heart disease risk.
4. Apply **LIME (Local Interpretable Model-agnostic Explanations)** to explain individual predictions and rank the most influential clinical features.

## Tech Stack
- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning & Dimensionality Reduction:** Scikit-Learn (PCA, t-SNE, Random Forest, GridSearchCV/RandomizedSearchCV)
- **Explainable AI (XAI):** LIME

## Key Workflow
1. **Data Cleaning & Preprocessing:** Handled missing values, encoded categorical clinical attributes, and standardized numerical features.
2. **Exploratory Data Analysis (EDA):** Visualized feature distributions, correlation heatmaps, and target class comparisons.
3. **Visual Pattern Mining (PCA & t-SNE):** Projected clinical features into 2D space to examine patient clustering patterns and class overlap.
4. **Predictive Modeling:** Trained and tuned a Random Forest classifier, evaluating performance across accuracy, precision, recall, F1-score, and ROC-AUC.
5. **Model Explainability (LIME):** Generated local explanations for individual patient predictions to highlight which clinical indicators drove each classification.
