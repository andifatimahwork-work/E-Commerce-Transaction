# E-Commerce Sales Analysis and Forecasting

Portfolio project for analyzing 2019 e-commerce sales performance and forecasting January 2020 transaction volume. The notebook combines business analysis, feature engineering, product and city insights, peak-hour analysis, and time series forecasting using ETS and ARIMA.

## Project Overview

This project answers several business questions from e-commerce transaction data:

- How much revenue, order volume, and item sales were generated in 2019?
- Which products contributed the most revenue?
- Which cities produced the highest orders, revenue, and average order value?
- At what hours do transactions peak?
- Which forecasting model is better for predicting January 2020 order and visitor trends?

## Notebook

Main analysis:

[`notebooks/ecommerce_sales_forecasting.ipynb`](notebooks/ecommerce_sales_forecasting.ipynb)

The notebook covers:

- Data preparation and monthly sales data consolidation
- Revenue, order, item sold, average quantity, and average spending analysis
- Daily, weekly, and monthly GMV aggregation
- Top product analysis and bundling recommendations
- City-level order, revenue, and average spending analysis
- Rush hour transaction analysis
- Stationarity testing with ADF
- Time series forecasting with ETS and ARIMA
- Model comparison using MAPE
- Business recommendations for marketing and operations

## Dataset

The notebook expects 12 monthly CSV files in the `data/` folder:

```text
data/sales_data_january_2019.csv
data/sales_data_february_2019.csv
data/sales_data_march_2019.csv
data/sales_data_april_2019.csv
data/sales_data_may_2019.csv
data/sales_data_june_2019.csv
data/sales_data_july_2019.csv
data/sales_data_august_2019.csv
data/sales_data_september_2019.csv
data/sales_data_october_2019.csv
data/sales_data_november_2019.csv
data/sales_data_december_2019.csv
```

The dataset is not included in this repository. Add the CSV files to `data/` before running the notebook.

## Key Findings

2019 business metrics:

- Total revenue: **34,465,537.94**
- Total orders: **178,437**
- Total items sold: **208,812**
- Average items per transaction: **1.17**
- Average spending per transaction: **193.15**

Product and city insights:

- Top revenue products in the last 3 months include MacBook Pro Laptop, iPhone, ThinkPad Laptop, Google Phone, and 27in 4K Gaming Monitor.
- Product bundling opportunities include phone products with USB-C charging cables or wired headphones.
- San Francisco has the highest total orders and revenue.
- Atlanta has the highest average order value, indicating strong transaction quality.

Rush hour insights:

- Daytime peak: **11:00-12:00**
- Nighttime peak: **19:00-20:00**
- Lowest order activity: **03:00-04:00**

## Forecasting Results

The project compares ETS and ARIMA for forecasting total orders and visitors.

| Model | Target | MAPE |
| --- | --- | ---: |
| ETS | Total Order | 25.49% |
| ETS | Visitor | 25.67% |
| ARIMA | Total Order | 27.30% |
| ARIMA | Visitor | 27.43% |

Based on MAPE, **ETS performs better** than ARIMA for both total order and visitor forecasting.

## Business Recommendations

- Increase sales campaigns in cities with high average spending per transaction.
- Focus stock availability on top-performing products such as MacBook Pro, iPhone, ThinkPad Laptop, and Google Phone.
- Use product bundling for complementary products, especially phone accessories.
- Prepare marketing and customer support coverage around transaction peak hours.
- Use ETS as the preferred forecasting baseline for January 2020 planning.

## How To Run

1. Clone the repository.
2. Add the 12 monthly CSV files to the `data/` folder.
3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Open the notebook:

```bash
jupyter notebook notebooks/ecommerce_sales_forecasting.ipynb
```

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Statsmodels
- Joblib
- Jupyter Notebook
