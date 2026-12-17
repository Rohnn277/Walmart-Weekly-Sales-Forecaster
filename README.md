## Walmart Weekly Sales Forecaster 📊

### Predicting Store-Level Sales Using Machine Learning

## 📌 Project Overview

The **Walmart Weekly Sales Forecaster** is a Data Analytics and Machine Learning project that analyzes historical Walmart sales data and predicts future weekly sales for individual stores.

The project uses Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn to perform data cleaning, Exploratory Data Analysis (EDA), business analysis, Machine Learning model development, and sales forecasting.

The main goal is to understand historical sales patterns, identify important business factors, compare prediction models, and forecast weekly sales for the next 12 weeks.

## 🎯 Project Objectives

- Analyze historical Walmart weekly sales data.
- Perform data cleaning and preprocessing.
- Explore sales trends across stores, months, years, and holidays.
- Identify the highest and lowest-performing stores.
- Understand factors influencing weekly sales.
- Build Machine Learning models for sales prediction.
- Compare Linear Regression and Random Forest.
- Forecast the next 12 weeks of sales for all 45 stores.

## 📂 Dataset Information

The dataset contains historical Walmart weekly sales records.

| Dataset Details | Information |
|---|---|
| Total Records | 6,435 |
| Total Stores | 45 |
| Time Period | February 2010 – October 2012 |
| Total Sales | Approximately $6.74 Billion |
| Missing Values | 0 |
| Duplicate Rows | 0 |

### Dataset Features

- `Store` – Store identification number.
- `Date` – Weekly sales date.
- `Weekly_Sales` – Total weekly sales.
- `Holiday_Flag` – Indicates whether the week contains a holiday.
- `Temperature` – Temperature during the week.
- `Fuel_Price` – Fuel price.
- `CPI` – Consumer Price Index.
- `Unemployment` – Unemployment rate.

## 🛠️ Technologies & Tools Used

**Programming Language**
- Python

**Libraries**
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

**Development Environment**
- Google Colab
- Jupyter Notebook

## 🔄 Project Workflow

1. **Data Collection:** Load the Walmart sales dataset.
2. **Data Cleaning:** Check missing values, duplicates, and date formats.
3. **Data Exploration:** Understand the dataset using statistical analysis.
4. **Feature Engineering:** Extract Year, Month, Week, and other date-related features.
5. **Exploratory Data Analysis:** Analyze sales trends and store performance.
6. **Data Visualization:** Create charts, graphs, and correlation heatmaps.
7. **Model Development:** Train Linear Regression and Random Forest models.
8. **Model Evaluation:** Compare model performance using MAE, RMSE, and R².
9. **Sales Forecasting:** Predict weekly sales for the next 12 weeks for all stores.
10. **Export Results:** Save forecasts as CSV and the trained model as a Joblib file.

## 📊 Exploratory Data Analysis (EDA)

The project includes:

- Overall weekly sales trend analysis.
- Year-wise and month-wise sales analysis.
- Top 10 performing Walmart stores.
- Lowest 10 performing Walmart stores.
- Holiday vs. non-holiday sales comparison.
- Correlation heatmap.
- Store performance analysis.
- Feature importance analysis.

## 🔍 Key Business Insights

- **Store 20** recorded the highest total sales, approximately $301 million.
- **Store 33** recorded the lowest total sales, approximately $37 million.
- Holiday weeks showed approximately 7.8% higher average weekly sales than non-holiday weeks.
- Holiday sales periods showed noticeable seasonal spikes.
- Store identity was the strongest individual input correlation with weekly sales in the analysis.
- Store-level and seasonal patterns are important for sales forecasting.

## 🤖 Machine Learning Models

Two Machine Learning algorithms were developed and compared.

### 1. Linear Regression

Used as the baseline model to predict weekly sales based on store, date-related, holiday, and economic features.

### 2. Random Forest Regressor

Used to capture more complex, non-linear relationships in the sales data and improve prediction performance.

## 📈 Model Performance Comparison

Both models were evaluated using a time-based train-test split:

- First 80% of dates: Training data.
- Last 20% of dates: Testing data.

| Evaluation Metric | Linear Regression | Random Forest |
|---|---:|---:|
| MAE | 415,205.08 | 102,732.31 |
| RMSE | 493,553.29 | 185,715.66 |
| R² Score | 0.1402 | 0.8789 |

### Model Evaluation

Random Forest performed better than Linear Regression on the test dataset.

- MAE decreased substantially.
- RMSE decreased substantially.
- R² improved from 0.14 to approximately 0.88.
- Random Forest explained approximately 87.89% of the variation in test sales.

**Final Selected Model: Random Forest Regressor**

## 🔮 12-Week Sales Forecasting

The final Random Forest model was retrained using all 6,435 available records.

The model then generated weekly sales predictions for all 45 Walmart stores for the next 12 weeks after the historical dataset.

Future input assumptions:

- Temperature: Historical store average for the corresponding week of the year.
- Fuel Price: Latest known store value.
- CPI: Latest known store value.
- Unemployment: Latest known store value.
- Holiday Flag: Thanksgiving and Christmas weeks.

The forecasting results are exported into a CSV file.

## 📁 Project Files

```text
Walmart-Sales-Forecaster/
│
├── Walmart_Sales_Data_Analysis_Completed.ipynb
├── Walmart_Weekly_Sales_Forecaster.pdf
├── Walmart.csv
├── walmart_sales_forecast.csv
├── walmart_rf_model.joblib
└── README.md
```

*Note: The CSV forecast, trained model, and original dataset should be included in the repository if you choose to publish those files.*

## ▶️ How to Run the Project

1. Clone or download this GitHub repository.
2. Open Google Colab or Jupyter Notebook.
3. Upload the notebook and `Walmart.csv` dataset.
4. Update the dataset path if necessary.
5. Run all notebook cells in order.
6. View the analysis, visualizations, model comparison, and sales forecasts.

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

## ⚠️ Limitations

- The dataset covers approximately 2.7 years of historical sales.
- Future fuel prices, CPI, and unemployment are held at their latest known values.
- Future temperature is estimated using historical store-level averages.
- More historical data and additional time-based features may improve forecasting performance.

## 🚀 Future Improvements

- Add previous-week and previous-year sales features.
- Experiment with XGBoost and Prophet.
- Improve future economic-variable estimates.
- Build an interactive dashboard using Power BI.
- Develop a web application for sales forecasting.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Python programming.
- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Data visualization.
- Statistical analysis.
- Machine Learning.
- Model evaluation and comparison.
- Sales forecasting.
- Business insight generation.

## 📝 Conclusion

The Walmart Weekly Sales Forecaster demonstrates how Data Analytics and Machine Learning can help understand retail sales patterns and predict future store-level sales.

By comparing Linear Regression with Random Forest, the project identified Random Forest as the stronger predictive model on the time-based test dataset, achieving an R² score of approximately 0.88.

This project helped develop practical skills in Python, Data Analytics, Machine Learning, and business decision-making.

## 👨‍💻 Author

**B.Sc. Computer Science & Data Analytics Student**
---

⭐ If you find this project useful, please consider giving this repository a star!
