customer_behaviour
Data analtytics project showcasing user behavuour using python , sql and power bi
🛍️ Customer Behaviour Analysis & Data Pipeline

<p align="center">
  <b>End-to-End Data Analytics Project using Python, SQL Server & Power BI</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-blue?style=for-the-badge&logo=python">
  <img src="https://img.shields.io/badge/SQL%20Server-Database-red?style=for-the-badge&logo=microsoftsqlserver">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-yellow?style=for-the-badge&logo=powerbi">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge">
</p>

---

 Project Overview

This project analyzes customer shopping behavior by building a complete **data pipeline**:

➡️ Raw Data → Cleaning (Python) → Storage (SQL Server) → Visualization (Power BI)

 Key Highlights

* 🔄 Built an **ETL pipeline** using Python → SQL Server
* 🧠 Performed **customer segmentation & behavioral analysis**
* 📊 Created an **interactive Power BI dashboard**
* ⚡ Used advanced SQL (CTE, Window Functions, Aggregations)

 Tech Stack

| Tool                   | Purpose                             |
| ---------------------- | ----------------------------------- |
| Python (Pandas, NumPy) | Data Cleaning & Feature Engineering |
| SQL Server (SSMS)      | Data Storage & Querying             |
| Power BI               | Dashboard & Visualization           |
| VS Code                | Development                         |

 Project Structure

```bash
├── data/
│   ├── customer_shopping_behavior.csv
│   └── customer_data_updated.csv
├── sql/
│   └── customer analysis query.sql
├── dashboard/
│   └── Customer_behaviour_dashboard.pbix
├── README.md

 '''
 Workflow

### 🧹 Data Cleaning (Python)

* Handled missing values
* Standardized column names
* Created new features:

  * `age_group`
  * `purchase_frequency_days`

---

### 🗄️ Data Integration (Python → SQL Server)

* Connected using SQLAlchemy + pyodbc
* Loaded data into:

```
customer_data
```

---

 📊 SQL Analysis

* Customer segmentation (New / Returning / Loyal)
* Revenue & spending behavior
* Discount analysis
* Top-performing products per category

---

📈 Power BI Dashboard Insights

 KPI Metrics

* **Average Purchase Amount:** $59.76
* **Average Review Rating:** 3.75
* **Total Customers:** 3.9K

---

 🔹 Subscription Distribution

* **No Subscription:** 73%
* **Subscribed:** 27%

👉 Majority of users are non-subscribed

---



🔹 Filters (Interactive Dashboard)

* Subscription Status
* Gender
* Category
* Shipping Type

👉 Enables dynamic analysis across multiple dimensions

---

## 📊 Key Insights

* 👕 Clothing category dominates both revenue and sales
* 👥 Majority (73%) customers are non-subscribed
* 💰 Young adults generate the highest revenue and sales
* 📈 Sales distribution is consistent across age groups
* 🎯 Subscription segment is smaller but valuable for targeted marketing

---

## ⚙️ How to Run

### 1. Clone repository

```bash
git clone <your-repo-link>
```

### 2. Load dataset

```python
import pandas as pd
df = pd.read_csv('data/customer_shopping_behavior.csv')
```

### 3. Connect to SQL Server

```python
from sqlalchemy import create_engine

engine = create_engine(
    "mssql+pyodbc://YOUR_SERVER/customer_behaviour_analysis?trusted_connection=yes&driver=ODBC+Driver+17+for+SQL+Server"
)
```

### 4. Push data

```python
df.to_sql('customer_data', engine, if_exists='replace', index=False)
```

### 5. Run SQL queries

Execute `.sql` file in SSMS

### 6. Open dashboard

Open `.pbix` file in Power BI Desktop

---

## 🧠 Skills Demonstrated

* Data Cleaning & Feature Engineering
* SQL (CTE, Window Functions)
* ETL Pipeline Development
* Power BI Dashboarding
* Business Insight Generation

---

## 👨‍💻 Author

**Rishi Goyal**

---

## ⭐ Support

If you found this project useful, give it a ⭐ on GitHub!
