# Customer Analytics — SQL Server & Power BI

## 1. Project Overview

This project focuses on customer analytics using the Sample Superstore dataset. The objective is to understand customer value, purchasing behavior, profitability, and retention-related patterns through SQL Server and Power BI.

The main business question is:

**Which customers are most valuable, what drives their value, and how can the business improve customer retention and profitability?**

The project will cover:

- Customer Segmentation
- New vs. Returning Customers
- Customer Value Analysis
- Customer Profitability
- Retention and Churn Risk
- RFM Analysis
- Business Insights and Recommendations

**Important:** The dataset does not contain an explicit churn status. Churn-related analysis will therefore use inactivity-based churn risk indicators rather than identifying confirmed churned customers.

## 2. Dataset Source

Dataset: [Sample Superstore Dataset — Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

**Original dataset:**
- Total records: 9,994
- Total columns: 21
- Country: United States
- Time period: January 2014 – December 2017
- Unique customers: 793
- Unique orders: 5,009

**Cleaned analytical dataset:**
- Final records: 9,342
- Total columns: 21
- Source table: `dbo.superstore2`
- Cleaned table: `dbo.superstore_clean`

## 3. Data Structure and Grain

One row represents an individual product line within an order.

An order may contain multiple product lines. Therefore, `Order_ID` alone does not uniquely identify a row.

`Row_ID` is unique across the original dataset and serves as the source row-level identifier.

The combination `Order_ID + Product_ID` is not a reliable unique key because the same product can appear in multiple lines of the same order.

## 4. Column Descriptions

| Column | Description |
|---|---|
| Row ID | Unique identifier for each dataset row |
| Order ID | Identifier for an order |
| Order Date | Date when the order was placed |
| Ship Date | Date when the order was shipped |
| Ship Mode | Shipping method selected for the order |
| Customer ID | Customer identifier |
| Customer Name | Customer's name |
| Segment | Customer segment: Consumer, Corporate, or Home Office |
| Country | Country where the order was placed |
| City | Customer's city |
| State | Customer's state |
| Postal Code | Geographic postal code |
| Region | Geographic sales region |
| Product ID | Product identifier |
| Category | Main product category |
| Sub-Category | Product subcategory |
| Product Name | Product name |
| Sales | Sales amount for the individual product line |
| Quantity | Number of units sold in the product line |
| Discount | Discount rate applied to the product line |
| Profit | Profit or loss associated with the product line |

**Metric notes:**
- Sales represents the product-line sales amount after the applied discount.
- Discount values are stored as decimal rates. For example, `0.20` represents a 20% discount.
- Profit can be negative, indicating a loss on a product line.
- Negative Profit values are retained because they represent relevant business outcomes.

## 5. Tools & Technologies

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- Power BI
- GitHub

## 6. Data Audit & Quality Assessment

A comprehensive data audit was performed before cleaning and analysis.

### A. Dataset Structure

| Check | Result |
|---|---:|
| Original rows | 9,994 |
| Columns | 21 |
| Row identifier | Row_ID |
| Raw staging structure | NVARCHAR columns |

The original dataset was imported into SQL Server as a raw staging table.

### B. Missing Values

All 21 columns were checked for NULL and blank values.

| Check | Result |
|---|---:|
| NULL values | 0 |
| Blank values | 0 |

No missing or blank values were detected.

### C. Duplicates & Identifiers

- `Row_ID` was unique across all 9,994 original records.
- Eight `Order_ID + Product_ID` combinations appeared more than once.
- Seven combinations represented different order lines.
- One combination contained two identical business records, differing only by `Row_ID`.

The exact duplicate records were:

- Row IDs: 3406 and 3407
- Order ID: US-2014-150119
- Product ID: FUR-CH-10002965
- Sales: 281.372
- Quantity: 2
- Discount: 0.30
- Profit: -12.0588

One copy was removed during cleaning.

### D. Data Types & Conversion

All tested values were successfully convertible to their intended data types.

No invalid conversions were detected for:
- Row_ID
- Order_Date
- Ship_Date
- Sales
- Quantity
- Discount
- Profit

The cleaned table now uses appropriate SQL Server data types.

### E. Date Validation

| Metric | Result |
|---|---|
| First Order Date | 2014-01-03 |
| Last Order Date | 2017-12-30 |
| First Ship Date | 2014-01-07 |
| Last Ship Date | 2018-01-05 |
| Ship dates before order dates | 0 |
| Future order dates | 0 |
| Future ship dates | 0 |

**Yearly Order Distribution — Original Dataset**

| Year | Order Lines | Unique Orders |
|---|---:|---:|
| 2014 | 1,993 | 969 |
| 2015 | 2,102 | 1,038 |
| 2016 | 2,587 | 1,315 |
| 2017 | 3,312 | 1,687 |
| **Total** | **9,994** | **5,009** |

Unique order volume increased from 969 in 2014 to 1,687 in 2017, approximately 74.1%. This is a volume observation and does not by itself establish improved business performance.

### F. Numeric Validation

**Original Dataset — Numeric Summary**

| Metric | Minimum | Maximum | Average |
|---|---:|---:|---:|
| Sales | 0.4440 | 22,638.4800 | 229.8580 |
| Quantity | 1 | 14 | 3.7896 |
| Discount | 0.00 | 0.80 | 0.1562 |
| Profit | -6,599.9780 | 8,399.9760 | 28.6569 |

**Profit Distribution**

| Profit Type | Rows |
|---|---:|
| Negative Profit | 1,871 |
| Zero Profit | 65 |
| Positive Profit | 8,058 |
| **Total** | **9,994** |

Approximately 18.73% of original product-line records had negative Profit.

All valid negative Profit values were preserved during cleaning.

All discount values were within the range of 0 to 0.80.

### G. Categorical Consistency

| Column | Unique Values |
|---|---:|
| Ship Mode | 4 |
| Segment | 3 |
| Region | 4 |
| Category | 3 |
| Sub-Category | 17 |
| Country | 1 |

No leading or trailing whitespace was detected in the six tested categorical columns.

### H. Customer Validation

- Unique Customer IDs: 793
- Unique Customer Names: 793
- No Customer ID was associated with multiple customer names.
- No Customer Name was associated with multiple Customer IDs.

Customer IDs and names had a consistent one-to-one mapping in the original dataset.

### I. Order Validation

Each Order ID was checked for consistency across:
- Customer ID
- Order Date
- Ship Date
- Ship Mode

No conflicting order-level attributes were detected.

Original unique orders: 5,009.

### J. Product Validation

The original dataset contained product mapping inconsistencies.

- Unique Product IDs: 1,862
- Unique Product Names: 1,850
- 32 Product IDs were associated with multiple product names.
- Multiple product names were associated with more than one Product ID.

Examples included:

| Product Name | Number of Product IDs |
|---|---:|
| Staples | 10 |
| Staple envelope | 9 |
| Easy-staple paper | 8 |
| Staples in misc. colors | 7 |
| Staple remover | 3 |
| Staple holder | 3 |
| Staple magnet | 2 |

Because neither Product ID nor Product Name provided a consistent mapping, records associated with these inconsistent product mappings were excluded from the cleaned analytical dataset.

### K. Geographic Validation

No State-to-Region or City-and-State-to-Region inconsistencies were identified.

Original Postal Code results:

| Metric | Result |
|---|---:|
| Unique Postal Codes | 631 |
| Minimum length | 4 |
| Maximum length | 5 |
| Non-numeric values | 0 |

Some northeastern US ZIP Codes had missing leading zeros.

Examples:

| Original Value | Cleaned Value |
|---|---|
| 6010 | 06010 |
| 1040 | 01040 |
| 3060 | 03060 |
| 7002 | 07002 |
| 2886 | 02886 |

Postal Codes were converted to VARCHAR(5), and leading zeros were restored.

### L. Business Logic Validation

No non-positive Sales or Quantity values were detected.

**Discount vs. Profit**

| Discount | Total Rows | Loss Rows | Loss Rate |
|---:|---:|---:|---:|
| 0.00 | 4,798 | 0 | 0.00% |
| 0.10 | 94 | 4 | 4.26% |
| 0.15 | 52 | 17 | 32.69% |
| 0.20 | 3,657 | 502 | 13.73% |
| 0.30 | 227 | 208 | 91.63% |
| 0.32 | 27 | 27 | 100.00% |
| 0.40 | 206 | 180 | 87.38% |
| 0.45 | 11 | 11 | 100.00% |
| 0.50 | 66 | 66 | 100.00% |
| 0.60 | 138 | 138 | 100.00% |
| 0.70 | 418 | 418 | 100.00% |
| 0.80 | 300 | 300 | 100.00% |

Higher discount levels were strongly associated with a higher proportion of loss-making product-line records.

This is an association, not proof of causation. Product mix, costs, and other business factors may also influence profitability.

**Shipping Duration**

| Metric | Result |
|---|---:|
| Minimum duration | 0 days |
| Maximum duration | 7 days |
| Average duration | 3.96 days |

### M. Outlier Analysis

The Interquartile Range (IQR) method was used to identify potential outliers.

| Column | Q1 | Q3 | IQR | Lower Bound | Upper Bound | Outliers |
|---|---:|---:|---:|---:|---:|---:|
| Sales | 17.28 | 209.94 | 192.66 | -271.71 | 498.93 | 1,167 |
| Profit | 1.72875 | 29.364 | 27.63525 | -39.724125 | 70.816875 | 1,881 |
| Quantity | 2 | 5 | 3 | -2.5 | 9.5 | 170 |

Quantity outlier distribution:

| Quantity | Rows |
|---:|---:|
| 10 | 57 |
| 11 | 34 |
| 12 | 23 |
| 13 | 27 |
| 14 | 29 |
| **Total** | **170** |

Outliers were preserved because they may represent legitimate business activity rather than data errors.

## 7. Data Cleaning

The original raw table was preserved without modification.

**Source table:** `dbo.superstore2`

**Cleaned table:** `dbo.superstore_clean`

The following cleaning operations were performed:

### 7.1. Data Type Conversion

All 21 columns were assigned appropriate SQL Server data types, including:
- INT for Row_ID and Quantity
- DATE for Order_Date and Ship_Date
- DECIMAL for Sales, Discount, and Profit
- VARCHAR and NVARCHAR for identifiers and descriptive fields

### 7.2. Postal Code Correction

Postal Codes were converted to VARCHAR(5).

Four-digit ZIP Codes were padded with leading zeros to preserve their correct five-digit format.

### 7.3. Product Mapping Inconsistencies

Records associated with inconsistent Product ID and Product Name mappings were removed.

- Inconsistent product pairs identified: 124
- Related sales records removed: 651

This decision was made to avoid unreliable product-level analysis.

### 7.4. Exact Duplicate Removal

One exact duplicate business record was removed.

The record with the smaller Row_ID was retained.

### 7.5. Preservation Rules

The following data was retained:
- Negative Profit values
- High Sales values
- High positive and negative Profit values
- Quantity values from 10 to 14
- Original discount rates

No valid numeric outliers were automatically removed.

## 8. Cleaning Results

| Metric | Result |
|---|---:|
| Original Rows | 9,994 |
| Rows after data type conversion | 9,994 |
| Inconsistent Product Pairs | 124 |
| Rows removed due to Product Inconsistencies | 651 |
| Exact Duplicate Rows Removed | 1 |
| **Final Cleaned Rows** | **9,342** |

A total of 652 rows were removed.

Approximately 93.48% of the original records were retained.

## 9. Post-Cleaning Validation

The cleaned dataset was validated after all cleaning operations.

| Validation Check | Result |
|---|---:|
| Cleaned row count | 9,342 |
| Data types | Correct |
| NULL values | 0 |
| Blank values | 0 |
| Row_ID duplicates | 0 |
| Product ID → multiple names | 0 |
| Product Name → multiple IDs | 0 |
| Invalid Postal Code length | 0 |
| Non-numeric Postal Codes | 0 |
| Ship dates before order dates | 0 |
| Non-positive Sales | 0 |
| Non-positive Quantity | 0 |
| Invalid Discount values | 0 |
| Exact duplicate business records | 0 |

**Conclusion:** The cleaned table passed all performed post-cleaning validation checks and is ready for customer analytics.

## 10. Project Progress

| Stage | Status |
|---|---|
| Dataset selection | Completed |
| SQL Server import | Completed |
| Data structure audit | Completed |
| Missing value audit | Completed |
| Duplicate and identifier audit | Completed |
| Data type validation | Completed |
| Date validation | Completed |
| Numeric validation | Completed |
| Categorical validation | Completed |
| Customer validation | Completed |
| Order validation | Completed |
| Product validation | Completed |
| Geographic validation | Completed |
| Business logic validation | Completed |
| Outlier analysis | Completed |
| Data cleaning | Completed |
| Post-cleaning validation | Completed |
| Customer analysis | Pending |
| Customer segmentation | Pending |
| Customer profitability | Pending |
| Retention and churn risk | Pending |
| RFM analysis | Pending |
| Power BI dashboard | Pending |
| Business findings and recommendations | Pending |

## 11. Next Steps

The project will now move into the analytical phase:

1. Customer-level sales and profit analysis.
2. New vs. Returning Customer Analysis.
3. Customer Value and Purchase Frequency.
4. Customer Profitability Analysis.
5. Customer Segmentation.
6. Retention and Inactivity-Based Churn Risk.
7. RFM Analysis.
8. Power BI Dashboard Development.
9. Business Findings and Recommendations.

---

*This project is part of a practical portfolio focused on SQL-based business analysis, customer insights, and data-driven decision-making.*

Task 1 — Customer Overview

How many unique customers are present in the cleaned dataset? Also calculate the total number of order lines and unique orders.

```sql
select count(distinct Customer_ID) as [Number of Unique Customers] ,
count(order_id) as [Number of Order Lines],
count(distinct order_id) as [Number of Unique Orders]
from superstore_clean
```

Task 2 — Customer Sales

Calculate the total Sales generated by each customer. Display Customer_ID, Customer_Name, and Total_Sales. Sort by Total_Sales in descending order.

```sql
select customer_id,
customer_name,
sum(sales) as [Total Sales]
from superstore_clean
group by customer_id,customer_name
order by [Total Sales] desc
```

Task 3 — Customer Profit

Calculate the total Profit generated by each customer. Display Customer_ID, Customer_Name, and Total_Profit. Sort by Total_Profit in descending order.

```sql
select customer_id,
customer_name,
sum(Profit) as [Total Profit]
from superstore_clean
group by customer_id,customer_name
order by [Total Profit] desc
```

Task 4 — Customer Orders

Calculate the number of unique orders placed by each customer. Display Customer_ID, Customer_Name, and Order_Count.

```sql
select customer_id,
customer_name,
count(distinct Order_ID) as [Unique Orders]
from superstore_clean
group by customer_id,customer_name
order by [Unique Orders] desc
```

Task 5 — Purchase Frequency

Calculate the average number of product lines per order for each customer. Display Customer_ID, Customer_Name, Total_Order_Lines, Order_Count, and Lines_Per_Order.

```sql
select
Customer_ID,
Customer_Name,
count(*) as Total_Order_Lines,
count(distinct Order_ID) as Order_Count,
cast(count(*) as decimal(10,2)) /
count(distinct Order_ID) as Lines_Per_Order
from superstore_clean
group by
Customer_ID,
Customer_Name
order by Lines_Per_Order desc
```

Task 6 — Average Order Value (AOV)

Calculate each customer's Average Order Value using total Sales divided by the number of unique orders. Display Customer_ID, Customer_Name, Total_Sales, Order_Count, and AOV.

```sql
select  Customer_ID,Customer_Name,
sum(sales) as [Total Sales],
count(distinct order_id) as [Order_Count],
sum(sales)/count(distinct order_id) as AOV
from superstore_clean
group by Customer_ID,Customer_Name
order by AOV desc
```

Task 7 — Average Profit per Order

Calculate the average Profit per unique order for each customer. Display Customer_ID, Customer_Name, Total_Profit, Order_Count, and Average_Profit_Per_Order.

```sql
select  Customer_ID,Customer_Name,
sum(Profit) as [Profit],
count(distinct order_id) as [Order_Count],
sum(Profit)/count(distinct order_id) as Average_Profit_Per_Order
from superstore_clean
group by Customer_ID,Customer_Name
order by Average_Profit_Per_Order desc
```
Task 8 — Customer Quantity

Calculate the total quantity of products purchased by each customer. Display Customer_ID, Customer_Name, and Total_Quantity. Sort in descending order.

```sql
select  Customer_ID,Customer_Name,
sum(quantity) as [Total Quantity]
from superstore_clean
group by Customer_ID,Customer_Name
order by [Total Quantity] desc
```
Task 9 — Customer Discount

Calculate the average discount rate received by each customer. Display Customer_ID, Customer_Name, and Average_Discount. Sort from highest to lowest.

```sql
select  Customer_ID,Customer_Name,
avg(Discount) as Average_Discount
from superstore_clean
group by Customer_ID,Customer_Name
order by Average_Discount desc
```

Task 10 — Customer Performance Summary

Create a customer-level summary containing Total_Sales, Total_Profit, Order_Count, Total_Quantity, AOV, and Average_Profit_Per_Order. Sort customers by Total_Sales in descending order.

```sql
select  Customer_ID,Customer_Name,
sum(sales) as [Total Sales],
sum(profit) as [Total Profit],
count(distinct order_id) as [Order Count],
sum(quantity) as [Total Quantity],
sum(sales)/count(distinct order_id) as AOV,
sum(Profit)/count(distinct order_id) as Average_Profit_Per_Order
from superstore_clean
group by Customer_ID,Customer_Name
order by [Total Sales] desc
```

Task 11 — First Purchase Date
Find the first purchase date for each customer. Display Customer_ID, Customer_Name, and First_Purchase_Date. Sort by First_Purchase_Date ascending.

```sql
select customer_id,
Customer_Name,
min(order_date) as First_Purchase_Date 
from superstore_clean
group by customer_id,
Customer_Name
order by First_Purchase_Date  
```
Task 12 — Last Purchase Date
Find the most recent purchase date for each customer. Display Customer_ID, Customer_Name, and Last_Purchase_Date. Sort by Last_Purchase_Date descending.

```sql
select customer_id,
Customer_Name,
max(order_date) as Last_Purchase_Date 
from superstore_clean
group by customer_id,
Customer_Name
order by Last_Purchase_Date desc  
```
Task 13 — Customer Purchase Lifespan
Calculate the number of days between each customer's first and last purchase. Display Customer_ID, Customer_Name, First_Purchase_Date, Last_Purchase_Date, and Customer_Lifespan_Days. Sort by Customer_Lifespan_Days descending.

```sql
select customer_id,
Customer_Name,
min(order_date) as First_Purchase_Date,
max(order_date) as Last_Purchase_Date ,
datediff(day,min(order_date),max(order_date)) as Customer_Lifespan_Days
from superstore_clean
group by customer_id,
Customer_Name
order by Customer_Lifespan_Days desc 
```

Task 14 — Customer Order History
Create an order-level summary for every customer. Display:

•	Customer_ID

•	Customer_Name

•	Order_ID

•	Order_Date

•	Order_Line_Count

•	Order_Sales

•	Order_Profit

•	Order_Quantity

Each customer-order combination should appear only once. Sort by Customer_ID and Order_Date.

```sql
select customer_id,
Customer_Name,
order_id,
order_date,
count(order_id) as Order_Line_Count,
sum(sales) as Order_Sales,
sum(profit) as Order_Profit,
sum(Quantity) as Order_Quantity	
from superstore_clean
group by customer_id,
Customer_Name,
order_id,
Order_Date
order by  Customer_ID,Order_Date
```

Task 15 — One-Time vs. Repeat Customers  <br>
Classify each customer into one of two groups:  <br>
•	One-Time Customer: placed exactly one unique order.  <br>
•	Repeat Customer: placed more than one unique order.  <br>
Display Customer_ID, Customer_Name, Order_Count, and Customer_Type.  <br>

```sql
select customer_id,
Customer_Name,
count( distinct Order_ID) as Order_Count,
case 
when(count(distinct Order_ID))=1 then 'One-Time Customer'
else 'Repeat Customer'
end as Customer_Type
from superstore_clean
group by customer_id,
Customer_Name
```

Task 16 — One-Time vs. Repeat Customer Distribution  <br>
Calculate the number of One-Time Customers and Repeat Customers. Also calculate their percentage of total customers.  <br>
Display Customer_Type, Customer_Count, and Customer_Percentage.  <br>

```sql
with customer_type_table as (
select
Customer_ID,
case
when count(distinct Order_ID) = 1 then 'One-Time Customer'
else 'Repeat Customer'
end as Customer_Type
from superstore_clean
group by Customer_ID
)
select 
Customer_Type,
count(*) as Customer_Count,
cast(count(*) * 100.0 / sum(count(*)) OVER () as decimal(10, 2)) as Customer_Percentage
from customer_type_table
group by Customer_Type
```

Task 17 — New Customers by Year  <br>
Calculate the number of new customers acquired in each year.  <br>
A customer is considered new in the year of their first-ever purchase.  <br>
Display First_Purchase_Year and New_Customer_Count.  <br>

```sql
with First_Purchase_Years as(
select customer_id,
min(year(order_date)) as First_Purchase_Year
from superstore_clean
group by customer_id
)
select First_Purchase_Year,
count(customer_id) as New_Customer_Count
from First_Purchase_Years
group by First_Purchase_Year
order by First_Purchase_Year
```

Task 18 — New vs. Returning Customers by Year  <br>
For each calendar year, calculate:  <br>
•	Total_Active_Customers  <br>
•	New_Customers  <br>
•	Returning_Customers <br>

A returning customer is someone who made a purchase during that year but whose first purchase occurred in an earlier year.

```sql
WITH FirstPurchaseYear AS (
SELECT 
Customer_ID,
YEAR(MIN(Order_Date)) AS First_Purchase_Year
FROM superstore_clean
GROUP BY Customer_ID
),
ActiveCustomersByYear AS (
SELECT DISTINCT
Customer_ID,
YEAR(Order_Date) AS Calendar_Year
FROM superstore_clean
)
SELECT 
a.Calendar_Year,
COUNT(a.Customer_ID) AS Total_Active_Customers,
COUNT(CASE WHEN f.First_Purchase_Year = a.Calendar_Year THEN a.Customer_ID END) AS New_Customers,
COUNT(CASE WHEN f.First_Purchase_Year < a.Calendar_Year THEN a.Customer_ID END) AS Returning_Customers
FROM ActiveCustomersByYear a
JOIN FirstPurchaseYear f
ON a.Customer_ID = f.Customer_ID
GROUP BY a.Calendar_Year
ORDER BY a.Calendar_Year;
```

Task 19 — Yearly Returning Customer Rate  <br>
Calculate the Returning Customer Rate for each year.  <br>
Display Year, Total_Active_Customers, Returning_Customers, and Returning_Customer_Rate.  <br>

```sql
WITH FirstPurchaseYear AS (
SELECT 
Customer_ID,
YEAR(MIN(Order_Date)) AS First_Purchase_Year
FROM superstore_clean
GROUP BY Customer_ID
),
ActiveCustomersByYear AS (
SELECT DISTINCT
Customer_ID,
YEAR(Order_Date) AS Display_Year
FROM superstore_clean
)
SELECT 
a.Display_Year,
COUNT(a.Customer_ID) AS Total_Active_Customers,
COUNT(CASE WHEN f.First_Purchase_Year < a.Display_Year THEN a.Customer_ID END) AS Returning_Customers,
cast(COUNT(CASE WHEN f.First_Purchase_Year < a.Display_Year THEN a.Customer_ID END)*100.0/nullif(COUNT(a.Customer_ID), 0) as decimal(10,2)) as Returning_Customer_Rate
FROM ActiveCustomersByYear a
JOIN FirstPurchaseYear f
ON a.Customer_ID = f.Customer_ID
GROUP BY a.Display_Year
ORDER BY a.Display_Year
```

Task 20 — Customer Order Sequence  <br>
Assign a sequence number to each order placed by every customer, based on Order_Date.   <br>
Display Customer_ID, Customer_Name, Order_ID, Order_Date, and Order_Sequence.  <br>

```sql
WITH CustomerOrders AS (
SELECT 
Customer_ID,
Customer_Name,
Order_ID,
MIN(Order_Date) AS Order_Date
FROM superstore_clean
GROUP BY Customer_ID,customer_name,Order_ID
)
SELECT 
Customer_ID,
Customer_Name,
Order_ID,
Order_Date,
ROW_NUMBER() OVER (
PARTITION BY Customer_ID 
ORDER BY Order_Date ASC, Order_ID ASC
) AS Order_Sequence
FROM CustomerOrders
```

Task 21 — Days Between Consecutive Orders  <br>
Calculate the number of days between consecutive orders for each customer.  <br>
Display Customer_ID, Customer_Name, Order_ID, Order_Date, Previous_Order_Date, and Days_Between_Orders.  <br>

```sql
WITH CustomerOrders AS (
SELECT 
Customer_ID,
Customer_Name,
Order_ID,
MIN(Order_Date) AS Order_Date
FROM superstore_clean
GROUP BY Customer_ID,customer_name,Order_ID
)
SELECT 
Customer_ID,
Customer_Name,
Order_ID,
Order_Date,
lag(order_date, 1) over (partition by customer_id order by order_date) as Previous_Order_Date,
datediff(day,lag(order_date, 1) over (partition by customer_id order by order_date),order_date) as Days_Between_Orders 
FROM CustomerOrders
```
Task 22 — Average Days Between Orders  <br>
Calculate the average number of days between consecutive orders for each customer.  <br>
Display Customer_ID, Customer_Name, Order_Count, and Average_Days_Between_Orders.  <br>
Customers with fewer than two orders should not be included because they have no interval between consecutive orders.

```sql
WITH CustomerOrders AS (
    SELECT 
        Customer_ID,
        Customer_Name,
        Order_ID,
        MIN(Order_Date) AS Order_Date
    FROM superstore_clean
    GROUP BY Customer_ID, Customer_Name, Order_ID
),
SequencedOrders AS (
    SELECT 
        Customer_ID,
        Customer_Name,
        Order_ID,
        Order_Date,
        COUNT(*) OVER (PARTITION BY Customer_ID) AS Order_Count,
        LAG(Order_Date, 1) OVER (
            PARTITION BY Customer_ID 
            ORDER BY Order_Date ASC, Order_ID ASC
        ) AS Previous_Order_Date
    FROM CustomerOrders
),
OrderIntervals AS (
SELECT 
Customer_ID,
Customer_Name,
Order_Count,
DATEDIFF(day, Previous_Order_Date, Order_Date) AS Days_Between_Orders
FROM SequencedOrders
WHERE Order_Count >= 2
AND Previous_Order_Date IS NOT NULL
)
SELECT 
Customer_ID,
Customer_Name,
Order_Count,
CAST(AVG(CAST(Days_Between_Orders AS FLOAT)) AS DECIMAL(10, 2)) AS Average_Days_Between_Orders
FROM OrderIntervals
GROUP BY Customer_ID, Customer_Name, Order_Count
ORDER BY Customer_ID
```

Task 23 — Customer Recency  <br>
Calculate how many days have passed since each customer's last purchase.  <br>
Use the maximum Order_Date in the cleaned dataset as the reference date, rather than today's date.  <br>
Display Customer_ID, Customer_Name, Last_Purchase_Date, Reference_Date, and Recency_Days.  <br>

```sql
select
Customer_ID,
Customer_Name,
MAX(Order_Date) AS Last_Purchase_Date,
MAX(MAX(Order_Date)) OVER () AS Reference_Date,
datediff(day,MAX(Order_Date),MAX(MAX(Order_Date)) OVER ()) as Recency_Days
FROM superstore_clean
GROUP BY Customer_ID, Customer_Name
ORDER BY Last_Purchase_Date DESC
```
Task 24 — Customer Performance by Segment <br>  
Analyze customer performance across Consumer, Corporate, and Home Office segments.  <br>
Display:  <br>
•	Segment <br>
•	Unique_Customers  <br>
•	Total_Orders  <br>
•	Total_Sales  <br>
•	Total_Profit  <br>
•	Average_Order_Value  <br>
•	Average_Profit_Per_Order  <br>
Sort by Total_Sales descending.

```sql
select
Segment,
count(distinct customer_id) as Unique_Customers,
count(distinct order_id) as Total_Orders,
sum(sales) as Total_Sales,
sum(profit) as Total_Profit,
cast(sum(sales) as decimal(10,2))/count(distinct order_id) as Average_Order_Value,
cast(sum(Profit) as decimal(10,2))/count(distinct order_id) as Average_Profit_Per_Order
from superstore_clean
group by Segment
order by Total_Sales desc
```

Task 25 — Customer Distribution by Segment  <br>
Calculate the number and percentage of customers in each Segment.  <br>
Display Segment, Customer_Count, and Customer_Percentage.  <br>
Make sure each customer is counted only once.  <br>

```sql
with Customer_Count_Table as (
select
Segment,
count(distinct customer_id) as Customer_Count
from superstore_clean
group by Segment
)
select Segment,
Customer_Count,
cast(customer_count *100.0/sum(customer_count) over () AS decimal(10,2)) as Customer_Percentage
from Customer_Count_Table	
```

Task 26 — Customer Profit Margin  <br>
Calculate the profit margin for every customer <br>
Display Customer_ID, Customer_Name, Total_Sales, Total_Profit, and Profit_Margin. <br>
Sort by Profit_Margin descending.

```sql
SELECT
    Customer_ID,
    Customer_Name,
    SUM(Sales) AS Total_Sales,
    SUM(Profit) AS Total_Profit,
    CAST(
        SUM(Profit) * 100.0 / NULLIF(SUM(Sales), 0)
        AS DECIMAL(10,2)
    ) AS Profit_Margin
FROM superstore_clean
GROUP BY
    Customer_ID,
    Customer_Name
ORDER BY Profit_Margin DESC
```

Task 27 — Unprofitable Customers <br>
Identify customers whose total Profit is negative. <br>
Display Customer_ID, Customer_Name, Total_Sales, Total_Profit, Order_Count, and Profit_Margin. <br>
Sort by Total_Profit ascending. <br>

```sql
select
Segment,
customer_id,
customer_name,
sum(sales) as Total_Sales,
sum(profit) as Total_Profit,
count(distinct order_id) as Order_Count,
cast(sum(profit) * 100.0/sum(sales) as decimal(10,2)) as Profit_Margin
from superstore_clean
group by Segment,
customer_id,
customer_name
HAVING SUM(Profit) < 0
order by Total_Profit  asc
```

Task 28 — High-Sales but Unprofitable Customers <br>
Identify customers who meet both conditions: <br>
•	Their Total_Sales is higher than the average Total_Sales across all customers. <br>
•	Their Total_Profit is negative. <br>
Display Customer_ID, Customer_Name, Total_Sales, Total_Profit, and Profit_Margin. <br>

```sql
with Total_sales_table as(
select
Segment,
customer_id,
customer_name,
sum(sales) as Total_Sales,
sum(profit) as Total_Profit,
cast(sum(profit) * 100.0/sum(sales) as decimal(10,2)) as Profit_Margin
from superstore_clean
group by Segment,
customer_id,
customer_name
),
Average_Total_Sales_Table as(
select 
Segment,
customer_id,
customer_name,
Total_Sales,
Total_Profit,
Profit_Margin,
avg(total_sales) over () as Average_Total_Sales
from Total_sales_table
where Total_Profit < 0
)

select 
Segment,
customer_id,
customer_name,
Total_Sales,
Total_Profit,
Profit_Margin,
Average_Total_Sales
from Average_Total_Sales_Table
where Total_Sales > Average_Total_Sales
order by Profit_Margin asc
```

Task 29 — Customer Sales Contribution <br>
Calculate each customer's percentage contribution to total company Sales. <br>
Display Customer_ID, Customer_Name, Total_Sales, and Sales_Contribution_Percentage. <br>
Sort by Sales_Contribution_Percentage descending. <br>

```sql
with Total_sales_table as(
select
customer_id,
customer_name,
sum(sales) as Total_Sales
from superstore_clean
group by 
customer_id,
customer_name
)
select
customer_id,
customer_name,
Total_Sales,
Total_Sales *100.0/sum(Total_Sales) over ()  as Sales_Contribution_Percentage 
from Total_sales_table
order by Sales_Contribution_Percentage desc
```

Task 30 — Customer Sales Pareto Analysis <br>
Rank customers by Total_Sales and calculate their cumulative sales contribution percentage. <br>
Display: <br>
•	Customer_ID <br>
•	Customer_Name <br>
•	Total_Sales <br>
•	Sales_Rank <br>
•	Cumulative_Sales
•	Cumulative_Sales_Contribution <br>
Use a window function for the cumulative calculation. 

```sql
with Total_sales_table as(
select
customer_id,
customer_name,
sum(sales) as Total_Sales
from superstore_clean
group by 
customer_id,
customer_name
)
select
customer_id,
customer_name,
Total_Sales,
Row_number() over (order by total_sales desc) as Sales_Rank,
SUM(Total_Sales) OVER (ORDER BY Total_Sales DESC, Customer_ID ASC) as Cumulative_Sales,
cast(SUM(Total_Sales) OVER (ORDER BY Total_Sales DESC, Customer_ID ASC) *100.0/nullif(SUM(Total_Sales) OVER (), 0) as  decimal(10,2)) as Cumulative_Sales_Contribution
from Total_sales_table
```

Task 31 — Top 20% Customers by Sales <br>
Identify the top 20% of customers based on Total_Sales. <br>
Calculate: <br>
•	Total_Customer_Count <br>
•	Top_20_Percent_Customer_Count <br>
•	Top_20_Percent_Sales <br>
•	Top_20_Percent_Sales_Contribution <br>
This will help us evaluate how much revenue is generated by the highest-value customers. <br>
```sql
WITH CustomerSales AS (
    SELECT 
        Customer_ID,
        Customer_Name,
        SUM(Sales) AS Total_Sales
    FROM superstore_clean
    GROUP BY Customer_ID, Customer_Name
),
RankedCustomers AS (
    SELECT 
        Customer_ID,
        Customer_Name,
        Total_Sales,
        ROW_NUMBER() OVER (ORDER BY Total_Sales DESC, Customer_ID ASC) AS Sales_Rank,
        COUNT(*) OVER () AS Total_Customer_Count,
        SUM(Total_Sales) OVER () AS Grand_Total_Sales
    FROM CustomerSales
)
SELECT 
    MAX(Total_Customer_Count) AS Total_Customer_Count,
    COUNT(*) AS Top_20_Percent_Customer_Count,
    CAST(SUM(Total_Sales) AS DECIMAL(18, 2)) AS Top_20_Percent_Sales,
    CAST(
        SUM(Total_Sales) * 100.0 / NULLIF(MAX(Grand_Total_Sales), 0)
        AS DECIMAL(10, 2)
    ) AS Top_20_Percent_Sales_Contribution
FROM RankedCustomers
WHERE Sales_Rank <= CEILING(Total_Customer_Count * 0.20)
```

Task 32 — Customer Sales by Product Category  <br>
Calculate each customer's Sales and Profit by Category. <br>
Display Customer_ID, Customer_Name, Category, Total_Sales, and Total_Profit. <br>
Sort by Customer_ID and Total_Sales descending.  <br>

```sql
select Customer_ID,
Customer_Name,
category,
sum(sales) as Total_Sales,
sum(profit) as Total_Profit
from superstore_clean    
group by customer_id,
customer_name,
category
order by Customer_ID,total_sales desc
```

Task 33 — Most Purchased Category per Customer <br>
Identify each customer's highest-revenue Category. <br>
Display Customer_ID, Customer_Name, Category, Total_Sales, and Category_Rank.  <br>

```sql
with Total_Sales_Table as(
select 
Customer_ID,
Customer_Name,
category,
sum(sales) as Total_Sales
from superstore_clean    
group by 
customer_id,
customer_name,
category)

select 
Customer_ID,
Customer_Name,
category,
Total_Sales,
row_number() over (partition by customer_id  order by Total_sales desc) as Category_Rank
from Total_Sales_Table
```

Task 34 — Customer Inactivity Classification  <br>
Classify customers based on the number of days since their last purchase.  <br>
Use the following definitions:	  <br>
0–90 day ---> Active <br>
91–180 days ---> At Risk <br>
181–365 days ---> High Risk <br>
More than 365 days --->	Dormant <br>
Display Customer_ID, Customer_Name, Last_Purchase_Date, Recency_Days, and Customer_Status. <br>

```sql
with CustomerRecency as (

select
Customer_ID,
Customer_Name,
MAX(Order_Date) AS Last_Purchase_Date,
datediff(day,MAX(Order_Date),MAX(MAX(Order_Date)) OVER ()) as Recency_Days
FROM superstore_clean
GROUP BY Customer_ID, Customer_Name
)
select
Customer_ID,
Customer_Name,
Last_Purchase_Date,
Recency_Days,
case
when Recency_Days < 91 then 'Active'
when Recency_Days <= 180 then 'At risk'
when Recency_Days <= 365 then 'High Risk'
else 'Dormant'
end as Customer_Status
from CustomerRecency
order by Recency_Days desc, Customer_ID
```

Task 35 — Customer Status Distribution  <br>
Calculate the number and percentage of customers in each inactivity group:  <br>
•	Active <br>
•	At Risk <br>
•	High Risk <br>
•	Dormant <br>
Display Customer_Status, Customer_Count, and Customer_Percentage.  <br>

```sql
with CustomerRecency as (

select
Customer_ID,
Customer_Name,
MAX(Order_Date) AS Last_Purchase_Date,
datediff(day,MAX(Order_Date),MAX(MAX(Order_Date)) OVER ()) as Recency_Days
FROM superstore_clean
GROUP BY Customer_ID, Customer_Name
),
Customer_Status_Table as (
select
Customer_ID,
Customer_Name,
Last_Purchase_Date,
Recency_Days,
case
when Recency_Days < 91 then 'Active'
when Recency_Days <= 180 then 'At risk'
when Recency_Days <= 365 then 'High Risk'
else 'Dormant'
end as Customer_Status
from CustomerRecency)
select 
customer_status,
count(*) as Customer_Count,
cast(count(*) * 100.0 / sum(count(*)) OVER () as decimal(10, 2)) as Customer_Percentage
from Customer_Status_Table
group by Customer_Status
```

Task 36 — High-Risk Customer Identification <br>
Identify customers classified as High Risk or Dormant. <br>
Display: <br>
•	Customer_ID <br>
•	Customer_Name <br>
•	Last_Purchase_Date <br>
•	Recency_Days <br>
•	Total_Sales <br>
•	Total_Profit <br>
•	Order_Count <br>
Sort by Recency_Days descending. <br>

```sql
with CustomerRecency as (

select
Customer_ID,
Customer_Name,
MAX(Order_Date) AS Last_Purchase_Date,
datediff(day,MAX(Order_Date),MAX(MAX(Order_Date)) OVER ()) as Recency_Days,
sum(sales) as Total_Sales,
sum(profit) as Total_Profit,
count(distinct Order_ID) as Order_Count
FROM superstore_clean
GROUP BY Customer_ID, Customer_Name
),
Customer_Status_Table as (
select
Customer_ID,
Customer_Name,
Last_Purchase_Date,
Recency_Days,
total_sales,
total_profit,
order_count,
case
when Recency_Days < 91 then 'Active'
when Recency_Days <= 180 then 'At risk'
when Recency_Days <= 365 then 'High Risk'
else 'Dormant'
end as Customer_Status
from CustomerRecency
)
select Customer_ID,
Customer_Name,
Last_Purchase_Date,
Recency_Days,
customer_status,
total_sales,
total_profit,
order_count
from Customer_Status_Table
where Customer_Status='High Risk' or Customer_Status='Dormant'
order by Recency_Days desc
```

Task 37 — Inactivity Risk by Segment <br>
Analyze customer inactivity status across Consumer, Corporate, and Home Office segments. <br>
Display Segment, Customer_Status, Customer_Count, and Customer_Percentage. <br>
This will help identify which customer segments have the highest inactivity risk. <br>
Important: These are inactivity-based risk classifications, not confirmed churn events. The dataset does not contain an actual churn indicator.  


```sql
WITH DatasetMaxDate AS (
SELECT MAX(Order_Date) AS Reference_Date
FROM superstore_clean
),
CustomerSegmentRecency AS (
SELECT
s.Segment,
s.Customer_ID,
DATEDIFF(day, MAX(s.Order_Date), d.Reference_Date) AS Recency_Days
FROM superstore_clean AS s
CROSS JOIN DatasetMaxDate AS d
GROUP BY s.Segment, s.Customer_ID, d.Reference_Date
),
CustomerStatusTable AS (
SELECT
Segment,
Customer_ID,
CASE
WHEN Recency_Days <= 90 THEN 'Active'
WHEN Recency_Days <= 180 THEN 'At Risk'
WHEN Recency_Days <= 365 THEN 'High Risk'
ELSE 'Dormant'
END AS Customer_Status
FROM CustomerSegmentRecency
),
SegmentStatusCounts AS (
SELECT
Segment,
Customer_Status,
COUNT(DISTINCT Customer_ID) AS Customer_Count
FROM CustomerStatusTable
GROUP BY Segment, Customer_Status
)
SELECT
Segment,
Customer_Status,
Customer_Count,
CAST(
Customer_Count * 100.0
/ NULLIF(SUM(Customer_Count) OVER (PARTITION BY Segment), 0)
AS DECIMAL(10, 2)
) AS Customer_Percentage
FROM SegmentStatusCounts
ORDER BY Segment, Customer_Status
```

Task 38 — RFM Metrics <br>
Create an RFM table for every customer. <br>
Calculate: <br>
•	Recency: days since the customer's last purchase. <br>
•	Frequency: number of unique orders. <br>
•	Monetary: total Sales generated by the customer. <br>
Display Customer_ID, Customer_Name, Recency, Frequency, and Monetary. <br>

```sql
select
Customer_ID,
Customer_Name,
datediff(day,MAX(Order_Date),MAX(MAX(Order_Date)) OVER ()) as Recency_Days,
count(distinct Order_ID) as Frequency,
sum(sales) as Monetary
FROM superstore_clean
GROUP BY Customer_ID, Customer_Name
```

Task 39 — RFM Scoring <br>
Assign scores from 1 to 5 for each RFM metric using NTILE(5).  <br>
Requirements: <br>
•	Recency: customers with fewer days since their last purchase receive higher scores. <br>
•	Frequency: customers with more orders receive higher scores. <br>
•	Monetary: customers with higher total Sales receive higher scores. <br>
Display Customer_ID, Customer_Name, Recency, Frequency, Monetary, R_Score, F_Score, and M_Score. <br>

```sql
with RFM_table as (
select
Customer_ID,
Customer_Name,
datediff(day,MAX(Order_Date),MAX(MAX(Order_Date)) OVER ()) as Recency,
count(distinct Order_ID) as Frequency,
sum(sales) as Monetary
FROM superstore_clean
GROUP BY Customer_ID, Customer_Name)

select Customer_ID,
Customer_Name,
Recency,
Frequency,
Monetary,
ntile(5) over( order by Monetary asc,Customer_ID ASC) as M_Score,
ntile(5) over( order by Recency desc,Customer_ID ASC) as R_score,
ntile(5) over( order by Frequency asc,Customer_ID ASC) as F_score
from RFM_table
```

Task 40 — RFM Combined Score
Calculate the combined RFM Score for every customer by adding R_Score, F_Score, and M_Score.
Display Customer_ID, Customer_Name, R_Score, F_Score, M_Score, and RFM_Score.
Sort by RFM_Score descending.

```sql
with RFM_table as (
select
Customer_ID,
Customer_Name,
datediff(day,MAX(Order_Date),MAX(MAX(Order_Date)) OVER ()) as Recency,
count(distinct Order_ID) as Frequency,
sum(sales) as Monetary
FROM superstore_clean
GROUP BY Customer_ID, Customer_Name),
RFM_score_table as (

select Customer_ID,
Customer_Name,
Recency,
Frequency,
Monetary,
ntile(5) over( order by Monetary asc,Customer_ID ASC) as M_Score,
ntile(5) over( order by Recency desc,Customer_ID ASC) as R_score,
ntile(5) over( order by Frequency asc,Customer_ID ASC) as F_score
from RFM_table)
select Customer_ID,
Customer_Name,
M_score,
R_score,
F_score,
M_score + R_score + F_score as RFM_Score
from RFM_score_table
order by RFM_Score desc,customer_id asc
```

Task 41 — RFM Customer Segmentation <br>
Classify customers into the following groups using their RFM scores: <br>
Customer Segment	Conditions  <br>
Champions	R ≥ 4, F ≥ 4, M ≥ 4  <br>
Loyal Customers	F ≥ 4 and M ≥ 3   <br>
Potential Loyalists	R ≥ 4 and F between 2–3  <br>
New Customers	R ≥ 4 and F = 1  <br>
At Risk	R ≤ 2 and F ≥ 3  <br>
Hibernating	R ≤ 2 and F ≤ 2  <br>
Others	All remaining customers  <br>
Display Customer_ID, Customer_Name, R_Score, F_Score, M_Score, and RFM_Segment.  <br>
Apply the conditions in the listed order so overlapping rules are assigned consistently.  <br>

```sql
with RFM_table as (
select
Customer_ID,
Customer_Name,
datediff(day,MAX(Order_Date),MAX(MAX(Order_Date)) OVER ()) as Recency,
count(distinct Order_ID) as Frequency,
sum(sales) as Monetary
FROM superstore_clean
GROUP BY Customer_ID, Customer_Name),

RFM_score_table as (

select Customer_ID,
Customer_Name,
Recency,
Frequency,
Monetary,
ntile(5) over( order by Monetary asc,Customer_ID ASC) as M_Score,
ntile(5) over( order by Recency desc,Customer_ID ASC) as R_score,
ntile(5) over( order by Frequency asc,Customer_ID ASC) as F_score
from RFM_table
)

select customer_id,
customer_name,
M_score,
R_score,
F_score,
case
when R_score>=4 and M_Score>=4 and F_score>=4 then 'Champions'
when M_Score>=3 and F_score>=4 then 'Loyal Customers'
when R_score>=4 and F_score between 2 and 3  then 'Potential Loyalists'
when R_score>=4 and F_score=1 then 'New Customers'
when R_score<=2 and F_score>=3 then 'At Risk'
when R_score<=2 and F_score<=2 then 'Hibernating'
else 'Others'
end as Customer_Segment
from RFM_score_table
```

Task 42 — RFM Segment Performance  <br>
Analyze the performance of each RFM customer segment.  <br>
Display: <br>
•	RFM_Segment <br>
•	Customer_Count <br>
•	Average_Recency  <br>
•	Average_Frequency  <br>
•	Average_Monetary  <br>
•	Total_Sales  <br>
•	Total_Profit   <br>
Sort by Total_Sales descending.  <br>

```sql
WITH CustomerRFM AS (
SELECT
Customer_ID,
Customer_Name,
DATEDIFF(
DAY,
MAX(Order_Date),
MAX(MAX(Order_Date)) OVER ()
) AS Recency,
COUNT(DISTINCT Order_ID) AS Frequency,
SUM(Sales) AS Monetary,
SUM(Profit) AS Customer_Profit
FROM superstore_clean
GROUP BY Customer_ID, Customer_Name
),
RFMScores AS (
SELECT
Customer_ID,
Customer_Name,
Recency,
Frequency,
Monetary,
Customer_Profit,
NTILE(5) OVER (
ORDER BY Recency DESC, Customer_ID ASC
) AS R_Score,
NTILE(5) OVER (
ORDER BY Frequency ASC, Customer_ID ASC
) AS F_Score,
NTILE(5) OVER (
ORDER BY Monetary ASC, Customer_ID ASC
) AS M_Score
FROM CustomerRFM
),
RFMSegmented AS (
SELECT
Customer_ID,
Recency,
Frequency,
Monetary,
Customer_Profit,
CASE
WHEN R_Score >= 4 AND F_Score >= 4 AND M_Score >= 4
THEN 'Champions'
WHEN F_Score >= 4 AND M_Score >= 3
THEN 'Loyal Customers'
WHEN R_Score >= 4 AND F_Score BETWEEN 2 AND 3
THEN 'Potential Loyalists'
WHEN R_Score >= 4 AND F_Score = 1
THEN 'New Customers'
WHEN R_Score <= 2 AND F_Score >= 3
THEN 'At Risk'
WHEN R_Score <= 2 AND F_Score <= 2
THEN 'Hibernating'
ELSE 'Others'
END AS RFM_Segment
FROM RFMScores
)
SELECT
RFM_Segment,
COUNT(DISTINCT Customer_ID) AS Customer_Count,
CAST(AVG(CAST(Recency AS DECIMAL(10,2))) AS DECIMAL(10,2))
AS Average_Recency,
CAST(AVG(CAST(Frequency AS DECIMAL(10,2))) AS DECIMAL(10,2))
AS Average_Frequency,
CAST(AVG(Monetary) AS DECIMAL(18,2))
AS Average_Monetary,
CAST(SUM(Monetary) AS DECIMAL(18,2))
AS Total_Sales,
CAST(SUM(Customer_Profit) AS DECIMAL(18,2))
AS Total_Profit
FROM RFMSegmented
GROUP BY RFM_Segment
ORDER BY Total_Sales DESC
```
Task 43 — Top 10 RFM Customers  <br>
Identify the 10 highest-value customers based on RFM_Score.   <br>
Display Customer_ID, Customer_Name, Recency, Frequency, Monetary, R_Score, F_Score, M_Score, and RFM_Score.   <br>
Sort by RFM_Score descending, then Monetary descending.   <br>

```sql

WITH RFM_table AS (
SELECT
Customer_ID,
Customer_Name,
DATEDIFF(
DAY,
MAX(Order_Date),
MAX(MAX(Order_Date)) OVER ()
) AS Recency,
COUNT(DISTINCT Order_ID) AS Frequency,
SUM(Sales) AS Monetary
FROM superstore_clean
GROUP BY Customer_ID, Customer_Name
),
RFM_score_table AS (
SELECT
Customer_ID,
Customer_Name,
Recency,
Frequency,
Monetary,
NTILE(5) OVER (
ORDER BY Recency DESC, Customer_ID ASC
) AS R_Score,
NTILE(5) OVER (
ORDER BY Frequency ASC, Customer_ID ASC
) AS F_Score,
NTILE(5) OVER (
ORDER BY Monetary ASC, Customer_ID ASC
) AS M_Score
FROM RFM_table
),
RFM_Combined AS (
SELECT
*,
R_Score + F_Score + M_Score AS RFM_Score
FROM RFM_score_table
)
SELECT TOP (10)
Customer_ID,
Customer_Name,
Recency,
Frequency,
Monetary,
R_Score,
F_Score,
M_Score,
RFM_Score
FROM RFM_Combined
ORDER BY
RFM_Score DESC,
Monetary DESC,
Customer_ID ASC
```
## Key Business Insights

The analysis of 9,342 cleaned order-line records, 4,844 orders, and 793 unique customers revealed several important patterns in customer behavior, profitability, retention, and sales contribution.

### 1. High Customer Sales Do Not Always Translate into High Profitability

Customer revenue alone does not provide a complete picture of customer value.

- Sean Miller generated the highest customer sales at **$24,989.86**, but recorded a total loss of **-$1,994.04**.
- Tamara Chand generated **$18,916.47** in sales and the highest total profit among customers, at **$8,925.51**.
- Cindy Stewart generated $5,690.06 in sales but recorded a loss of **-$6,626.39**.
- Grant Thornton also demonstrated substantial sales of $9,351.21 while generating a loss of **-$4,108.66**.

These examples demonstrate that high-revenue customers are not necessarily profitable customers.

**Business Recommendation:**
- Evaluate customer performance using Sales, Profit, Profit Margin, and Order Frequency together.
- Investigate high-revenue customers with negative profit.
- Review discount levels, product mix, and shipping costs to identify potential sources of unprofitability.
- Develop customer-specific pricing and retention strategies based on profitability rather than sales volume alone.

### 2. Customer Acquisition Declined While Returning Customers Became More Important

New customer acquisition decreased considerably over the observed period.

| Year | New Customers | Active Customers | Returning Customers | Returning Customer Rate |
|---|---:|---:|---:|---:|
| 2014 | 585 | 585 | 0 | 0% |
| 2015 | 141 | 565 | 424 | 75.04% |
| 2016 | 55 | 627 | 572 | 91.23% |
| 2017 | 12 | 686 | 674 | 98.25% |

Key observations:
- New customer acquisition declined from 585 customers in 2014 to only 12 in 2017.
- The active customer base increased from 585 to 686.
- Returning customers represented 98.25% of active customers in 2017.

The business increasingly relied on existing customers rather than newly acquired customers.

**Business Recommendation:**
- Maintain customer retention and loyalty initiatives.
- Strengthen customer acquisition strategies to attract new customers.
- Introduce second-purchase incentives to encourage new customers to purchase again.
- Monitor acquisition and returning customer metrics separately to identify changes in customer growth.

### 3. Sales Are Not Highly Concentrated Among a Small Group of Customers

Customer sales contribution and Pareto analysis revealed relatively low customer concentration.

- The highest-revenue customer contributed approximately **1.14%** of total sales.
- The top 10 customers accounted for only **6.99%** of total sales.
- The top 20% of customers (159 customers) generated **48.42%** of total sales.

The Pareto analysis showed that cumulative sales contribution reached **80.04% at the 394th customer**, Nick Radford.

| Pareto Metric | Result |
|---|---:|
| Total Customers | 793 |
| Customers Required to Reach 80% Sales Contribution | 394 |
| Customer Share | 49.68% |
| Cumulative Sales Contribution | 80.04% |

This indicates that approximately half of the customer base generates 80% of total sales. Therefore, the dataset does not follow the traditional 80/20 Pareto distribution.

**Business Recommendation:**
- Avoid focusing retention efforts exclusively on a small group of top customers.
- Develop strategies for different customer value groups.
- Increase the purchasing frequency and average order value of medium-value customers.
- Continue monitoring customer concentration to identify potential changes in revenue dependency.

### 4. A Significant Share of Customers Is Inactive or at Risk

Customers were classified according to the number of days since their last purchase, using December 30, 2017, as the reference date.

| Customer Status | Customers | Percentage |
|---|---:|---:|
| Active | 429 | 54.10% |
| At Risk | 154 | 19.42% |
| High Risk | 104 | 13.11% |
| Dormant | 106 | 13.37% |
| **Total** | **793** | **100%** |

A total of **364 customers (45.90%)** were classified as At Risk, High Risk, or Dormant.

Segment-level inactivity analysis also revealed differences:

| Customer Segment | At Risk + High Risk + Dormant |
|---|---:|
| Consumer | 45.72% |
| Corporate | 44.49% |
| Home Office | 48.65% |

Home Office had the highest combined inactivity-risk share, while Consumer had the highest High Risk percentage.

**Business Recommendation:**
- Prioritize re-engagement campaigns for Home Office customers.
- Send personalized reminders and targeted offers to At Risk customers.
- Evaluate the historical profitability of Dormant customers before investing in win-back campaigns.
- Monitor High Risk Consumer customers separately.

*Note: These classifications represent inactivity-based risk categories, not confirmed customer churn. The dataset does not contain an explicit churn indicator.*

### 5. Loyal Customers Generate the Highest Total Sales and Profit, While Champions Have the Highest Average Customer Value

RFM analysis identified seven customer segments based on Recency, Frequency, and Monetary scores.

| RFM Segment | Customers | Avg. Recency (Days) | Avg. Frequency | Avg. Monetary | Total Sales | Total Profit |
|---|---:|---:|---:|---:|---:|---:|
| Loyal Customers | 165 | 104.42 | 8.38 | $3,819.34 | $630,190.52 | $84,746.79 |
| Champions | 100 | 25.73 | 9.18 | $5,079.78 | $507,978.20 | $59,648.81 |
| Potential Loyalists | 111 | 27.31 | 5.37 | $2,511.84 | $278,814.55 | $38,250.47 |
| Hibernating | 174 | 387.23 | 3.57 | $1,554.97 | $270,564.46 | $24,342.69 |
| Others | 122 | 68.51 | 5.57 | $2,140.99 | $261,200.33 | $20,645.12 |
| At Risk | 83 | 263.61 | 6.31 | $2,160.50 | $179,321.37 | $31,148.42 |
| New Customers | 38 | 25.76 | 3.24 | $1,486.69 | $56,494.10 | $11,914.68 |

Key observations:
- Loyal Customers generated the highest total sales and profit.
- Champions had the highest average Monetary value and purchase Frequency.
- Hibernating was the largest segment, with 174 customers.
- At Risk customers had an average Frequency of 6.31, indicating relatively frequent historical purchasing behavior despite their recent inactivity.
- New Customers represented the smallest segment, with 38 customers.

**Business Recommendation:**
- **Champions:** Maintain loyalty through VIP rewards, exclusive offers, and personalized experiences.
- **Loyal Customers:** Encourage continued purchasing through loyalty programs, cross-selling, and upselling.
- **Potential Loyalists:** Use targeted recommendations and repeat-purchase incentives.
- **New Customers:** Introduce welcome campaigns and second-purchase offers.
- **At Risk:** Launch personalized re-engagement campaigns.
- **Hibernating:** Prioritize win-back campaigns for customers with stronger historical profitability.
- **Others:** Monitor purchasing behavior and identify opportunities to improve customer engagement.

### 6. Consumer Is the Largest Customer Segment, While Home Office Has the Highest Average Profit per Order

Customer segment analysis revealed differences in customer contribution and purchasing value.

| Segment | Customers | Orders | Total Sales | Total Profit | Average Order Value | Avg. Profit per Order |
|---|---:|---:|---:|---:|---:|---:|
| Consumer | 409 | 2,487 | $1,094,943.34 | $126,080.54 | $440.27 | $50.70 |
| Corporate | 236 | 1,477 | $682,937.76 | $88,503.28 | $462.38 | $59.92 |
| Home Office | 148 | 880 | $406,682.44 | $56,113.14 | $462.14 | $63.76 |

Key observations:
- Consumer accounted for the largest customer base, sales, and total profit.
- Corporate had the highest Average Order Value.
- Home Office had the highest Average Profit per Order despite having the smallest customer base.

**Business Recommendation:**
- Maintain the Consumer segment's strong sales contribution through retention and repeat-purchase initiatives.
- Develop strategies to increase order value among Corporate customers.
- Explore opportunities to expand the Home Office customer base while maintaining its relatively high profit per order.

### 7. High Profit Margin Does Not Necessarily Mean High Customer Value

Customer-level profitability analysis showed that margin percentage alone can be misleading.

For example:
- Jenna Caffey had a profit margin of **47.53%**, but generated only $1,058.11 in sales.
- Tamara Chand had a similar margin of **47.18%**, but generated $18,916.47 in sales and $8,925.51 in profit.

**Business Recommendation:**
- Evaluate customer profitability using both absolute and relative measures.
- Consider Total Profit, Total Sales, and Profit Margin together.
- Avoid prioritizing customers based solely on high margin percentages.

### 8. Customer Product Preferences Are Distributed Across Three Categories

Based on each customer's highest-sales category, the distribution was:

| Dominant Sales Category | Customers | Percentage |
|---|---:|---:|
| Furniture | 291 | 36.70% |
| Office Supplies | 267 | 33.67% |
| Technology | 235 | 29.63% |
| **Total** | **793** | **100%** |

Furniture was the dominant sales category for the largest number of customers, followed by Office Supplies and Technology.

**Business Recommendation:**
- Use customer-level category preferences to support personalized product recommendations.
- Develop category-specific cross-selling campaigns.
- Recommend complementary products from other categories to increase customer order value.
- Analyze category preferences alongside customer profitability before designing promotional campaigns.

*Note: Dominant category is determined by each customer's highest total sales category, not by the number of units purchased.*

---

## Overall Business Recommendations

Based on the findings across customer-level, retention, profitability, and RFM analyses, the following actions are recommended:

1. **Improve Customer Profitability Monitoring:** Evaluate customers using revenue, profit, margin, and purchasing behavior rather than sales alone.

2. **Strengthen Customer Retention:** Maintain relationships with Loyal Customers and Champions while developing targeted re-engagement strategies for At Risk and Hibernating customers.

3. **Improve New Customer Acquisition:** Address the observed decline in new customer acquisition through targeted marketing and acquisition-channel analysis.

4. **Develop Segment-Specific Strategies:** Apply different marketing and retention strategies to Consumer, Corporate, and Home Office customers.

5. **Use RFM-Based Marketing:** Personalize campaigns according to customer purchasing recency, frequency, and monetary value.

6. **Optimize Customer Product Recommendations:** Use customers' dominant product categories to improve cross-selling and upselling opportunities.

7. **Monitor Customer Concentration:** Track sales contribution across customer groups instead of relying exclusively on a small number of top customers.

8. **Investigate Unprofitable Customer Relationships:** Review discounts, product mix, and shipping costs to identify potential opportunities to improve profitability.

## Conclusion

This Customer Analytics project demonstrates how SQL-based customer analysis can support better business decisions by identifying valuable customers, evaluating profitability, understanding purchasing behavior, and assessing inactivity-based retention risks.

The analysis revealed that high sales do not always translate into high profitability, returning customers became increasingly important over the observed period, and customer revenue was not concentrated among a small group of customers.

RFM segmentation further highlighted the importance of distinguishing between high-value active customers and customers who may require re-engagement.

Overall, the findings provide a data-driven foundation for improving customer retention, increasing customer value, optimizing marketing strategies, and supporting long-term business profitability.

## Power BI Dashboard

The Power BI dashboard consists of six interactive pages, each focusing on a different aspect of customer analytics. It helps evaluate customer value, profitability, acquisition, retention, behavioral segments, inactivity risk, and product category preferences.

---

### 1. Customer Overview

![Customer Overview](Customers_overview.png)

**Key Insights**

- The cleaned dataset contains **793 unique customers** and **4,844 orders**, generating **$2,184,563.54 in sales** and **$270,696.97 in profit**.
- The overall profit margin is **12.39%**, with an average order value of **$450.98**.
- Customer segments contribute differently to business performance:
  - Consumer generates the highest total sales and profit.
  - Home Office has the highest average profit per order at **$63.76**.
  - Corporate has the highest average order value at **$462.38**.
- The dashboard provides an overview of monthly sales trends and performance across product categories, customer segments, and regions.

**Business Recommendations**

- Monitor sales and profit trends regularly to identify changes in business performance.
- Maintain the Consumer segment as a major revenue contributor while exploring opportunities to grow Corporate and Home Office customers.
- Investigate which products and regions generate the strongest profit margins, not just the highest sales.
- Use the dashboard filters to compare performance across different years, regions, and customer segments.

---

### 2. Sales & Profitability

![Sales and Profitability](Sales_and_Profitability.png)

**Key Insights**

- Sean Miller is the highest-sales customer, contributing **$24,989.86** in sales, but has a negative total profit of **-$1,994.04**.
- Tamara Chand generates the highest customer-level profit at **$8,925.51**.
- The highest-sales customer contributes only **1.14%** of total sales, indicating that revenue is distributed across a broad customer base.
- The Pareto analysis shows that the top 20% of customers contribute **48.42%** of total sales.
- Approximately **49.68% of customers (394 out of 793)** are required to reach 80% of cumulative sales.
- The dataset does not follow the traditional 80/20 pattern: sales are less concentrated among a small group of customers.

**Business Recommendations**

- Evaluate customers using both sales and profitability instead of relying on revenue alone.
- Investigate high-sales customers with negative profit and review their discount levels, product mix, and order characteristics.
- Develop targeted strategies for profitable high-value customers to strengthen long-term relationships.
- Use the Pareto analysis to identify important customer groups, but avoid allocating resources based only on the assumption that 20% of customers generate 80% of revenue.

---

### 3. Acquisition & Retention

![Acquisition and Retention](Acquisition_and_Retention.png)

**Key Insights**

- The dataset contains **793 customers**, of whom **780 (98.36%)** are repeat customers and **13 (1.64%)** are one-time customers.
- New customer acquisition declined considerably over the observed period:
  - 2014: 585 new customers
  - 2015: 141 new customers
  - 2016: 55 new customers
  - 2017: 12 new customers
- Despite the decline in new customer acquisition, the active customer base increased from **585 in 2014 to 686 in 2017**.
- The returning customer rate increased from **75.04% in 2015 to 98.25% in 2017**.
- The business became increasingly dependent on its existing customer base.

**Business Recommendations**

- Strengthen customer acquisition activities to address the continuous decline in new customers.
- Maintain customer loyalty through personalized offers, relevant promotions, and consistent customer engagement.
- Identify successful acquisition channels and evaluate their contribution to attracting valuable customers.
- Monitor new and returning customers separately to balance customer acquisition and retention efforts.

*Note: Returning Customer Rate represents the share of active customers who had purchased in previous years. It is not a formal cohort retention rate.*

---

### 4. RFM Analysis

![RFM Analysis](RFM_Analysis.png)

**Key Insights**

- Customers were segmented using Recency, Frequency, and Monetary (RFM) analysis.
- The largest segment is **Hibernating Customers**, with **174 customers**.
- **Loyal Customers** represent 165 customers and generate the highest total sales (**$630,190.52**) and profit (**$84,746.79**) among all RFM segments.
- **Champions** consist of 100 customers and have the highest average monetary value (**$5,079.78**) and average purchase frequency (**9.18 orders**).
- **At Risk Customers** include 83 customers, with an average purchase frequency of **6.31 orders**. This suggests that some previously engaged customers have not purchased recently.
- Potential Loyalists account for 111 customers, representing an opportunity to develop stronger customer relationships.

**Business Recommendations**

- Reward Champions with exclusive benefits and personalized experiences to maintain their engagement.
- Focus on retaining Loyal Customers because they generate the highest total sales and profit.
- Develop targeted reactivation campaigns for At Risk Customers, particularly those with high historical purchase frequency or monetary value.
- Encourage Potential Loyalists to make additional purchases through relevant product recommendations and personalized offers.
- Evaluate Hibernating Customers based on their historical profitability before investing in reactivation campaigns.

---

### 5. Customer Inactivity & Risk

![Customer Inactivity and Risk](Customer_Inactivity_and_Risk.png)

**Key Insights**

- Based on the dataset reference date of December 30, 2017, customers were classified according to their purchase inactivity:
  - Active: 429 customers (54.10%)
  - At Risk: 154 customers (19.42%)
  - High Risk: 104 customers (13.11%)
  - Dormant: 106 customers (13.37%)
- **364 customers (45.90%)** fall into the At Risk, High Risk, or Dormant categories.
- Home Office has the highest combined share of non-active customers at **48.65%**.
- Consumer has the highest High Risk customer share at **13.94%**.
- Risk groups have different historical profitability levels, meaning inactivity alone does not indicate whether a customer is financially valuable.

**Business Recommendations**

- Prioritize At Risk customers with personalized engagement campaigns before they become dormant.
- Identify High Risk customers with strong historical sales or profit and offer relevant incentives to encourage repeat purchases.
- Develop targeted retention strategies for the Home Office segment, which has the highest combined non-active share.
- Evaluate Dormant customers based on their previous profitability before allocating reactivation resources.
- Monitor inactivity levels regularly to identify changes in customer engagement.

*Note: These categories represent inactivity-based risk classifications, not confirmed customer churn. The analysis uses December 30, 2017 as its reference date.*

---

### 6. Customer Preferences

![Customer Preferences](Customer_preferences.png)

**Key Insights**

- Furniture is the most preferred category, selected by **291 customers (36.70%)**.
- Office Supplies is preferred by **267 customers (33.67%)**, while Technology is preferred by **235 customers (29.63%)**.
- Customer preferences differ across segments:
  - Consumer: Furniture 154, Office Supplies 131, Technology 124.
  - Corporate: Furniture 88, Office Supplies 87, Technology 61.
  - Home Office: Furniture 49, Office Supplies 49, Technology 50.
- Consumer customers show the strongest preference for Furniture.
- Home Office customers have an almost evenly distributed preference across all three categories.
- The overall segment analysis shows that Consumer generates the highest total sales and profit, while Home Office has the highest average profit per order.

**Business Recommendations**

- Use customer category preferences to create personalized product recommendations and targeted marketing campaigns.
- Develop Furniture-focused campaigns for Consumer customers, while considering the balanced category preferences of Home Office customers.
- Explore opportunities to increase Technology purchases among Corporate customers.
- Combine category preferences with customer profitability to prioritize commercially valuable customer groups.
- Continue monitoring purchasing behavior because a customer's preferred category does not mean they purchase exclusively from that category.

---

**Power BI File**

The complete Power BI report is available in the repository:

**[Download Power BI Report](project_one.pbix)**


## Conclusion

This project demonstrates an end-to-end customer analytics workflow using SQL Server and Power BI, from data cleaning and validation to customer segmentation, profitability analysis, retention analysis, and interactive dashboard development.

The analysis highlights the importance of looking beyond total sales. Customer profitability, repeat purchasing behavior, inactivity, and product preferences provide additional insights that can support more effective business decisions.

The findings suggest that the business should strengthen customer retention, improve acquisition efforts, prioritize profitable customer relationships, and use customer preferences to support more personalized marketing strategies.




