# E-Commerce Delivery & Customer Experience Analysis

An end-to-end e-commerce analytics project using the **Olist Brazilian E-Commerce Public Dataset** to evaluate delivery performance, investigate customer satisfaction, and uncover operational and product-related insights through Python, SQL, and Power BI.

## Project Overview

This project analyzes e-commerce order data to understand delivery efficiency and its relationship with customer experience. It combines data processing, SQL-based analysis, and interactive Power BI dashboards to transform raw data into meaningful business insights.

The analysis focuses on:
- Evaluating overall delivery performance and identifying late deliveries.
- Investigating the relationship between delivery experience and customer satisfaction.
- Identifying regional differences in delivery performance.
- Analyzing product category trends and customer reviews.
- Communicating findings through interactive dashboards and data storytelling.

## Key Findings

The analysis covered **96,470 orders** with valid delivery records and identified the following findings:

| Metric | Result |
|---|---:|
| Total Analyzed Orders | 96,470 |
| On-Time Orders | 88,644 |
| Late Orders | 7,826 |
| On-Time Delivery Rate | 91.89% |
| Late Delivery Rate | 8.11% |
| Average Delay (Late Orders) | 9.55 days |

### Customer Satisfaction

A notable difference was observed in average customer review scores:

- On-time deliveries: **4.29 / 5**
- Late deliveries: **2.57 / 5**

This indicates an association between late delivery experiences and lower customer satisfaction.

### Additional Insights

- Alagoas (AL) recorded the highest state-level late-delivery rate at **23.93%**.
- São Paulo (SP) had the highest number of late orders, with **2,387 orders**.
- The Audio product category recorded the highest late-delivery rate at **12.93%**.
- April 2018 recorded a late-delivery rate of **18.62%**.

## Dashboard

The interactive Power BI report consists of three pages:

### 1. Executive Overview
Provides a high-level overview of e-commerce operations, including order volume, delivery performance, order status, and payment distribution.

### 2. Delivery Performance
Examines delivery efficiency through delivery trends, delays, regional performance, and related operational metrics.

### 3. Customer Experience & Product Performance
Explores customer review patterns, product category performance, and the relationship between delivery experience and customer satisfaction.

**Dashboard Features:**
- 3 interactive report pages
- 12 KPIs
- 34 DAX measures
- Interactive slicers and filters
- Data storytelling and visual analysis

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data processing and exploratory analysis |
| Pandas & NumPy | Data manipulation and preparation |
| SQL | Data querying and analytical analysis |
| SQLite | Database management |
| Power BI | Interactive dashboards and visualization |
| Power Query | Data transformation |
| DAX | KPI calculations and analytical measures |

## Project Structure

```text
olist-ecommerce-delivery-customer-experience/
│
├── README.md
├── PowerBI/
│   └── Olist_Analytics.pbix
├── SQL/
│   └── analysis_queries.sql
├── Python/
│   └── data_analysis.ipynb
├── Dashboard_Screenshots/
│   ├── executive_overview.png
│   ├── delivery_performance.png
│   └── customer_experience.png
└── Data/
    └── README.md
```

## Dataset

**Source:** Olist Brazilian E-Commerce Public Dataset — Kaggle.

The dataset contains anonymized e-commerce information, including orders, customers, products, sellers, payments, and customer reviews.

The analysis uses multiple related tables to examine delivery operations and customer experience.

## Methodology

1. **Data Preparation:** Loaded, cleaned, and prepared the dataset using Python and Power Query.
2. **Data Modeling:** Organized related datasets to support integrated analysis.
3. **SQL Analysis:** Used SQL queries to investigate delivery performance, regional trends, and customer reviews.
4. **DAX Development:** Created measures and KPIs for interactive reporting.
5. **Data Visualization:** Developed a three-page Power BI dashboard to communicate findings and support data-driven insights.

## Project Deliverables

- Python-based data analysis.
- SQL analytical queries.
- Power BI dashboard (`.pbix`).
- Interactive dashboard published through Power BI Service.
- Dashboard screenshots and documented findings.

## Author

**Manar Alharbi**

Computer Science Graduate | Artificial Intelligence

- GitHub: [ManarCSAlharbi](https://github.com/ManarCSAlharbi)
- Portfolio: [Personal Portfolio](https://csstudentkaum.github.io/Manar-Alharbi-Portfolio/)

---

*This project was developed for data analytics and business insight exploration using a publicly available e-commerce dataset.*
