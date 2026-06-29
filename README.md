🛒 Customer Shopping Behavior Analysis
📌 Project Overview

This project analyzes customer shopping behavior using a dataset containing 3,900 customer purchase records. The objective is to discover actionable business insights by analyzing customer demographics, purchasing patterns, product preferences, subscription behavior, and sales trends using Python, PostgreSQL, and Power BI. The project demonstrates an end-to-end data analytics workflow—from data cleaning to dashboard creation.

🎯 Project Objectives
Analyze customer purchasing behavior.
Identify high-value customer segments.
Discover product and category trends.
Evaluate the impact of discounts and subscriptions.
Build an interactive dashboard for business decision-making.
Provide data-driven business recommendations.
📂 Dataset Information
Feature	Details
Dataset Size	3,900 Records
Columns	18
Domain	Retail / E-commerce
Missing Values	37 values in Review Rating
Data Source	Customer Shopping Behavior Dataset
Key Attributes
Customer ID
Age
Gender
Location
Item Purchased
Category
Purchase Amount
Season
Size
Color
Subscription Status
Discount Applied
Shipping Type
Previous Purchases
Review Rating
Frequency of Purchases

🐍 Python Data Preprocessing

The dataset was cleaned and transformed using Python.

Tasks Performed
Imported dataset using Pandas
Exploratory Data Analysis (EDA)
Checked data types and summary statistics
Handled missing values using median imputation
Converted column names into snake_case
Created Age Group feature
Generated Purchase Frequency feature
Removed redundant columns
Connected Python with PostgreSQL
Loaded cleaned dataset into PostgreSQL

Libraries Used

Pandas
NumPy
Matplotlib
Seaborn
SQLAlchemy
Psycopg2

🗄️ SQL Business Analysis

The cleaned data was analyzed in PostgreSQL to answer important business questions.

Business Questions Solved
Revenue Analysis
Revenue by Gender
Revenue by Age Group
Subscribers vs Non-Subscribers Revenue
Customer Analysis
High Spending Customers
Customer Segmentation
Repeat Buyers Analysis
Product Analysis
Top 5 Highest Rated Products
Top 3 Products in Every Category
Discount-Dependent Products
Purchase Behavior
Shipping Type Comparison
Subscription Analysis
Discount Usage Analysis

📊 Power BI Dashboard

An interactive Power BI dashboard was developed to visualize key business insights.

Dashboard Highlights
Total Revenue
Customer Distribution
Revenue by Gender
Revenue by Age Group
Product Category Performance
Subscription Analysis
Customer Segmentation
Shipping Type Comparison
Discount Analysis

💡 Business Recommendations

Based on the analysis, the following recommendations were made:

Increase subscriber benefits to improve customer retention.
Introduce loyalty programs for repeat customers.
Optimize discount strategies to balance profitability and sales.
Promote highly-rated products in marketing campaigns.
Target high-revenue customer age groups using personalized marketing.

🛠️ Tech Stack
Technology	Purpose
Python	Data Cleaning & EDA
Pandas	Data Manipulation
PostgreSQL	SQL Analysis
Power BI	Dashboard & Visualization
SQLAlchemy	Database Connection
Git & GitHub	Version Control
📁 Project Structure
Customer-Shopping-Behavior-Analysis/
│
├── Dataset/
│   └── customer_shopping_behavior.csv
│
├── Python/
│   ├── Data_Cleaning.ipynb
│   └── EDA.ipynb
│
├── SQL/
│   └── business_queries.sql
│
├── Dashboard/
│   ├── Customer_Shopping_Dashboard.pbix
│   └── Dashboard.png
│
├── Documentation/
│   └── Project_Report.pdf
│
├── README.md
└── requirements.txt
📈 Project Workflow
Dataset
     │
     ▼
Data Cleaning (Python)
     │
     ▼
Feature Engineering
     │
     ▼
PostgreSQL Database
     │
     ▼
SQL Business Analysis
     │
     ▼
Power BI Dashboard
     │
     ▼
Business Insights & Recommendations


🚀 Key Skills Demonstrated
Data Cleaning
Exploratory Data Analysis (EDA)
Feature Engineering
SQL Query Writing
Window Functions
Common Table Expressions (CTEs)
Business Analytics
Data Visualization
Dashboard Design
Business Intelligence
Data Storytelling



Krishn Kundan Bhardwaj
B.Tech – CSE (Data Science)
Data Analytics | SQL | Python | Power BI | PostgreSQL
Passionate about Business Intelligence and Data-Driven Decision Making
