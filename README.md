# Retail-Customer-Analytics-Churn-Prediction

## 📌 Project Overview

Retail Customer Churn & Revenue Analyticsis an end-to-end data analytics, machine learning, and business intelligence pipeline engineered to diagnose customer behavior, mitigate churn risk, and extract revenue insights for retail operations[span_0](start_span)[span_0](end_span).

The pipeline moves from raw transactional records to executive-level reporting through a structured six-stage architecture[span_1](start_span)[span_1](end_span):

*Automated Data Engineering & Storage: Simulates realistic retail transactional workflows and customer demographics, organizing them into a normalized SQLite relational database (`retail.db`)[span_2](start_span)[span_2](end_span).


* Analytical SQL Engine:** Implements advanced SQL queries to address vital commercial inquiries—measuring customer lifetime value (CLV), repurchase cadence, retention rates, and category-level contribution[span_3](start_span)[span_3](end_span).
* Exploratory Data Analysis (EDA) & RFM Segmentation:** Evaluates revenue distribution, order patterns, and customer purchase recency[span_4](start_span)[span_4](end_span). Automatically segments users into behavioral tiers using Recency, Frequency, and Monetary (RFM) modeling[span_5](start_span)[span_5](end_span).
* Predictive Machine Learning:** Prepares model-ready feature sets and trains a churn classification model[span_6](start_span)[span_6](end_span). It outputs probability churn scores per customer along with feature importance rankings and comprehensive model evaluation metrics[span_7](start_span)[span_7](end_span).
* Data Warehousing & BI Exports:** Generates star-schema dimensional exports (`dim_customers`, `fact_transactions`, `monthly_revenue_summary`, `customer_churn_scores`) designed for downstream enterprise analytics[span_8](start_span)[span_8](end_span).
* Interactive Dashboard:** Embeds the resulting KPIs, segment distributions, and churn predictions into an interactive, browser-ready BI dashboard (`dashboard/index.html`)[span_9](start_span)[span_9](end_span).
