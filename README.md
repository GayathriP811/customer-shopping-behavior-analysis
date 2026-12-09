# Customer Shopping Behavior Analysis

An end-to-end data analytics project analyzing 3,900 customer purchase records to identify customer spending patterns, purchasing trends, customer segments, and subscription preferences using Python, MySQL, and Power BI.

## Tools & Technologies
- Python (Pandas, NumPy)
- MySQL
- Power BI

## Dataset
- Total Records: 3,900
- Total Columns: 18
- Missing Values: 37 in the Review Rating column
- Dataset Source: https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset

## Project Workflow

### 1. Exploratory Data Analysis & Data Cleaning (Python)
- Loaded and explored the dataset using Pandas and NumPy.
- Identified 37 missing values in the `review_rating` column and handled them using the median rating of the corresponding product category.
- Standardized column names using the `snake_case` convention.
- Created new features: `age_group` and `purchase_frequency_days`.
- Examined the relationship between `discount_applied` and `promo_code_used` and removed the duplicate `promo_code_used` column.

### 2. Data Analysis Using MySQL
Performed SQL analysis to answer 10 business questions:

1. Revenue by Gender
2. High-Spending Discount Users
3. Top 5 Products by Rating
4. Shipping Type Comparison
5. Subscribers vs. Non-Subscribers
6. Discount-Dependent Products
7. Customer Segmentation (New, Returning, and Loyal)
8. Top 3 Products per Category
9. Repeat Buyers & Subscriptions
10. Revenue by Age Group

### 3. Dashboard Development Using Power BI
- Developed an interactive Power BI dashboard to visualize customer shopping behavior.
- Created KPI cards to display key business metrics.
- Used charts and visualizations to analyze customer demographics, purchasing trends, and product performance.
- Added interactive filters to explore different customer segments and shopping patterns.

## Key Dashboard Metrics
- Total Customers: 3.9K
- Average Purchase Amount: $59.76
- Average Review Rating: 3.75

## Key Business Insights

Customer Segmentation: Classified customers into New, Returning, and Loyal segments based on their previous purchase history to understand customer retention patterns.

-Subscription Analysis: Compared purchasing behavior and revenue contribution between subscribers and non-subscribers to identify opportunities for increasing subscription adoption.

-Purchase Trends: Analyzed revenue across different age groups, product categories, and shipping types to understand customer purchasing patterns and identify potential marketing opportunities.



## Business Recommendations
- Increase Subscription Adoption: Encourage customers to subscribe through exclusive discounts and membership benefits.
- Strengthen Customer Loyalty: Introduce reward programs and personalized offers to encourage repeat purchases.
- Optimize Discount Strategies: Evaluate discount effectiveness to improve sales while maintaining healthy profit margins.
- Improve Product Promotion: Focus marketing campaigns on highly rated and best-selling products.
- Implement Targeted Marketing: Target high-revenue customer age groups to improve customer engagement and sales conversions.

## Dashboard Preview

![Customer Shopping Behavior Dashboard](images/dashboard_overview.png)


## Project Files
- [Project Report](report/Customer_Shopping_Behavior_Analysis.docx)
- [SQL Queries](sql/business_queries.sql)
- [Python Notebook](notebooks/customer_shopping_analysis.ipynb)
- [Power BI Dashboard](powerbi/Customer_Shopping_Behavior.pbix)

