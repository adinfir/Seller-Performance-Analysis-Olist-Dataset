# Olist E-Commerce — Seller Performance Analysis

## Project Overview

This project explores seller performance using the Olist Brazilian E-Commerce dataset. The analysis focuses on identifying sellers with the highest revenue, examining seller distribution across states, and comparing average delivery time between sellers.

Through this analysis, I aim to understand differences in seller contributions, regional seller distribution, and delivery performance to provide a clearer overview of seller performance.

## Business Objectives

This project covers three business cases to evaluate seller performance.

### Business Case 1: Top Sellers by Revenue

**Objective:** Identify sellers generating the highest revenue by comparing their total revenue and order counts to understand differences in seller contributions and transaction values.

### Business Case 2: Seller Distribution by State

**Objective:** Examine the distribution of sellers across states to identify regions with the highest number of sellers and understand the concentration of sellers across different locations.

### Business Case 3: Average Delivery Time by Seller

**Objective:** Identify sellers with the fastest average delivery time to compare delivery performance and understand variations in delivery speed across sellers.

## Dataset

This project uses the Olist Brazilian E-Commerce Public Dataset from Kaggle.

**Main Tables Used:**
- `orders_dataset`
- `order_items_dataset`
- `sellers_dataset`

**Data Scope:**
- Revenue analysis uses order item prices and seller information.
- Seller distribution is based on seller state.
- Delivery performance focuses on delivered orders with available actual delivery dates.
- Delivery time is calculated from purchase date to the date the customer receives the order.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Tableau

## Analysis Workflow

1. **Import Libraries** — Import Python libraries needed for data analysis and visualization.
2. **Data Gathering** — Load the orders, order items, and sellers datasets.
3. **Data Understanding** — Explore dataset structures, dimensions, column names, and data types.
4. **Data Quality Assessment & Cleaning** — Check missing values, duplicates, and data inconsistencies, then handle relevant issues.
5. **Data Preparation** — Merge datasets, filter relevant orders, and prepare seller-level revenue, state distribution, and delivery time metrics.
6. **Exploratory Data Analysis (EDA)** — Analyze top sellers by revenue, seller distribution across states, and average delivery time by seller.
7. **Key Insights** — Highlight differences in seller revenue contributions, regional seller distribution, and delivery performance.
8. **Business Implications** — Discuss potential ways to evaluate seller contributions, regional seller distribution, and delivery performance.

## Key Findings

### Business Case 1: Top Sellers by Revenue

- Seller `4869f7a5dfa277a7dca6462dcf3b52b2` generated the highest total revenue of **R$226,987.93** from **1,124 orders**.
- Seller `53243585a1d6dc2643021fd1853d8905` ranked second, generating **R$217,940.44** from **348 orders**.
- The comparison shows that a higher order count does not necessarily result in the highest revenue, as transaction values can differ between sellers.

### Business Case 2: Seller Distribution by State

- **SP** had the largest seller presence, with **1,849 sellers**.
- **PR** ranked second, with **349 sellers**.
- The distribution shows that sellers are concentrated in certain states, particularly SP.

### Business Case 3: Average Delivery Time by Seller

- Seller `139157dd4daa45c25b0807ffff348363` recorded the fastest average delivery time at **1.2142 days**.
- Seller `5e063e85d44b0f5c3e6ec3131103a57e` ranked second at **1.2883 days**.
- The differences in average delivery time indicate variations in delivery performance across sellers.

## Dashboard Preview

The dashboard brings together the main findings from this analysis, covering top sellers by revenue, seller distribution across states, and average delivery time by seller.

### Interactive Dashboard

**[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/adin4572/viz/DashboardSellerPerformanceAnalysis/SellerPerformanceAnalysis)**

### Dashboard Screenshot

![Seller Performance Dashboard](Dashboard/Dashboard_Seller_Performance_Analysis.png)

## Business Implications

- **Evaluate seller contributions:** Comparing revenue and order volume together can provide a more complete view of each seller's contribution, since sellers with more orders do not necessarily generate the highest revenue.
- **Consider seller distribution:** The concentration of sellers in certain states, particularly SP, may be considered when evaluating regional seller coverage and operational planning.
- **Review delivery performance:** Sellers with shorter average delivery times can serve as references for further evaluation of delivery performance across the seller network.

## Repository Structure

```text
Seller-Performance-Analysis-Olist-Dataset/
├── README.md
├── Seller Performance Analysis.ipynb
└── Dashboard/
    └── Dashboard_Seller_Performance_Analysis.png
```

## Conclusion

This analysis provides an overview of seller performance through revenue contribution, seller distribution across states, and average delivery time.

The findings show that seller contributions vary in terms of revenue and order volume. Seller distribution is also concentrated in certain states, while average delivery time differs across sellers.

These findings provide a starting point for evaluating seller contributions, understanding regional seller distribution, and reviewing delivery performance.

## Project Category

**Data Analysis | E-Commerce | Seller Performance Analysis**

**Dataset:** Olist Brazilian E-Commerce Public Dataset
