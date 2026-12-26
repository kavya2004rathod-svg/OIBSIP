# Oasis Infobyte Internship — Retail Sales EDA

## Project Overview

This project was completed as part of the Oasis Infobyte Data Analytics Internship, Level 1, Task 1.

The objective is to analyze retail sales data to understand sales trends, customer demographics, and product category performance.

## Dataset

The dataset contains 1,000 retail transactions with information about dates, customers, gender, age, product categories, quantities, unit prices, and total transaction amounts.

Source: [Retail Sales Dataset](https://github.com/Naseerahmadtaraki/RetailSotreDataset)

## Tools Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## Analysis Performed

- Data inspection and data quality checks
- Descriptive statistics
- Monthly and quarterly sales trends
- Gender distribution and age-group analysis
- Revenue comparison by product category
- Correlation heatmap
- Average transaction amount comparison by gender
- Business insights and recommendations

## Key Findings

- May 2023 had the highest monthly sales at 53,150.
- Q4 2023 had the highest sales among complete quarters at 126,190.
- Electronics generated the highest category revenue at 156,905.
- Clothing had the highest number of transactions, with 351 records.
- The 46–55 age group had the most transactions, with 229 records.
- Female transactions represented 51% of records and male transactions 49%.

Monetary values are reported in the dataset's units because the currency is not specified.

## Business Recommendations

1. Investigate slower sales periods and test targeted promotions.
2. Monitor demand and inventory in Electronics and Clothing.
3. Test marketing campaigns for different age groups.
4. Investigate high-value transactions for potential product bundles or upselling.
5. Track sales trends regularly using complete months and quarters.

## Dataset Limitations

The dataset does not include individual product names or product IDs, so the top 10 individual best-selling products cannot be identified. This project compares product categories instead.

The dataset ends in January 2024, making January 2024 and Q1 2024 incomplete periods. The currency is also unspecified.

## Conclusion

This project demonstrates how Python-based analysis and visualization can help explore retail sales performance, customer demographics, and product category trends.

**Internship:** Oasis Infobyte Data Analytics Internship  
**Task:** Level 1 — Task 1: Retail Sales EDA






## Task 2: Data Cleaning

**Internship:** Oasis Infobyte Data Analytics Internship  
**Level:** Level 1  
**Task:** Task 3 — Cleaning Data

### Project Overview
This project focuses on cleaning and preparing the Titanic dataset using Python and Pandas.

### Steps Performed
- Inspected the dataset structure, data types, missing values, and duplicate rows.
- Removed duplicate rows.
- Filled missing age values using the median.
- Filled missing embarkation values using the mode.
- Dropped the `deck` column because it contained a high percentage of missing values.
- Identified potential outliers in age and fare using the IQR method and visualized them with box plots.
- Standardized text values and checked data types.
- Compared the dataset before and after cleaning.

### Results
- Original dataset: 891 rows and 15 columns.
- Cleaned dataset: 780 rows and 14 columns.
- Missing values after cleaning: 0.
- Duplicate rows after cleaning: 0.

Potential outliers were retained because they may represent valid observations.

### Files
- `Kavya_N_Y_Task2.ipynb` — notebook containing the cleaning process.
- `titanic_cleaned.csv` — cleaned dataset.

### Conclusion
The project demonstrates how data cleaning improves dataset consistency and prepares data for further analysis. Some limitations remain: removing duplicate rows may remove distinct records with identical values, and filling missing values can affect later analysis.





## Level 1 — Task 2: Customer Segmentation Analysis

### Project Overview
This project uses the Mall Customers dataset to group customers according to their annual income and spending score.

### Tools and Technologies
- Python
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- K-Means Clustering

### Steps Performed
1. Loaded and explored the customer dataset.
2. Checked for missing values and duplicate records.
3. Performed exploratory data analysis and visualised customer characteristics.
4. Standardised annual income and spending score using `StandardScaler`.
5. Used the Elbow Method to help select the number of clusters.
6. Applied K-Means clustering with five clusters.
7. Visualised the customer segments and cluster centres.
8. Created a bar chart showing the number of customers in each cluster.
9. Generated a summary of customer counts, average age, annual income, and spending score.

### Conclusion
The analysis identified five customer segments with different income and spending patterns. These segments can help businesses better understand customer behaviour and develop targeted marketing strategies.

### Project Files
- `Kavya_N_Y_Task3_Customer_Segmentation.ipynb`
- `Kavya_N_Y_Task3_Customer_Segmentation.csv`
- `Kavya_N_Y_Task3_Cluster_Summary.csv`
