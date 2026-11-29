# Retail Sales Analysis | Python, SQL & Power BI

## Project Overview
This project analyzes online retail transaction data to understand sales performance, product performance, customer purchasing behaviour, and revenue trends.

Python was used for data cleaning and exploratory data analysis, SQL for business queries, and Power BI for dashboard development.

## Project Objectives
- Analyze overall sales and revenue.
- Identify top-performing products.
- Understand country-wise revenue distribution.
- Analyze monthly sales trends.
- Identify high-value customers.
- Build a Power BI dashboard for business reporting.

## Tools & Technologies
- **Python:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **SQL:** SQLite
- **Dashboard:** Microsoft Power BI
- **Environment:** Jupyter Notebook

## Dataset
**Online Retail Dataset – UCI Machine Learning Repository**

Source: https://archive.ics.uci.edu/dataset/352/online+retail

The dataset contains online retail transactions, including invoice numbers, product descriptions, quantities, prices, customer IDs, invoice dates, and countries.

## Project Workflow

### 1. Data Loading
- Imported the Excel dataset using Pandas.
- Inspected dataset dimensions, columns, and data types.

### 2. Data Cleaning
- Removed duplicate records.
- Excluded cancelled invoices.
- Removed transactions with non-positive quantities.
- Removed transactions with non-positive unit prices.
- Created a Revenue column using Quantity × UnitPrice.
- Retained missing CustomerID records for general sales analysis.

### 3. Exploratory Data Analysis
- Monthly revenue trend analysis.
- Country-wise revenue analysis.
- Top 10 products by revenue.
- Customer purchasing analysis.
- Total revenue, orders, products, and customer metrics.

### 4. SQL Analysis
Used SQLite to perform:
- Revenue analysis by country.
- Top product analysis.
- Monthly revenue analysis.
- Top customer analysis.

### 5. Power BI Dashboard
Created a dashboard containing:
- Total Revenue
- Total Orders
- Total Customers
- Monthly Sales Trend
- Top 10 Products by Revenue
- Revenue by Country

## Key Project Results

| Metric | Result |
|---|---:|
| Total Revenue | £10,642,110.80 |
| Total Orders | 19,960 |
| Total Products | 3,922 |
| Total Customers | 4,338 |
| Total Countries | 38 |

## Project Structure

```text
Retail-Sales-Analysis/
│
├── dashboard/
│   └── Retail_Sales_Analysis.pbix
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── 01_Retail_Sales_Analysis.ipynb
│
├── sql/
├── visuals/
└── README.md
```

## How to Run

1. Clone this repository.
2. Download the Online Retail dataset from the UCI repository.
3. Place `Online Retail.xlsx` inside `data/raw/`.
4. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

5. Open Jupyter Notebook:

```bash
jupyter notebook
```

6. Run `01_Retail_Sales_Analysis.ipynb`.
7. Open the Power BI file using Microsoft Power BI Desktop.

## Learning Outcomes
- Data cleaning and preprocessing using Python.
- Exploratory data analysis.
- SQL queries for business analysis.
- Data visualization and dashboard development.
- Converting raw data into business insights.

## Author
**Aditya**
