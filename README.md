# 📊 Exploratory Data Analysis

## 📌 Objective

This project performs an **Exploratory Data Analysis (EDA)** on the Restaurant Branch Performance Dataset using Python and Pandas. The goal is to understand the patterns, trends, and relationships between important restaurant performance factors.

The analysis focuses on customers, revenue, profit, marketing spend, staff count, delivery time, customer ratings, branches, regions, store types, and promotions.

## 🛠️ Technologies Used

* 🐍 Python
* 🐼 Pandas
* 🔢 NumPy
* 📊 Matplotlib
* 📈 Seaborn
* 📓 Jupyter Notebook / Google Colab

## 📂 Dataset

The dataset contains restaurant branch performance data with information related to:

* Branch and region
* Store type
* Staff count
* Marketing spend
* Number of customers and orders
* Average bill
* Revenue and profit
* Food and operating costs
* Average delivery time
* Customer ratings
* Promotions and weather conditions

## 🔍 EDA Performed

### 1. 📊 Data Overview

* Checked dataset shape
* Examined column names and data types
* Displayed the first few records

### 2. 🧹 Data Quality Checks

* Checked for missing values
* Handled missing values in the `Promotion` column
* Checked for duplicate records

### 3. 📈 Summary Statistics

* Calculated mean, minimum, maximum, and standard deviation
* Performed descriptive analysis of numerical variables

### 4. 📉 Distribution Analysis

* Created histograms to understand data distributions
* Used boxplots to examine data spread and potential outliers

### 5. 🏢 Performance Analysis

* Compared performance across different branches
* Compared revenue and profit across regions
* Analyzed performance by store type

### 6. 🔗 Relationship Analysis

The following relationships were explored:

* Marketing Spend vs Customers
* Customers vs Revenue
* Revenue vs Profit
* Average Delivery Time vs Customer Rating

### 7. 🎯 Promotion Analysis

* Compared customers, revenue, and profit across different promotion types

### 8. 🔥 Correlation Analysis

* Created a Pearson correlation matrix
* Visualized correlations using a heatmap
* Identified variables most strongly related to profit and customer ratings

## 💡 Key Insights

* Store type plays an important role in determining customer volume, revenue, and profit.
* Restaurant performance varies across different branches and regions.
* The number of customers and orders shows a strong positive relationship.
* Higher revenue is generally associated with higher profit.
* Marketing spend can be analyzed to evaluate its relationship with customer volume and business performance.
* Delivery time may influence customer satisfaction and ratings.
* Different promotional strategies can have different effects on customers, revenue, and profit.
* Correlation analysis helps identify meaningful relationships between important numerical variables.

## 📌 Conclusion

This project uses exploratory data analysis to understand the factors affecting restaurant branch performance. By analyzing financial, operational, customer, and service-related variables, the project identifies useful patterns and relationships that can support better business decisions related to marketing, staffing, store operations, promotions, and customer satisfaction.
