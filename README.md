# Customer-Trend-Analysis-PROJECT
Understanding customer behavior is crucial for businesses to make data-driven decisions. This project focuses on analyzing **customer shopping trends** using a structured analytics pipeline involving **Python, SQL, and Power BI**. It transforms raw transactional data into meaningful insights that help identify spending patterns, customer segments, and revenue drivers.

This project demonstrates an **end-to-end data analytics workflow**, similar to real-world business analytics tasks.

---

## Features

### Data Cleaning & Exploration (Python)

* Uses Python to clean, preprocess, and explore raw customer shopping data
* Handles missing values, inconsistencies, and data formatting
* Performs exploratory data analysis (EDA) to uncover initial trends

### SQL-Based Business Analysis

* Stores cleaned data in a relational database
* Executes structured SQL queries to answer key business questions
* Analyzes customer segments, revenue distribution, and purchasing behavior

### Interactive Power BI Dashboard

* Visualizes insights through dynamic charts and filters
* Enables stakeholder-friendly interpretation of customer trends
* Allows category-wise, payment-method-wise, and demographic analysis

---

## Tech Stack

* **Programming Language:** Python 3.x
* **Data Analysis:** Pandas, NumPy
* **Visualization (Python):** Matplotlib, Seaborn
* **Database & Querying:** SQL
* **Dashboard & Reporting:** Power BI
* **Development Environment:** Jupyter Notebook

---

## Project Structure

```
customer-trends-data-analysis-SQL-Python-PowerBI/
│
├── customer_shopping_behavior.csv
│   └── Raw customer transaction dataset
│
├── Customer_Shopping_Behavior_Analysis.ipynb
│   └── Python notebook for data cleaning and EDA
│
├── customer_behavior_sql_queries.sql
│   └── SQL queries for business insights
│
├── customer_behavior_dashboard.pbix
│   └── Interactive Power BI dashboard
│
└── README.md
    └── Project documentation
```

---

## Dataset Overview

The dataset contains customer shopping information such as:

* Customer demographics
* Product categories
* Purchase amounts
* Payment methods
* Discounts and offers
* Purchase frequency

This data is used to analyze **customer preferences, spending habits, and revenue patterns**.

---

## Project Workflow

### 1️⃣ Data Preparation (Python)

* Load CSV data using Pandas
* Clean and preprocess the dataset
* Perform exploratory data analysis
* Prepare data for SQL querying

### 2️⃣ SQL Analysis

* Import cleaned data into a SQL database
* Run analytical queries to derive insights such as:

  * Top-performing product categories
  * High-value customer segments
  * Revenue trends
  * Preferred payment methods

### 3️⃣ Dashboard Visualization (Power BI)

* Build interactive dashboards
* Apply slicers and filters for dynamic analysis
* Present insights in a business-friendly format

---

## Key Insights

* Identification of high-revenue product categories
* Clear customer segmentation based on spending behavior
* Analysis of popular payment methods
* Trends in discounts and purchase frequency

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/MahathiVarikuti/Customer-Trend-Analysis-PROJECT.git
cd Customer-Trend-Analysis-PROJECT
```

### 2. Run the Python Notebook

* Open `Customer_Trend_Analysis.ipynb`
* Execute all cells sequentially

### 3. Execute SQL Queries

* Import the cleaned dataset into your SQL database
* Run `customer_behavior_sql.sql`

### 4. View the Dashboard

* Open `customer_behavior_dashboard.pbix` using **Power BI Desktop**

---

## Use Cases

* Data Analyst / Business Analyst portfolio project
* Customer behavior analysis
* SQL and Power BI practice
* Business decision support

---

## Future Improvements

* Predictive analytics (customer lifetime value, churn)
* Automated ETL pipeline
* Real-time dashboard updates
* Advanced SQL analytics and optimization

---

**Note**
This project is intended for learning and portfolio purposes and demonstrates how data analytics tools can be applied to real-world customer behavior analysis.

---
