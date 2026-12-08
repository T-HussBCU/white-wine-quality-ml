# white-wine-quality-ml
white-wine-quality-ml
# Predicting High-Quality White Wines with Machine Learning

## Dataset
Wine Quality dataset (white wine file) from the UCI Machine Learning Repository.
Cortez, P., Cerdeira, A., Almeida, F., Matos, T. and Reis, J. (2009).
Licensed under CC BY 4.0: https://archive.ics.uci.edu/dataset/186/wine+quality

## How to run
1. Open `wine_quality.ipynb` in Google Colab.
2. upload winequality-white.csv to MyDrive/CMP6202/datasets/ in Google Drive, or change DATA_PATH in cell 3 to wherever it's saved.
3. Run all cells from top to bottom.

## Results
- Removed 937 duplicate rows, leaving 3,961 wines (20.8% good).
- Compared Regression, Decision Tree, Random Forest and Gradient Boosting.
- Tuned Random Forest (with class_weight="balanced") found 70% of good wines
  on the test set (F1 = 0.636), compared with 35% for the default Random Forest.
- Most important features: alcohol, density and chlorides.

## Files
- `wine_quality.ipynb` – full notebook (EDA, modelling, tuning, evaluation)
- `winequality-white.csv` – dataset
