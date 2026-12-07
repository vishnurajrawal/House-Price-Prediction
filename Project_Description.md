# House-Price-Prediction-
Predicting house prices from 545 properties using LassoLarsIC, RandomForest and SVR in python, with EDA, 5-fold  cross-validation and model comparison. Best test R^2 = 0.66
Predicting house prices from property features (area, bedrooms, bathrooms, stories, parking, location, amenities and furnishing) using Python and scikit-learn.
Final project for the Certificate Course on Data Analytics & Business Intelligence (DA-15), SSCBS, University of Delhi.

## Highlights
- EDA with histogram, correlation heatmap and scatter plots
- Compared LassoLarsIC, Random Forest and SVR
- 5-fold cross-validation for reliable evaluation
- Best model: LassoLarsIC (test R² 0.66, CV R² 0.65)
- Random Forest overfit (train R² 0.95, test R² about 0.56)
- SVR improved from R² -0.06 to 0.61 after feature and target scaling

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## Files
- `Housing_Price_Prediction.ipynb`: full code
- `Housing.xlsx`: dataset (Kaggle Housing Prices)
- `Project_Report.pdf`: detailed report
