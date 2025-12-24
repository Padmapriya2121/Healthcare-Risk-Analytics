# Healthcare Risk Analytics

## Project Overview
Predict heart disease risk using UCI Heart Dataset (Kaggle).

## Dataset
- Source: Kaggle
- 918 rows, 12 columns
- Cleaned and preprocessed

## Steps
1. Data Cleaning & EDA
   - Missing values: none
   - Visualizations: Age distribution, Sex vs Disease, Chest Pain vs Disease, Cholesterol, Correlation heatmap
2. Model Building
   - Logistic Regression → 80% Accuracy
   - Random Forest → 82% Accuracy (Best Model)
3. Feature Importance
   - Top features: cp, thalach, oldpeak, etc.
4. Future Work
   - Hyperparameter tuning
   - Deployment via Streamlit / Flask

## How to Run
1. Open `notebooks/healthcare_analysis.ipynb` in Jupyter
2. Run all cells sequentially