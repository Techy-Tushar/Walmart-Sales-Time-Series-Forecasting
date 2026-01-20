# Walmart Sales Time Series Forecasting

## Project Overview

This project presents an end-to-end **time series forecasting solution** using Walmart’s historical weekly sales data.
The objective is to predict future weekly sales by capturing seasonality, trends, holiday effects, and promotional impacts across multiple stores and departments.

The forecasting problem is transformed into a supervised machine learning task using advanced feature engineering techniques and modeled using **XGBoost regression**, a method widely adopted in real-world retail forecasting systems.

---

## Dataset Description

The project uses four datasets:

* **train.csv** — Historical weekly sales by store and department
* **test.csv** — Test period sales data
* **features.csv** — Economic indicators, holidays, and promotional markdowns
* **stores.csv** — Store-level metadata such as store type and size

---

## Project Workflow

1. **Data Loading & Understanding**
2. **Datetime Conversion & Sorting**
3. **Dataset Merging**
4. **Missing Value Handling**
5. **Exploratory Data Analysis**

   * Overall sales trend
   * Rolling mean analysis
   * Holiday impact
   * Store-type comparison
   * Monthly seasonality
6. **Feature Engineering**

   * Lag features (1, 2, 4, 8, 12 weeks)
   * Rolling statistics
   * Calendar-based features
7. **Time-Based Train–Validation Split**
8. **Baseline Forecasting Models**

   * Naive forecast
   * Moving average forecast
9. **Machine Learning Modeling**

   * XGBoost regression
10. **Model Evaluation & Comparison**
11. **Prediction Visualization**
12. **Feature Importance Analysis**
13. **Business Insights & Conclusion**

---

## Feature Engineering Highlights

* Lag-based historical sales features
* Rolling mean and rolling standard deviation
* Weekly, monthly, and yearly seasonality indicators
* Holiday flags and promotional markdown variables

These features enable the model to learn both short-term demand behavior and long-term seasonal patterns.

---

## Models Implemented

| Model              | Description                                 |
| ------------------ | ------------------------------------------- |
| Naive Forecast     | Uses previous week sales as prediction      |
| Moving Average     | Smooths short-term fluctuations             |
| XGBoost Regression | Advanced machine learning forecasting model |

---

## Model Performance

| Model              | MAE       | RMSE      |
| ------------------ | --------- | --------- |
| Naive Forecast     | ~1659     | ~3761     |
| Moving Average (4) | ~1692     | ~3791     |
| **XGBoost**        | **~1451** | **~3099** |

The XGBoost model achieved **over 12% improvement** compared to baseline approaches.

---

## Key Insights

* Weekly sales exhibit strong **seasonality and holiday-driven spikes**
* Recent historical demand is the most influential predictor
* Rolling averages outperform single-point lag values
* Promotional markdowns significantly impact short-term demand
* Machine learning models outperform traditional forecasting baselines for large-scale retail data

---

## Business Applications

* Inventory demand planning
* Promotion effectiveness analysis
* Supply chain optimization
* Store-level sales forecasting
* Seasonal demand anticipation

---

## Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* XGBoost

---

## Conclusion

This project demonstrates how time series forecasting can be effectively approached using machine learning techniques for large-scale retail datasets.
By combining domain-driven feature engineering with gradient boosting models, the final solution delivers accurate, interpretable, and scalable sales forecasts suitable for real-world business deployment.

---

## Author

**Tushar Rathod**

Aspiring Data Scientist | Data Analyst
📌 GitHub • LinkedIn • Portfolio

---

⭐ If you find this project useful, feel free to star the repository!
