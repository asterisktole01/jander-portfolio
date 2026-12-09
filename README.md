# Hi, I'm Jander Baranda

**Data Scientist | Agentic AI & End-to-End ML Systems**

I build production-ready machine learning models, scalable data pipelines, and decision-grade analytics—leveraging **agentic coding workflows** to ship faster from raw data to deployed applications.

---

## Data Science & Machine Learning

### [Luzon Grid Electricity Demand Forecasting](https://github.com/asterisktole01/luzon-grid-electricity-forecast)
#### Focus: Time-Series Forecasting & MLOps
- Engineered a leak-free forecasting pipeline across 113,952+ hourly records (2013–2025) combining NGCP load, 6-city Open-Meteo weather, and Philippine holiday data.
- Deployed a FastAPI REST service and interactive Gradio monitoring dashboard featuring live IEMOP RTD CSV ingestion, P10/P50/P90 uncertainty bounds, and rolling accuracy tracking.
- **Impact:** Achieved **2.15% MAPE** (65.5% error reduction vs. baseline), powering the Luzon Electricity Demand Predictor App.
- **Stack:** Python, scikit-learn, MLflow, FastAPI, Gradio, SQLite, Docker

![14 Day Forecast Performance](/media/clean_14_day_forecast.png)
*Model's day-ahead predictions compared against actual demand over the last two weeks of 2025*

![Electricity Predictor App](/media/electricity_demand_predictor_app.png)
*Luzon Electricity demand forecast application using IEMOP Regional Dataset CSV*

---

### [Telco Customer Churn Prediction](https://github.com/asterisktole01/Predictive-Customer-Churn)
#### Focus: Classification & Retention Modeling
- Built an XGBoost classifier (**AUC-ROC 0.87**) to predict customer churn across 7,000+ telecom subscribers.
- Engineered behavioral and tenure features that isolated primary churn drivers (contract type, tenure) to guide targeted retention campaigns.
- **Impact:** Actionable retention recommendations projected to reduce churn by **15%**.
- **Stack:** Python, XGBoost, Jupyter Notebook, MLflow, Docker, Gradio  
- **Artifact:** [View Telco Churn Notebook](https://github.com/asterisktole01/Predictive-Customer-Churn/blob/main/notebook/Predictive%20Customer%20Churn%20Classifier.ipynb)

---

## Data Engineering

### [Philippine Foreclosure Affordability Pipeline](https://github.com/asterisktole01/azure_housing_analytics)
#### Focus: Cloud ETL & Medallion Architecture
- Architected an end-to-end Azure ETL pipeline (Azure Data Factory, Databricks, ADLS Gen2) using a Medallion architecture to process regional housing and mortgage risk data.
- Built a custom Python web scraper to ingest 30,000+ bank foreclosure listings and modeled a 35% Debt-to-Income (DTI) affordability threshold across regions.
- **Impact:** Exposed severe affordability gaps in Metro Manila (57–78% above standard DTI caps) compared to emerging markets like Rizal and Cavite, proving property price tiers—not just regional income—drive foreclosure risk.
- **Stack:** Azure Data Factory, Azure Databricks, ADLS Gen2, Python, Power BI

![Foreclosure Dashboard](/media/preview_foreclosuer.png)
*Foreclosure Properties Dashboard Preview*

---

## Analytics & Business Intelligence

### [Retail Sales & Inventory Case Study](https://github.com/asterisktole01/Customer-Segmentation-Retail-Case-Study)
#### Focus: Analytical Engineering & BI Reporting
- Analyzed 1M+ retail transactions in Databricks to uncover seasonal demand patterns, customer segments, and top-performing SKUs.
- Designed an interactive Power BI dashboard tracking revenue, average basket size, and regional KPIs for business stakeholders.
- **Impact:** Identified a **12% stockout reduction opportunity** through demand pattern analysis.
- **Stack:** Databricks, SQL, Power BI

![Overview Dashboard](/media/dashboard_overview.png)
*Overview Dashboard*
