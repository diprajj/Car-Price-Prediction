# 🚗 Used Car Price Prediction

This project predicts the selling price of used cars using machine learning regression algorithms.

## 📌 Objective
To estimate accurate car prices based on features like mileage, fuel type, transmission, and engine size.

## 📊 Approach
1. **Data Cleaning:** Removed duplicates, handled missing values, and performed label encoding for categorical features.
2. **Exploratory Data Analysis (EDA):** Used Pandas Profiling for quick dataset insights.
3. **Model Building:** Trained and tuned multiple ML models:
   - Linear Regression
   - Random Forest Regressor
   - Gradient Boosting Regressor
4. **Model Evaluation:** Selected the model with the lowest RMSE and highest R² score.

## 🛠 Tech Stack
- Python (Pandas, NumPy)
- scikit-learn
- Pandas Profiling
- Matplotlib for visualization

## 🚀 Setup
```bash
pip install -r requirements.txt
jupyter notebook PRJ_Used_Cars_Cost_Prediction.ipynb
```

## 📈 Results
- Gradient Boosting achieved the highest prediction accuracy.
- Reduced RMSE compared to baseline model significantly.
