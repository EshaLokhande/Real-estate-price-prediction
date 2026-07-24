# 🏢 Real Estate Price Prediction Pipeline

An end-to-end Machine Learning regression project built with Scikit-Learn to predict real estate housing prices.

## 📌 Project Highlights
- **Automated Data Preprocessing:** Utilized Scikit-Learn `Pipeline` with `SimpleImputer` (median strategy) and `StandardScaler` for robust data preparation.
- **Model Training & Evaluation:** Implemented Regression models and evaluated performance using Root Mean Squared Error (RMSE).
- **Validation Strategy:** Applied 10-Fold Cross-Validation (`cross_val_score`) to avoid overfitting and ensure production readiness.
- **Model Serialization:** Exported the trained model using `joblib` for live predictions and deployment.

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-Learn, Joblib

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/real-estate-price-prediction.git](https://github.com/your-username/real-estate-price-prediction.git)