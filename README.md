# Hi, I'm Jander Baranda

**Data Scientist | Agentic AI & End-to-End ML Systems**

I build production-ready machine learning models, scalable data pipelines, and decision-grade analytics—leveraging **agentic coding workflows** to ship faster from raw data to deployed applications.

---

## Agentic AI & Automation

### [Automated Corporate Researcher — DEF 14A Compensation Analyzer](https://github.com/asterisktole01/automated-corporate-researcher)
#### Focus: Structured LLM Extraction, Verification Engineering & Financial Automation
- Built a hybrid deterministic + LLM pipeline that ingests public **SEC EDGAR `DEF 14A` / `DEF 14A/A`** proxy statements (by ticker, SSRF-safe SEC URL, or HTML upload), normalizes complex HTML Summary Compensation Tables, links footnotes, and extracts executive pay via strict **Pydantic v2** schemas (**Google Gemini** primary with automatic **OpenAI** failover).
- Eliminated blind LLM trust with a pure-Python `Decimal` verification engine enforcing horizontal row-sum invariants, cross-table **iXBRL Pay-vs-Performance** reconciliation, unit-scaling sanity checks, and `VERIFIED` / `NEEDS_REVIEW` / `FAILED` confidence routing — backed by **59 offline tests** and an evaluation harness.
- **Impact:** Automates repetitive proxy-season data collection and verification via a deployed **FastAPI + Streamlit** web/mobile app (**Render + Docker + Supabase PostgreSQL** shared caching) that exports a formula-driven, audit-ready 4-tab **Excel workbook (`.xlsx`)**.
- **Stack:** Python 3.13, FastAPI, Streamlit, Pydantic v2, Google Gemini API, OpenAI API, BeautifulSoup/lxml, SQLModel (SQLite / Supabase PostgreSQL), openpyxl, Docker, Render

![Automated Corporate Researcher DEF 14A Analyzer](/media/analyzed_def14a.png)
*DEF 14A compensation extraction, verification flags, and audit-ready Excel export interface*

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

### [Home Credit Risk Scorecard](https://github.com/asterisktole01/home-credit-risk-scorecard)
#### Focus: Credit Risk Modeling & Explainable Scoring
- End-to-end credit default scorecard across **307,000+ loan applications** and 7 auxiliary credit/payment history tables, comparing a **Monotonic WoE Logistic Scorecard** against a **Calibrated LightGBM** challenger.
- Bronze → Silver → Gold pipeline with explicit `"No history"` handling for thin-file applicants, PDO credit score scaling (600 base / 20 PDO), and post-hoc fairness auditing (`AIR ≥ 0.80`).
- **Impact:** Delivers transparent, auditable credit scores, risk tiers (*Auto-approve / Refer / Decline*), and top reason codes through a containerized web app.
- **Stack:** Python, DuckDB, Parquet, Scikit-Learn, LightGBM, MLflow, FastAPI, Gradio, Docker
- **Artifact:** [View Master Pipeline Notebook](https://github.com/asterisktole01/home-credit-risk-scorecard/blob/main/notebooks/master_pipeline.ipynb)

![Credit Risk App](/media/credit_risk_web_tab1.png)
*Credit risk web application with uploaded application file*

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

### [Retail Sales & Customer Segmentation Case Study](https://github.com/asterisktole01/Customer-Segmentation-Retail-Case-Study)
#### Focus: Analytical Engineering, RFM Segmentation & BI Reporting
- Engineered a Databricks Medallion (Bronze → Silver → Gold) pipeline across **250K+ retail baskets** and **2,500 households** (*dunnhumby: The Complete Journey*) with reconciled DAX KPIs.
- Designed a **4-page interactive Power BI executive dashboard** (Figma-prototyped UI) covering Executive Overview, RFM Retention & Win-Back, Store Fairness & Category Mix, and Promotion & Coupon ROI.
- **Stack:** Databricks, SQL, Power BI (DAX, Star Schema), Figma

![Executive Overview Dashboard](/media/bi-overview.png)
*Page 1 — Executive Overview: Matched YoY revenue (+6.5%), Price Realization (84.21%), and Store/Department exception tracking*

![Customers & RFM Action Center](/media/bi-customers.png)
*Page 2 — Customers & RFM Action Center: Segment retention, recency, demographic basket lift, and At-Risk win-back target list*

![Sales, Store Fairness & Category Mix](/media/bi-sales.png)
*Page 3 — Sales, Store Fairness & Category Mix: Department-to-commodity drilldown, store performance quadrant, and hourly traffic*

![Promotions & Discount ROI](/media/promotions.png)
*Page 4 — Promotions & Discount ROI: Coupon vs. no-coupon line lift, retail vs. manufacturer discount erosion, and commodity sensitivity matrix*
