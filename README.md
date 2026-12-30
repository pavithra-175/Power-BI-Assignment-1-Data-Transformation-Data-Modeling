# Power-BI-Assignment-1-Data-Transformation-Data-Modeling
# Power BI Assignment 1 – E-Commerce Sales Analysis

## Project Overview
This project focuses on data transformation and data modelling using Power BI. The objective is to prepare and organise e-commerce sales data for analysis.

## Dataset Files
Three CSV files were used:

- **List of Orders.csv**
- **Order Details.csv**
- **Sales Target.csv**

## Tools Used
- Microsoft Power BI Desktop
- Power Query Editor

## Data Transformation

The following data transformation steps were performed:

1. Imported the three CSV files into Power BI.
2. Kept the first 500 rows from the List of Orders table.
3. Changed the Order Date column to Date data type.
4. Changed Amount and Target columns to Fixed Decimal Number.
5. Formatted CustomerName using Proper Case.
6. Merged City and State columns into a new Location column.
7. Created a Profit Margin column using Profit / Amount.
8. Created a Profit Status column using conditional logic:
   - Loss
   - Break-Even
   - Profit
9. Merged List of Orders and Order Details into a new table named Orders Data.
10. Checked missing values and duplicate records.
11. Sorted Order Date in descending order.
12. Filtered orders by State.

## Grouping and Aggregation

- Calculated the count of each Order ID.
- Calculated the total Amount by Sub-Category.
- Aggregated the total Target by Month of Order Date.

## Data Modeling

Created the following relationships:

1. List of Orders and Order Details using Order ID.
2. Order Details and Sales Target using Category.

Both relationships were checked in Model View.

## Key Learning Outcomes

- Importing and transforming CSV data.
- Data type conversion and data cleaning.
- Creating custom and conditional columns.
- Merging tables using common columns.
- Grouping and aggregating data.
- Creating relationships between tables in Power BI.

## Project Status

Completed – Power BI Assignment 1: Data Transformation & Data Modeling.
