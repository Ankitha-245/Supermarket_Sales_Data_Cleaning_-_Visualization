# Supermarket_Sales_Data_Cleaning_-_Visualization
Data cleaning, analysis and visualization of supermarket sales data using Python.

## Introduction

The Supermarket Sales Data Cleaning & Visualization project was completed as part of my internship to gain practical experience in data preprocessing, data analysis, and data visualization using Python.

The project focuses on working with a raw supermarket sales dataset and transforming it into a clean and meaningful dataset suitable for analysis.

The complete process includes data inspection, handling missing values, duplicate detection, text cleaning, date cleaning, outlier analysis, calculation validation, exploratory data analysis, visualization, and identification of key business insights.

---

## Objectives

The main objectives of this project are:

- To understand and inspect the supermarket sales dataset.
- To identify and handle missing values.
- To detect duplicate records.
- To clean and standardize text data.
- To clean and convert date values into the correct format.
- To identify and analyze outliers.
- To validate numerical and calculated values.
- To perform exploratory data analysis.
- To create meaningful data visualizations.
- To identify sales patterns and trends.
- To generate useful business insights from the data.
- To prepare a professional internship report.

---

## Tools and Technologies

The following tools and technologies were used:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

---

## Dataset Description

The dataset contains supermarket sales transaction records.

It consists of 300 records and 14 columns.

The dataset contains information about:

- Customer transactions
- Product categories
- Product prices
- Quantity purchased
- Tax
- Total sales
- Customer type
- Gender
- Payment methods
- Customer ratings
- Branch and city information
- Transaction dates

### Dataset Columns

| Column | Description |
|---|---|
| Invoice_ID | Unique identification number of each transaction |
| Date | Date of the transaction |
| Branch | Supermarket branch |
| City | City where the transaction occurred |
| Customer_Type | Type of customer |
| Gender | Gender of the customer |
| Product_Line | Category of the purchased product |
| Product | Name of the purchased product |
| Unit_Price | Price of one unit of the product |
| Quantity | Number of units purchased |
| Tax_5pct | Tax amount calculated at 5% |
| Total | Total transaction amount |
| Payment | Payment method used |
| Rating | Customer rating |

---

## Dataset Files

### Raw Dataset

**File:** `supermarket_sales_raw.csv`

This file contains the original supermarket sales data before cleaning and preprocessing.

### Cleaned Dataset

**File:** `supermarket_sales_cleaned.csv`

This file contains the cleaned and processed dataset used for further analysis and visualization.

---

## Methodology

The project was completed using the following data analysis workflow:

```text
Raw Dataset
     ↓
Data Inspection
     ↓
Missing Value Handling
     ↓
Duplicate Detection
     ↓
Text Cleaning
     ↓
Date Cleaning
     ↓
Outlier Analysis
     ↓
Calculation Validation
     ↓
Exploratory Data Analysis
     ↓
Data Visualization
     ↓
Results and Insights
     ↓
Final Report

Step 1: Data Inspection

The raw dataset was loaded using Pandas and inspected to understand its structure, number of rows, number of columns, column names, and data types.

Step 2: Missing Value Handling

The dataset was checked for missing values using Pandas. Missing values were identified and handled appropriately during the preprocessing stage.

Step 3: Duplicate Detection

The dataset was checked for duplicate rows. Duplicate records were identified and handled to prevent repeated information from affecting the analysis.

Step 4: Text Cleaning

Categorical and text columns were checked for inconsistent formatting, unnecessary spaces, and inconsistent values. Text values were standardized where required.

Step 5: Date Cleaning

The Date column was converted into a proper datetime format. This allowed the data to be used for time-based analysis and visualization.

Step 6: Outlier Analysis

Numerical columns such as Unit Price, Quantity, Tax, Total, and Rating were analyzed to identify unusual values and understand the distribution of the data.

Step 7: Calculation Validation

Calculated values such as tax and total sales were checked to ensure consistency and accuracy before performing the final analysis.

Step 8: Exploratory Data Analysis

The cleaned dataset was analyzed to understand sales performance, customer behavior, product performance, payment methods, and sales trends.

Step 9: Data Visualization

Different graphs and charts were created using Matplotlib and Seaborn to present important patterns and findings clearly.

Step 10: Results and Insights

The analysis and visualizations were used to identify important findings related to supermarket sales and customer behavior.

Data Cleaning

Data cleaning was performed to improve the quality and reliability of the dataset.

Missing Values

The dataset was checked for missing values in all columns. Missing values were identified and handled appropriately.

The Date column contained missing values and was processed during the date-cleaning stage.

Duplicate Records

The dataset was checked for duplicate rows. Duplicate records were identified and removed or handled where necessary.

Text Cleaning

Text-based columns were checked for unnecessary spaces and inconsistent formatting. The values were standardized to maintain consistency.

Date Cleaning

The Date column was converted into a datetime format so that time-based analysis could be performed correctly.

Outlier Analysis

Numerical columns were examined for unusual or extreme values using statistical analysis and visualization techniques.

Data Validation

Important numerical calculations such as tax and total sales were checked to ensure that the dataset was suitable for analysis.

Exploratory Data Analysis

Exploratory Data Analysis was performed on the cleaned dataset to understand the major characteristics and patterns in the supermarket sales data.

The analysis included:

Total revenue analysis
Average transaction value
Total quantity sold
Product-line performance
City-wise sales analysis
Payment-method analysis
Customer-type analysis
Monthly revenue analysis
Product quantity analysis
Customer rating analysis
Data Visualization

Different visualizations were created to represent the important findings from the dataset.

Revenue by Product Line

A comparison of revenue generated by different product categories was performed to understand which product lines contributed more to overall sales.

Revenue by City

Sales performance was compared across different cities to identify differences in revenue between locations.

Revenue by Payment Method

Payment methods were analyzed to understand customer payment preferences and their contribution to sales.

Revenue by Customer Type

Revenue was compared between different customer types to understand their contribution to overall sales.

Monthly Revenue Trend

Monthly revenue was analyzed to identify changes and trends in sales over time.

Product Quantity Analysis

Product quantity was analyzed to identify products or product categories with higher sales volume.

Customer Rating Analysis

Customer ratings were analyzed to understand the distribution of customer satisfaction levels.

Results

The analysis was used to determine important supermarket sales metrics, including:

Total revenue
Average transaction value
Total quantity sold
Number of transactions
Revenue by product line
Revenue by city
Revenue by payment method
Revenue by customer type
Monthly revenue trends
Product quantity performance
Customer rating distribution

The detailed numerical results and graphs are available in the Python notebook and final internship report.

Key Insights

The analysis produced several useful insights from the supermarket sales data:

Sales performance varies across different product lines.
Different cities contribute different amounts to overall revenue.
Customers use multiple payment methods for their purchases.
Customer types contribute differently to total sales.
Sales trends can be studied across different time periods.
Product quantity analysis helps identify products with higher demand.
Customer ratings provide an indication of customer satisfaction.
Data cleaning improves the reliability and accuracy of the analysis.
Visualizations make sales patterns easier to understand.
The analysis can help businesses understand customer behavior and sales performance.
Project Deliverables

The project includes the following deliverables:

Raw supermarket sales dataset.
Cleaned supermarket sales dataset.
Python data-cleaning and visualization notebook.
Final internship project report in PDF format.
Requirements file containing the required Python libraries.
GitHub repository containing all project files and documentation.
Project Structure

The GitHub repository contains the following files:

Supermarket_Sales_Data_Cleaning_-_Visualization/
│
├── README.md
│
├── Supermarket_Sales_Data_Cleaning_&_Visualization.ipynb
│
├── Supermarket_Sales_Internship_Final_Report.pdf
│
├── requirements.txt
│
├── supermarket_sales_cleaned.csv
│
└── supermarket_sales_raw.csv

### Author

Ankitha
