![E-Commerce Analytics Dashboard Showcase](ecommerce-analytics-dashboard-showcase.png)


# E-Commerce Delivery & Customer Experience Analysis

**Project Documentation**

| Project Information | Details |
|---|---|
| Project Type | End-to-End Data Analytics |
| Dataset | Olist Brazilian E-Commerce Public Dataset |
| Programming | Python |
| Database | SQL / SQLite |
| Visualization | Microsoft Power BI |
| Analysis Environment | Jupyter Notebook |

---

## 1. Introduction

E-commerce businesses depend on efficient delivery operations and positive customer experiences. Delivery delays can negatively affect customer perceptions and satisfaction, making delivery performance an important area for analysis.

This project analyzes the Olist Brazilian E-Commerce Public Dataset to evaluate delivery performance, investigate late deliveries, and examine their relationship with customer satisfaction.

The project combines Python, SQL, and Power BI to transform raw e-commerce data into measurable insights and interactive visualizations.

## 2. Project Objectives

The main objectives are to:

- Evaluate overall delivery performance and measure on-time and late delivery rates.
- Investigate the relationship between delivery timeliness and customer review scores.
- Identify regional differences in delivery performance.
- Analyze product-category delivery trends and customer feedback.
- Explore order activity and payment methods.
- Present findings through an interactive Power BI dashboard.

## 3. Dataset Overview

The analysis uses the **Olist Brazilian E-Commerce Public Dataset**, which contains anonymized information about orders placed through the Olist marketplace in Brazil.

The dataset includes information about:

- Orders
- Customers
- Order items
- Payments
- Reviews
- Products
- Sellers
- Product category translations

The Power BI data model uses eight tables to support the analysis. Geolocation data was not included in the final model.

**Dataset Source:** [Olist Brazilian E-Commerce Public Dataset – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## 4. Tools & Technologies

| Technology | Application |
|---|---|
| Python | Data processing and exploratory analysis |
| Pandas | Data manipulation and preparation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| SQL | Analytical querying |
| SQLite | Database management |
| Power BI | Interactive dashboard development |
| Power Query | Data transformation |
| DAX | KPI and analytical measure development |
| Jupyter Notebook | Analysis environment |

## 5. Methodology

The project followed an end-to-end data analytics workflow.

### 5.1 Data Understanding

Explored the dataset structure, examined the available tables, and identified relationships between orders, customers, products, payments, and reviews.

### 5.2 Data Preparation

Prepared the relevant data for analysis and identified valid delivery records.

Delivery performance calculations were based on orders with valid actual and estimated delivery dates, resulting in **96,470 valid delivery records**.

### 5.3 Exploratory Data Analysis

Used Python to investigate:

- Order and delivery patterns.
- Delivery delays.
- Customer review distributions.
- Regional performance.
- Product-category trends.
- Payment methods.

### 5.4 SQL Analysis

Used SQL with SQLite to query and analyze the prepared e-commerce data. The analytical focus included delivery performance, customer satisfaction, regional trends, and product-category performance.

### 5.5 Data Modeling

Imported the relevant data into Power BI and developed a relational data model consisting of eight tables to support cross-table analysis.

### 5.6 DAX Development

Developed DAX measures to calculate performance indicators and support interactive analysis.

The final dashboard includes **34 DAX measures and 12 KPIs**.

### 5.7 Dashboard Development

Designed a three-page interactive Power BI dashboard to communicate the analytical results through KPI cards, charts, and interactive slicers.

## 6. Key Analytical Results

### 6.1 Delivery Performance

The analysis covered 96,470 valid delivery records.

| Metric | Result |
|---|---:|
| Valid Delivery Records | 96,470 |
| On-Time Orders | 88,644 |
| Late Orders | 7,826 |
| On-Time Delivery Rate | 91.89% |
| Late Delivery Rate | 8.11% |
| Average Delay Among Late Orders | 9.55 days |

The results show that 91.89% of analyzed orders were delivered on time or earlier, while 8.11% were delivered late.

### 6.2 Customer Satisfaction

Customer review scores were compared according to delivery timeliness.

| Delivery Status | Reviewed Orders | Average Review Score |
|---|---:|---:|
| On-Time / Early | 88,163 | 4.29 / 5 |
| Late | 7,661 | 2.57 / 5 |

The average review score for late deliveries was **1.72 points lower** than for on-time or early deliveries.

This indicates a notable association between delivery delays and lower customer satisfaction. However, the analysis identifies an association rather than establishing a causal relationship.

### 6.3 Regional Performance

Regional analysis revealed differences in delivery performance across Brazilian states.

- **Alagoas (AL):** Highest state-level late-delivery rate at 23.93%.
- **São Paulo (SP):** Highest late-order volume, with 2,387 orders.

These findings highlight the importance of examining both late-delivery rates and order volumes when evaluating regional performance.

### 6.4 Product Category Performance

Product-category analysis identified differences in delivery and customer review outcomes.

- **Audio:** Highest late-delivery rate at 12.93%.
- **Office Furniture:** Lowest average category review score at 3.49.

### 6.5 Monthly Delivery Trends

April 2018 recorded a late-delivery rate of **18.62%**, representing a notable period for further operational investigation.

### 6.6 Payment Analysis

Payment analysis examined payment methods and their contribution to total payment value. Credit cards represented the largest payment type by payment value.

## 7. Power BI Dashboard

The final Power BI report consists of three interactive pages, supported by 12 KPIs and 34 DAX measures.

### 7.1 Executive Overview

Provides a high-level summary of e-commerce performance.

Key visualizations include:

- Total Orders
- Delivered Orders
- Late Delivery Orders
- On-Time Delivery Rate
- Monthly Orders Trend
- Order Status Distribution
- Payment Methods Distribution

### 7.2 Delivery Performance

Focuses on delivery efficiency and operational performance.

Key analytical areas include:

- On-time and late delivery performance.
- Delivery delay distribution.
- Regional delivery performance.
- Monthly delivery trends.
- Customer-state comparisons.

### 7.3 Customer Experience & Product Performance

Examines customer satisfaction and product-category trends.

Key analytical areas include:

- Average review scores.
- Review score distribution.
- Customer satisfaction by delivery status.
- Product-category performance.
- Category-level delivery and review trends.

### Interactive Features

The report includes slicers for:

- Order Purchase Date
- Order Status
- Customer State
- Product Category
- Review Score

These filters allow users to explore performance across different periods, regions, product categories, and review segments.

**Interactive Dashboard:** [View Power BI Report](https://app.powerbi.com/links/u3tyoTJcLO?ctid=2d3194e3-1654-46bd-bae2-ad37ba11b0ae&pbi_source=linkShare&bookmarkGuid=96085904-5710-4e29-bfee-cdb1053e5f68)

## 8. Recommendations

Based on the analytical findings, the following areas are recommended for further investigation:

1. **Delivery Reliability:** Investigate operational factors contributing to late deliveries and identify opportunities to improve delivery efficiency.
2. **Regional Performance:** Examine states with high late-delivery rates, particularly Alagoas.
3. **High-Volume Regions:** Investigate the factors contributing to the high number of late orders in São Paulo.
4. **Product Categories:** Review delivery performance in categories such as Audio and customer feedback for Office Furniture.
5. **Customer Experience:** Monitor customer review scores alongside delivery performance to identify opportunities for service improvement.

These recommendations are based on observed patterns and should be treated as areas for further investigation.

## 9. Conclusion

This project demonstrates the application of data analytics to evaluate e-commerce delivery operations and customer experience.

By combining Python, SQL, and Power BI, the analysis transformed raw marketplace data into measurable performance indicators and meaningful business insights.

The findings highlighted differences in delivery performance across regions and product categories, as well as a notable association between late deliveries and lower customer review scores.

The resulting interactive dashboard provides a structured view of these findings and enables further exploration of e-commerce operational performance.

---

## Author

**Manar Alharbi**

Computer Science Graduate | Data Analytics & Artificial Intelligence

- GitHub: [ManarCSAlharbi](https://github.com/ManarCSAlharbi)
- Portfolio: [Personal Portfolio](https://csstudentkaum.github.io/Manar-Alharbi-Portfolio/)

**Project:** E-Commerce Delivery & Customer Experience Analysis  
**Dataset:** Olist Brazilian E-Commerce Public Dataset

Computer Science Graduate | Data Analytics & Artificial Intelligence

- [GitHub](https://github.com/ManarCSAlharbi)
- [Portfolio](https://csstudentkaum.github.io/Manar-Alharbi-Portfolio/)
