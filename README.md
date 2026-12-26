# E-Commerce Delivery & Customer Experience Analysis

An end-to-end data analytics project exploring e-commerce delivery performance, customer satisfaction, and product trends using the **Olist Brazilian E-Commerce Public Dataset**.

The project combines Python, SQL, and Power BI to transform raw e-commerce data into meaningful insights and interactive business intelligence dashboards.

---

## Project Overview

The objective of this project is to evaluate e-commerce operational performance, investigate delivery delays, and understand how delivery experiences relate to customer satisfaction.

The analysis focuses on:
- Measuring delivery performance and identifying late deliveries.
- Evaluating the relationship between delivery timeliness and customer review scores.
- Exploring regional and product-category performance.
- Presenting key findings through an interactive Power BI dashboard.

## Key Findings

| Metric | Result |
|---|---:|
| Orders Analyzed | 96,470 |
| On-Time Delivery Rate | 91.89% |
| Late Delivery Rate | 8.11% |
| Late Orders | 7,826 |
| Average Delay (Late Orders) | 9.55 days |

### Delivery Performance & Customer Satisfaction

A comparison of customer review scores revealed a notable difference between on-time and late deliveries.

| Delivery Status | Average Review Score |
|---|---:|
| On-Time / Early | 4.29 / 5 |
| Late | 2.57 / 5 |

Late deliveries were associated with substantially lower customer review scores, highlighting the importance of delivery reliability in the overall customer experience.

### Additional Insights

- **Regional Performance:** Alagoas (AL) recorded the highest state-level late-delivery rate at 23.93%.
- **Late Order Volume:** São Paulo (SP) had the highest number of late orders, with 2,387.
- **Product Categories:** Audio recorded the highest late-delivery rate at 12.93%.
- **Customer Reviews:** Office Furniture had the lowest average category review score at 3.49.
- **Monthly Trends:** April 2018 recorded an 18.62% late-delivery rate.
- **Payment Analysis:** Credit cards represented the largest payment type by payment value.

---

## Power BI Dashboard

The project includes a **three-page interactive Power BI dashboard**, featuring **12 KPIs and 34 DAX measures**.

### 1. Executive Overview
Provides a high-level summary of e-commerce performance, including:
- Total and delivered orders.
- Late delivery orders.
- On-time delivery rate.
- Monthly order trends.
- Order status distribution.
- Payment method distribution.

### 2. Delivery Performance
Explores delivery efficiency through:
- On-time and late delivery analysis.
- Delivery delay distribution.
- Regional delivery performance.
- Monthly delivery trends.
- Customer-state comparisons.

### 3. Customer Experience & Product Performance
Examines customer satisfaction and product trends through:
- Average review scores.
- Review score distribution.
- Customer satisfaction by delivery status.
- Product-category performance.
- Category-level delivery and review trends.

### Dashboard Preview

Add your original dashboard screenshots below:

| Executive Overview | Delivery Performance |
|---|---|
| `Dashboard_Screenshots/Executive_Overview.png` | `Dashboard_Screenshots/Delivery_Performance.png` |

| Customer Experience & Product Performance |
|---|
| `Dashboard_Screenshots/Customer_Experience.png` |

**Interactive Dashboard:** [Add your Power BI report link here]

---

## Tools & Technologies

| Category | Tools |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy, Matplotlib |
| Database | SQL, SQLite |
| Data Visualization | Microsoft Power BI |
| Data Transformation | Power Query |
| Data Modeling & Calculations | DAX |
| Development Environment | Jupyter Notebook |

---

## Project Structure

```text
olist-ecommerce-delivery-customer-experience/
│
├── README.md
│
├── PowerBI/
│   └── Olist_Analytics.pbix
│
├── Notebook/
│   └── Olist_Analysis.ipynb
│
├── Documentation/
│   └── Project_Documentation.pdf
│
└── Dashboard_Screenshots/
    ├── Executive_Overview.png
    ├── Delivery_Performance.png
    └── Customer_Experience.png
```

---

## Methodology

The project followed an end-to-end analytical workflow:

1. **Data Understanding:** Explored the Olist dataset and its relational structure.
2. **Data Preparation:** Processed and prepared the relevant datasets for analysis.
3. **Exploratory Data Analysis:** Investigated delivery patterns, customer reviews, regional trends, and product performance using Python.
4. **SQL Analysis:** Used SQL to query and analyze the prepared e-commerce data.
5. **Data Modeling:** Built a relational data model in Power BI.
6. **DAX Development:** Created measures and KPIs to evaluate operational and customer experience metrics.
7. **Dashboard Development:** Designed an interactive, three-page dashboard to communicate the findings.

---

## Dataset

**Olist Brazilian E-Commerce Public Dataset**

The dataset contains anonymized information about Brazilian e-commerce orders, customers, payments, products, sellers, and reviews.

Source: [Olist Brazilian E-Commerce Dataset – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

---

## Project Deliverables

- Interactive Power BI dashboard (`.pbix`).
- Python analysis notebook (`.ipynb`).
- Project documentation (`.pdf`).
- Dashboard screenshots.

---

## Author

**Manar Alharbi**

Computer Science Graduate | Data Analytics & Artificial Intelligence

- GitHub: [ManarCSAlharbi](https://github.com/ManarCSAlharbi)
- Portfolio: [Personal Portfolio](https://csstudentkaum.github.io/Manar-Alharbi-Portfolio/)

---

*This project was developed as a practical demonstration of data analytics, SQL querying, data visualization, and business insight generation.*
