# Retail Sales & Customer Insights Pipeline

A complete end-to-end data analytics and ETL project using **Python**, **SQL**, and **Power BI**. This project processes retail sales data, cleans and transforms it, loads it into a database, performs EDA, creates analytical features, and builds a dashboard.

---

## 📂 Project Structure

```
airbnb-data-pipeline/
│
├── data/
│   ├── customers.csv
│   ├── orders.csv
│   ├── products.csv
│   ├── clean_customers.csv
│   ├── clean_orders.csv
│   ├── clean_products.csv
│
├── sql/
│   └── create_tables.sql
│
├── dags/
│   └── etl_script.py
│
├── eda/
│   └── eda_script.py
│
├── dashboard/
│   └── dashboard_steps.md
│
├── requirements.txt
└── README.md
```

---

## 📘 1. Dataset

This project uses the **Superstore dataset**.
Files generated:

* Customers table
* Orders table
* Products table

---

## 🛠 2. ETL Pipeline

The ETL pipeline performs:

* Data loading
* Cleaning (remove duplicates, fix dates, standardize columns)
* Feature engineering (Profit Margin, Discount Levels)
* Export cleaned datasets
* Load into SQL using SQLAlchemy

Run the ETL script:

```bash
python etl_script.py
```

---

## 🧪 3. SQL Analysis

Example SQL queries include:

* Top customers
* Monthly sales trends
* Category-wise profit
* Order-level profitability

SQL schema is inside:

```
sql/create_tables.sql
```

---

## 📊 4. Exploratory Data Analysis

Using **Matplotlib**, **Pandas**, and **Seaborn**:

* Sales distribution
* Profit vs discount relationship
* Monthly sales trend
* Category profit analysis
* Outlier detection

Run:

```bash
python eda_script.py
```

---

## 📈 5. Power BI Dashboard

Dashboard includes:

* KPI cards (Sales, Profit, Margin)
* Monthly sales performance
* Category-wise profitability
* Customer lifetime value
* Geographic sales map

Steps located in:

```
dashboard/dashboard_steps.md
```

---

## 📦 6. Requirements

```
pandas
numpy
sqlalchemy
pymysql
matplotlib
seaborn
```

---

## 🚀 7. How to Run the Project

```
1. Clone repo
2. Install dependencies
3. Run ETL pipeline
4. Load data to SQL
5. Run EDA
6. Build dashboard
```

---

## 🤝 Contributions

All contributions are welcome.

---

