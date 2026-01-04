Snack Sales Analysis Dashboard
📌 Project Overview
This repository contains a detailed analysis of snack sales performance for a retail chain over the year 2020. The project utilizes a Star Schema data structure to link sales transactions with dimensions such as products, customers, stores, and time.

The goal of this project is to provide actionable insights into sales trends, customer purchasing behavior, and store performance to support data-driven decision-making.

📂 Repository Structure
The analysis is based on a main dataset and several aggregated views used for dashboarding:

SnacksSalesDashboard.xlsx - data.csv: The primary raw dataset containing transactional data joined with dimension tables (Products, Customers, Stores, Calendar).

SnacksSalesDashboard.xlsx - Dashboard.csv: High-level summary metrics.

SnacksSalesDashboard.xlsx - Category.csv: Sales performance aggregated by product category.

SnacksSalesDashboard.xlsx - Stores.csv: Performance metrics broken down by store location.

SnacksSalesDashboard.xlsx - Profession.csv: Customer segmentation analysis based on profession.

SnacksSalesDashboard.xlsx - DayOfMonth.csv: Daily sales trends to identify monthly purchasing patterns.

📊 Dataset Description
The data is structured as a relational model (Star Schema) consisting of a central Fact Table linked to four Dimension Tables.

1. Fact Table: Sales Transactions
Contains 42,684 individual transaction records.

Date: Transaction date (Year 2020).

Customer ID: Unique identifier for the customer.

Product ID: Unique identifier for the product sold.

Store ID: Identifier for the store where the sale occurred.

Quantity: Number of units sold in the transaction.

Amount: Total revenue generated from the transaction.

2. Dimension: Product Data
Details on the 30 unique products offered.

Category: Product classification (e.g., Biscuits, Chocolates, Drinks, Jelly, Snacks).

Name: Product name.

Size: Package size (Small, Medium, Large).

Price: Unit price.

Units per pack: Number of individual items per pack.

3. Dimension: Customer Data
Demographic details of 26 unique customers (representing customer segments/personas).

Customer Name: Name of the customer.

Gender: Male/Female.

Area: Residential region (North, South, East, West, etc.).

Profession: Employment status (Professional, Retired, Salaried, Self-employed, Unemployed).

4. Dimension: Store Data
Operational details for the 8 retail store locations.

Store Name: E.g., Eastman, Westend, Northampton.

Parking: Availability of parking (Yes/No).

Hours Open: Daily operating hours.

Manager: Name of the store manager.

5. Dimension: Calendar
A date reference table for temporal analysis.

Day of Week: Mon-Sun.

Month: Full month name.

Quarter: Fiscal quarters (derived).

📈 Key Insights & Performance Metrics
High-Level KPIs
Total Revenue: ~$537,187

Total Quantity Sold: 149,307 units

Total Transactions: 42,684

Category Performance
The "Drinks" and "Snacks" categories are the highest revenue drivers, while "Chocolates" contribute the least to total revenue despite decent volume.

Top Category: Drinks (~$154k revenue)

Runner Up: Snacks (~$154k revenue)

Customer Demographics
Purchasing power is significantly skewed towards Self-employed and Retired individuals, who together account for the majority of sales volume.

Top Segment: Self-employed (45,375 units bought)

Second Segment: Retired (34,890 units bought)

Store Analysis
Store performance is relatively balanced, but Eastman and Northampton lead slightly in total sales.

Top Store: Eastman (~$68.8k)

Lowest Store: Westend (~$64k)