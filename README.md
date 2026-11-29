# 📈 Sales Forecasting System

A Machine Learning project that analyzes historical sales data to identify trends and forecast future sales using regression models.

---

## 📌 Project Overview

Businesses rely on accurate sales forecasting to optimize inventory, improve revenue planning, and support better business decisions.

This project analyzes over **3 million historical sales records**, performs exploratory data analysis, engineers time-based features, and compares multiple regression models to predict future sales.

---

## 🎯 Objectives

- Analyze historical sales data
- Perform data cleaning and preprocessing
- Identify seasonal sales trends
- Engineer time-based features
- Train multiple machine learning models
- Compare model performance
- Forecast future sales

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📂 Project Structure

```text
Sales-Forecasting-System
│
├── data
├── notebooks
├── charts
├── screenshots
├── models
├── reports
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 📊 Dataset

Dataset: **Store Sales Time Series Forecasting**

Source:
https://www.kaggle.com/competitions/store-sales-time-series-forecasting

Dataset contains:

- Date
- Store Number
- Product Family
- Sales
- Promotion Information

Total Records:

- 3,000,888 rows
- 6 original columns

---

## 📋 Data Preprocessing

- Checked missing values
- Removed duplicate records
- Converted Date column to datetime
- Encoded categorical variables
- Created time-based features

New Features:

- Year
- Month
- Day
- Day of Week
- Week of Year
- Quarter

---

## 📈 Exploratory Data Analysis

Performed:

- Daily Sales Trend
- Monthly Sales Trend
- Average Sales by Month
- Average Sales by Weekday
- Feature Importance Analysis
- Actual vs Predicted Sales Comparison

---

## 🤖 Machine Learning Models

Three regression models were trained and evaluated.

| Model | MAE | RMSE |
|------|------:|------:|
| Linear Regression | 529.71 | 1095.96 |
| Decision Tree Regressor | 113.84 | 548.83 |
| Random Forest Regressor | 126.84 | **531.40** |

---

## 🏆 Best Model

Random Forest Regressor achieved the lowest RMSE, making it the preferred model for this sales forecasting task.

---

## 📷 Project Screenshots

### Daily Sales Trend

![Daily Sales](screenshots/02_daily_sales_trend.png)

---

### Monthly Sales Trend

![Monthly Sales](screenshots/03_monthly_sales_trend.png)

---

### Average Monthly Sales

![Monthly Average](screenshots/04_average_sales_by_month.png)

---

### Average Sales by Weekday

![Weekday Sales](screenshots/05_average_sales_by_weekday.png)

---

### Actual vs Predicted Sales

![Prediction](screenshots/06_actual_vs_predicted.png)

---

### Feature Importance

![Feature Importance](screenshots/07_feature_importance.png)

---

### Model Comparison

![Comparison](screenshots/08_model_comparison.png)

---

## 💼 Business Insights

- Sales increase significantly during November and December.
- Weekend sales are generally higher than weekday sales.
- Promotions have a noticeable impact on sales.
- Time-based features improve forecasting performance.

## Dataset

The dataset is not included in this repository because of GitHub's file size limits.

You can download it from:
https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data


## Trained Model

The trained Random Forest model is not included because its size exceeds GitHub's file size limit.

---

## 🚀 Future Improvements

- Use XGBoost or LightGBM for improved accuracy.
- Build an interactive Streamlit dashboard.
- Deploy the forecasting model as a web application.
- Integrate real-time sales data.

---

## 👩‍💻 Author

**Princy**

Aspiring Data Scientist | Machine Learning Enthusiast | Python Developer

GitHub:
https://github.com/princy-007
