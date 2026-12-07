# Hi, I'm Jander Baranda

**Full Stack Data Analyst**

I build end-to-end data pipelines and machine learning models that turn raw data into actionable business insights.

---

## Featured Projects

### [Luzon Grid Electricity Demand Forecasting](https://github.com/asterisktole01/luzon-grid-electricity-forecast)
#### Category: End-to-End MLOps & Forecasting
* Leak-free forecasting pipeline across 113,952+ hourly records (2013–2025) combining NGCP load, 6-city Open-Meteo weather, and Philippine holiday data.
* Built a FastAPI REST service and interactive Gradio monitoring dashboard with live IEMOP RTD CSV ingestion, P10/P50/P90 uncertainty bounds, and rolling accuracy tracking.
* **Impact:** Achieved 2.15% MAPE (65.5% error reduction vs. baseline), and used as a model to Luzon Electricity Demand Predictor App 
Stack: Python, scikit-learn, MLflow, FastAPI, Gradio, SQLite, Docker

![14 Day Forecast Performance](/media/clean_14_day_forecast.png)
*Model's day-ahead predictions compared against actual demand over the last two weeks of 2025*

![Electricity Predictor App](/media/electricity_demand_predictor_app.png)
*Luzon Electricity demand forecast application using IEMOP Regional Dataset CSV*


### [Retail Sales Analysis](https://github.com/asterisktole01/Customer-Segmentation-Retail-Case-Study)
#### Category: Analytical Engineering
* Analyzed 1M+ transactions to uncover seasonality trends and top-performing products.
* Built an interactive Power BI dashboard tracking revenue, basket size, and regional KPIs.
* **Impact:** Identified a 12% stockout reduction opportunity through demand pattern analysis.
**Stack:** Databricks, Power BI

![Overview Dashboard](/media/dashboard_overview.png)
*Overview Dashboard*


### [Telco Customer Churn Prediction](https://github.com/asterisktole01/Predictive-Customer-Churn) 
#### Category: Data Science, Machine Learning

* Built an XGBoost model (AUC-ROC 0.87) to predict churn on a dataset of 7K+ customers.
* Engineered features that pinpointed top churn drivers (contract type, tenure) to inform retention strategies.
* **Impact:** Recommendations projected to cut churn by 15%.
**Stack:** Python, Jupyter Notebook, MLflow, Docker, Gradio  

[Telco Churn Notebook](https://github.com/asterisktole01/Predictive-Customer-Churn/blob/main/notebook/Predictive%20Customer%20Churn%20Classifier.ipynb)


### [Philippine Foreclosure Affordability Analysis](https://github.com/asterisktole01/azure_housing_analytics)
#### Category: Data Engineering, Data Analytics
* Built an end-to-end Azure ETL pipeline (ADF, Databricks, ADLS Gen2) using a Medallion architecture to evaluate regional mortgage risk.
* Developed a custom Python scraper to extract 30K+ bank foreclosure listings and modeled a 35% Debt-to-Income (DTI) affordability cap.
* **Impact:** Revealed severe affordability gaps in Metro Manila (57–78% over standard DTI caps) compared to emerging markets like Rizal and Cavite, highlighting property price tiers—not just regional income—as the primary driver of foreclosure
**Stack:** Azure Data Factory, Azure Databricks, PowerBI

![Foreclosure Dashboard](media/preview_foreclosuer.png)
*Foreclosure Properties Dashboard Preview*


