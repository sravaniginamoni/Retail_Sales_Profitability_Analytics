# Retail_Sales_Profitability_Analytics
Interactive Power BI dashboard for retail sales, profitability, customer behavior and regional performance analysis.

# Retail Sales & Profitability Analytics | Power BI

## Project Overview

An end-to-end business intelligence project focused on evaluating retail sales performance, identifying profitability gaps, understanding customer purchasing behavior, and uncovering opportunities for sustainable business growth.

The project analyzes 9,904 retail transaction records and transforms raw data into actionable business insights through interactive Power BI dashboards.

## Business Problem

High sales revenue does not always translate into strong profitability. Excessive discounting, inefficient pricing strategies, underperforming products, and regional disparities can significantly impact business margins.

This project aims to identify the underlying drivers of profitability and support data-driven business decisions.

## Business Objectives

- Identify loss-generating products and categories.
- Evaluate the impact of discounting on profitability.
- Analyze customer segment performance and purchasing behavior.
- Compare regional revenue and profit margin efficiency.
- Identify opportunities for revenue optimization and cost reduction.
- Deliver actionable recommendations to improve business performance.

## Tools & Technologies

| Technology | Application |
|------------|-------------|
| Power BI | Interactive dashboards and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Analytical measures and KPI calculations |
| Data Modeling | Data organization and analytical relationships |
| Business Analytics | Performance evaluation and decision support |

## Dataset Description

- **Source:** Superstore Retail Dataset
- **Dataset Size:** 9,904 records
- **Domain:** Retail Analytics
- **Granularity:** Order line-item level

### Key Attributes

| Attribute | Description |
|-----------|-------------|
| Order ID | Order identifier |
| Customer ID | Customer identifier |
| Order Date | Transaction date |
| Sales | Revenue generated |
| Profit | Profit or loss per transaction |
| Discount | Discount applied |
| Quantity | Number of units purchased |
| Category | Product classification |
| Sub-Category | Detailed product classification |
| Segment | Customer segment |
| Region | Geographic sales region |

## Project Workflow

### 1. Data Understanding and Preparation

- Examined dataset structure and transactional granularity.
- Evaluated data quality and repeated order identifiers.
- Preserved legitimate transactional line items.
- Prepared and transformed data using Power Query.

### 2. Data Modeling and KPI Development

Developed DAX measures to evaluate key business performance indicators:

- Total Sales
- Net Profit
- Profit Margin Percentage
- Total Loss
- Year-over-Year Growth
- Loss Contribution Percentage
- Customer Purchase Frequency
- Regional Profitability

### 3. Exploratory Data Analysis

- Analyzed sales and profitability across product categories.
- Evaluated the relationship between discounts and profit margins.
- Identified high-revenue but low-profit products.
- Compared customer segment and regional performance.
- Investigated customer purchasing patterns.

### 4. Dashboard Development

Designed interactive Power BI dashboards to communicate business performance, profitability risks, and potential growth opportunities.

## Dashboard Overview

### 1. Executive Performance Overview

Provides a consolidated view of overall business performance for management and decision-makers.

**Key Features:**

- Revenue and profitability KPIs
- Year-over-year growth analysis
- Historical sales trends
- Regional revenue comparison
- Top loss-generating products
- Executive-level business insights

<!-- Insert Executive Overview dashboard screenshot -->

### 2. Product & Discount Analytics

Investigates product-level profitability and the financial impact of discounting strategies.

**Key Features:**

- Discount threshold analysis
- Category and sub-category profitability
- Top loss-making products
- Product-level loss contribution
- Pricing and profit margin assessment

<!-- Insert Product & Discount dashboard screenshot -->

### 3. Customer & Regional Analytics

Evaluates customer purchasing behavior and geographic business performance.

**Key Features:**

- Customer segment revenue and profitability
- Regional sales and margin comparison
- Customer base distribution
- Purchase frequency analysis
- Regional discount effectiveness

<!-- Insert Customer & Regional dashboard screenshot -->

### 4. Interactive Tooltip Dashboard

Provides contextual insights through dynamic hover interactions.

**Key Features:**

- Region-specific loss contribution
- Category-level profit breakdown
- Discount performance diagnostics
- Contextual profitability insights

<!-- Insert Tooltip dashboard screenshot -->

## Key Business Insights

### Profitability and Discount Analysis

- Profitability declines significantly when discounts exceed 20%.
- High-discount transactions contribute substantially to overall business losses.
- A small group of products accounts for approximately 30% of total losses.

### Product and Category Performance

- Technology emerges as the strongest profit-generating category.
- Furniture contributes approximately 39% of total losses despite generating substantial revenue.
- Aggressive discounting combined with weak product margins creates significant profitability risks.

### Customer Segment Performance

- The Consumer segment generates the highest revenue and net profit, supported by its larger customer base.
- Corporate and Home Office segments demonstrate stronger margin efficiency.
- Relatively stable purchase frequency across segments suggests that customer acquisition may be an important growth opportunity.

### Regional Performance

- The West region leads in revenue and net profit but experiences margin pressure from discount-intensive product categories.
- The East region demonstrates strong profitability efficiency.
- The Central region experiences discount-driven margin challenges.
- The South region presents opportunities for improved customer engagement and sales growth.

## Strategic Business Recommendations

| Business Challenge | Recommended Action |
|-------------------|--------------------|
| Excessive discounting | Review discount policies beyond the 20% threshold |
| Furniture category losses | Optimize pricing and promotional strategies |
| Loss-generating products | Evaluate product-level margins and commercial viability |
| Regional margin disparities | Investigate successful practices in high-margin regions |
| Lower customer engagement | Develop targeted customer acquisition and retention initiatives |
| Profitability leakage | Monitor profit margins alongside revenue growth |

## Data Quality and Analytical Integrity

Understanding data granularity is essential for accurate business analysis.

Multiple records sharing the same Order ID do not necessarily represent duplicate transactions, as a single order can contain multiple product line items.

Removing repeated Order IDs without understanding the transactional structure can distort sales, profit, and quantity calculations.

Preserving the original transactional grain ensures accurate KPI calculations and reliable analytical conclusions.

## Skills Demonstrated

- Data Cleaning and Transformation
- Exploratory Data Analysis
- Business Intelligence
- Data Modeling
- DAX Calculations
- KPI Development
- Profitability and Revenue Analysis
- Customer Behavior Analysis
- Regional Performance Analysis
- Interactive Dashboard Development
- Data Visualization and Storytelling
- Business Problem Solving
- Strategic Recommendation Development

## Future Enhancements

- Integrate SQL for advanced database-driven analysis.
- Implement RFM-based customer segmentation.
- Develop predictive sales forecasting models.
- Introduce dynamic profitability targets.
- Implement automated data refresh workflows.
- Incorporate customer lifetime value analysis.

## Conclusion

This project demonstrates how business intelligence can transform transactional retail data into meaningful business insights.

By combining profitability diagnostics, customer analytics, regional performance evaluation, and discount analysis, the dashboard identifies opportunities to improve pricing strategies, optimize business margins, and support informed decision-making.

The project emphasizes the importance of balancing revenue growth with sustainable profitability.

## Acknowledgements

This project was developed using the Superstore Retail Dataset and an existing retail analytics project as a reference.

Numerical findings should be independently validated against the final dashboard.

## Author

**Sravani Ginamoni**

Aspiring Data Analyst | Python | SQL | Excel | Power BI

- [LinkedIn](https://www.linkedin.com/in/sravani-g-a743073ab)
- [GitHub](https://github.com/sravaniginamoni/)


