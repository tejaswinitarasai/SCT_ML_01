# House Price Prediction using Linear Regression

## Overview

This project implements a Linear Regression model to predict house prices based on:

- Ground Living Area (GrLivArea)
- Number of Bedrooms (BedroomAbvGr)
- Number of Full Bathrooms (FullBath)

The model is trained using the House Prices dataset.

---

## Dataset

Dataset: train.csv

Target Variable:
- SalePrice

Features Used:
- GrLivArea
- BedroomAbvGr
- FullBath

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

1. Load the dataset.
2. Select the required features.
3. Split the data into training and testing sets.
4. Train a Linear Regression model.
5. Predict house prices.
6. Evaluate the model using:
   - R² Score
   - MAE (Mean Absolute Error)
   - RMSE (Root Mean Squared Error)
7. Visualize the results using plots.

---

## Output

The notebook generates:

- Actual vs Predicted Plot
- Residual Plot
- Price vs GrLivArea
- Price vs Bedrooms
- Price vs Bathrooms

---

## Evaluation Metrics

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

---

## Project Structure

```
SCT_ML_01/
│
├── train.csv
├── notebooks/
│   └── housepriceprediction.ipynb
├── README.md
└── requirements.txt
```

---

## Conclusion

The Linear Regression model successfully predicts house prices using the selected features. The evaluation metrics and visualizations help assess the model's performance and prediction accuracy.