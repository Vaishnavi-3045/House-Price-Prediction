# 🏠 House Price Prediction

## 📌 Project Overview
This project focuses on predicting residential house sale prices using machine learning techniques and the Ames Housing Dataset. It explores how property characteristics such as overall quality, living area, year built, basement area, and garage features influence house prices.

The project includes exploratory data analysis, data cleaning, feature engineering, model comparison, hyperparameter tuning, and feature importance analysis.

## 🎯 Objectives
- Perform detailed Exploratory Data Analysis (EDA).
- Handle missing values using appropriate imputation techniques.
- Encode categorical features and scale numerical data.
- Analyze relationships between property features and sale prices.
- Build and compare six regression models.
- Tune Random Forest and Gradient Boosting using GridSearchCV.
- Identify important features influencing house prices.

## 📊 Dataset
- **Dataset:** Ames Housing Dataset
- **Rows:** 1,460 residential properties
- **Target Variable:** `SalePrice`
- **File:** `data.csv`

The dataset contains property attributes covering quality, size, construction year, neighborhood, basement, garage, and other housing characteristics.

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## 🔄 Project Workflow
1. Data loading and initial inspection
2. Missing value analysis
3. Handling missing values through median, mode, and domain-based imputation
4. Dropping columns with more than 50% missing values
5. One-hot encoding of categorical variables
6. Feature scaling using StandardScaler
7. Exploratory Data Analysis and visualization
8. Log transformation of the target variable (`SalePrice`)
9. Train-test split
10. Training and comparison of six regression models
11. Five-fold cross-validation
12. Hyperparameter tuning using GridSearchCV
13. Actual vs. predicted analysis and residual visualization
14. Feature importance analysis
15. Saving the tuned model using Joblib

## 🤖 Models Evaluated

Six regression models were trained and compared:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

## 📈 Initial Model Comparison

| Model | Test R² | CV R² (Mean) |
|---|---:|---:|
| Ridge Regression | 0.9173 | 0.8072 |
| Linear Regression | 0.9149 | 0.7225 |
| Random Forest | 0.8815 | 0.8491 |
| Gradient Boosting | 0.8647 | 0.8724 |
| Lasso Regression | 0.8630 | 0.8395 |
| Decision Tree | 0.7986 | 0.6458 |

Ridge Regression achieved the highest test R² in the initial model comparison, while Gradient Boosting achieved the highest mean cross-validation R².

## ⚙️ Hyperparameter Tuning
GridSearchCV with 5-fold cross-validation was used to tune both Random Forest and Gradient Boosting models.

**Tuned Random Forest:**
- CV R²: 0.8520
- Test R²: 0.8409

**Tuned Gradient Boosting:**
- CV R²: 0.8790
- Test R²: 0.8689
- MAE: $17,153
- RMSE: $31,713

Tuned Gradient Boosting was selected as the final model based on the test R² comparison between the two tuned models.

## 🔍 Feature Importance
The tuned Gradient Boosting model identified the following as the most influential features:

- GrLivArea — Above-ground living area
- YearBuilt — Year of construction
- TotalBsmtSF — Total basement area
- ExterQual_TA — Exterior quality category
- GarageArea — Garage area
- GarageCars_3 — Garage capacity category
- Fireplaces
- BsmtFinSF1 — Basement finished area
- YearRemodAdd — Year of remodeling
- LotArea — Lot size

Above-ground living area was the most important feature, contributing approximately 33.6% of the model's feature importance.

## 💡 Key Insights
- Overall quality and living area have strong relationships with house sale prices.
- Newer homes generally tend to have higher median sale prices.
- Neighborhood significantly influences house price variation.
- Basement and garage features contribute additional predictive information.
- Gradient Boosting performed strongly in cross-validation compared with the other initial models.

## ⚠️ Challenges Faced
- Handling extensive missing values across multiple features.
- Distinguishing missing data from the actual absence of property features.
- Managing high dimensionality after one-hot encoding.
- Addressing target skewness using log transformation.
- Comparing models using test and cross-validation metrics.
- Balancing model performance and overfitting during tuning.

## 🏁 Conclusion
This project demonstrates an end-to-end machine learning workflow for residential house price prediction using the Ames Housing Dataset. Through data cleaning, exploratory analysis, feature engineering, model comparison, and hyperparameter tuning, multiple regression approaches were evaluated and Gradient Boosting was selected as the final tuned model.

The project helped develop practical experience in regression modeling, data preprocessing, cross-validation, model evaluation, and feature interpretation.

## 👩‍💻 Author
**Thodkar Vaishnavi**
