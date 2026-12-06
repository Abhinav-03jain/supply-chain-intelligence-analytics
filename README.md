# Supply Chain Intelligence & Performance Analytics

An interactive Tableau project focused on analyzing supply chain operations, sales performance, profitability, and delivery efficiency using the DataCo Supply Chain dataset.

## Project Overview

The goal of this project is to transform raw supply chain data into meaningful business insights through interactive dashboards. The analysis focuses on understanding business performance, identifying delivery risks, evaluating shipping efficiency, and examining product and customer profitability.

## Tools & Technologies

- **Tableau:** Data visualization, calculated fields, interactive dashboards, and business analysis
- **Microsoft Excel:** Data cleaning and preparation

## Dataset Overview

- **Dataset:** DataCo Supply Chain Dataset
- **Records:** 180,519
- **Fields:** 53
- **Unique Orders:** 65,752
- **Business Areas:** Sales, products, customers, shipping, delivery, and profitability

The dataset contains order-level and order-item-level information, including sales, profit, discounts, shipping modes, delivery performance, markets, regions, and customer segments.

## Project Dashboards

### 1. Executive Overview

Provides a high-level view of overall business performance.

**Key KPIs:**
- Total Sales: $36.78M
- Total Profit: $3.97M
- Total Orders: 65,752
- Average Order Value: $559.40
- Profit Margin

**Analysis:**
- Monthly sales and profit trends
- Sales performance by product category
- Delivery status distribution
- Sales contribution by market
- Sales performance by region

### 2. Supply Chain & Delivery Performance Analysis

Focuses on shipping efficiency and delivery performance.

**Key KPIs:**
- Late Delivery Risk: 54.83%
- Average Actual Shipping Days: 3.50
- Average Scheduled Shipping Days: 2.93
- Average Shipping Delay: 0.57 days

**Analysis:**
- Late-delivery risk across markets
- Actual versus scheduled shipping days by shipping mode
- Late-delivery risk by customer segment
- Shipping delay across regions
- Late-delivery risk across shipping modes

**Key Observation:**

Second Class shipping showed the largest average difference between actual and scheduled shipping days, approximately 1.99 days.

*Note: Late Delivery Risk is based on the dataset's Late_delivery_risk indicator. It represents orders flagged for delivery risk and should not be interpreted as the percentage of orders confirmed to have arrived late.*

### 3. Profitability & Business Insights

Examines where the business generates profit and where potential profit leakage exists.

**Analysis:**
- Profit by product category
- Relationship between discount rates and profit per order item
- Top 10 loss-making products
- Profit margin by customer segment

**Business Questions:**
- Which product categories contribute the most profit?
- How are discount rates associated with item profitability?
- Which products have the lowest profit?
- Which customer segments generate stronger profit margins?

## Key Business Metrics

| Metric | Value |
|---|---:|
| Total Sales | $36.78M |
| Total Profit | $3.97M |
| Total Orders | 65,752 |
| Average Order Value | $559.40 |
| Profit Margin | Approximately 10.79% |
| Late Delivery Risk | 54.83% |

## Interactive Features

The dashboards include filters to explore business performance across relevant dimensions, such as:

- Order Date
- Market
- Region
- Product Category
- Shipping Mode
- Customer Segment
- Delivery Status

Filters are configured to interact with relevant dashboard worksheets.

## Analytical Approach

1. **Data Preparation:** Cleaned and prepared the dataset for analysis.
2. **Data Understanding:** Reviewed data structure, field types, and order-level versus order-item-level records.
3. **Calculated Fields:** Created business metrics for sales, profit, order counts, profit margins, shipping delays, and delivery risk.
4. **Data Visualization:** Developed interactive Tableau worksheets and dashboards.
5. **Business Analysis:** Used visual findings to identify performance patterns and areas requiring further investigation.

## Repository Contents

- `Supply_Chain_Analytics.twbx` – Tableau packaged workbook containing the project dashboards and supporting data.

## Skills Demonstrated

- Tableau Desktop
- Data Cleaning and Preparation
- Data Visualization
- Calculated Fields
- KPI Development
- Dashboard Design
- Trend Analysis
- Profitability Analysis
- Supply Chain Analytics
- Business Insights

## Project Outcome

Developed a three-dashboard Tableau analytics solution covering executive performance monitoring, supply chain and delivery performance, and profitability analysis.

The project demonstrates how interactive business intelligence dashboards can help stakeholders monitor key metrics, investigate operational patterns, and identify areas for further business improvement.
