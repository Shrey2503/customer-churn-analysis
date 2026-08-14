# 📉 Customer Churn Analysis using SQL & Python

An end-to-end **Customer Churn Analysis** project using **SQLite, Python, Pandas, NumPy, Matplotlib, and Seaborn**.

The project combines customer, subscription, and support data to identify patterns associated with customer churn and generate business insights related to **customer retention, revenue at risk, complaints, escalations, and churn risk**.

---

## 🎯 Project Objective

The objective is to understand **why customers churn** and identify customer characteristics and behaviors associated with higher churn risk.

The analysis investigates the relationship between:

* Subscription type
* Plan type
* Contract type
* Monthly charges
* Customer lifetime value
* Complaints
* Support escalations
* Churn score
* Customer demographics

---

## 🗂️ Project Structure

```text
customer-churn-analysis/
│
├── data/
│   ├── customer_churn_data_raw.xlsx
│   └── exported_churn_data.csv
│
├── database/
│   ├── customer_churn.db
│   └── Test_Database.sqlite
│
├── notebooks/
│   └── Churn_Analysis.ipynb
│
├── README.md
└── requirements.txt
```

### File Description

| File                           | Description                                                                |
| ------------------------------ | -------------------------------------------------------------------------- |
| `customer_churn_data_raw.xlsx` | Raw source data containing customer, subscription, and support information |
| `customer_churn.db`            | SQLite database containing the source tables                               |
| `exported_churn_data.csv`      | Final merged and cleaned analytical dataset                                |
| `Churn_Analysis.ipynb`         | Complete Python and SQL analysis                                           |
| `Test_Database.sqlite`         | Separate SQLite practice database used during SQL development              |

---

## 🗄️ Dataset Structure

The original dataset consists of three main tables.

### Customer — `db_customer`

Contains customer demographic information:

* Customer ID
* Name
* Country
* State
* Gender
* Date of Birth

### Subscription — `db_subscription`

Contains subscription and financial information:

* Subscription type
* Plan type
* Contract type
* Monthly charges
* Renewal date
* Cancellation date
* Cancellation reason
* Customer lifetime value (CLTV)
* Churn score

### Support — `db_support`

Contains customer support information:

* Complaint date
* Escalation flag
* CSAT score

---

## 🔄 Data Analysis Workflow

```text
Raw Excel Data
      │
      ▼
SQLite Database
      │
      ▼
Data Extraction
      │
      ▼
Data Cleaning
      │
      ▼
Feature Engineering
      │
      ▼
Table Merging
      │
      ▼
Churn Analysis
      │
      ▼
EDA & Visualization
      │
      ▼
Business Insights
```

### 1. Data Extraction

* Connected to SQLite using Python's `sqlite3` library
* Loaded the source tables into Pandas DataFrames

### 2. Data Cleaning

The analysis included:

* Renaming columns
* Removing unnecessary columns
* Converting date columns to datetime format
* Standardizing gender values
* Handling missing country values using state-country mapping

### 3. Feature Engineering

Created additional analytical features including:

* `churn_flag`
* `complaint_count`

The customer, subscription, and support tables were then merged into a single analytical dataset.

### 4. Business Metrics

Calculated metrics including:

* Churn Rate
* Retention Rate
* Churn by Plan Type
* Churn by Subscription Type
* Churn by State
* Average Revenue Per User (ARPU)
* Revenue at Risk
* Escalation Rate
* Average Complaints per User
* Relationship between Escalation and Churn
* Churn Risk Segmentation

---

## 📊 Exploratory Data Analysis

The project uses **Matplotlib** and **Seaborn** to explore customer churn patterns through:

* Monthly churn trends
* Churn by plan type
* Churn by state
* Churn by cancellation reason
* Correlation heatmaps
* Pairplots
* Catplots
* Pivot table analysis

---

## 🧮 SQL Analysis

SQLite was used for database operations and SQL practice.

The project demonstrates:

* Table creation
* Data insertion
* Data retrieval
* Aggregation
* Filtering
* SQL-based analysis with Pandas

---

## 💡 Key Insights

The analysis identified several notable churn patterns:

* **Month-to-month contracts** showed higher churn compared with longer-term contracts.
* Certain **plan types** experienced significantly higher churn rates.
* Customers with **higher churn scores** were more likely to churn.
* **Support complaint escalations** showed a positive relationship with churn.
* Customers who churned represented measurable **revenue at risk**.

These findings can help businesses identify high-risk customer groups and focus retention efforts where they may have the greatest impact.

---

## 🛠️ Technologies Used

* **Python 3**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **SQLite**
* **SQL**
* **Jupyter Notebook**

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Shrey2503/customer-churn-analysis.git
cd customer-churn-analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the analysis

Open:

```text
notebooks/Churn_Analysis.ipynb
```

Run the notebook cells to reproduce the data preparation, analysis, visualizations, and results.

---

## 📚 Learning Outcomes

This project demonstrates practical experience with:

* SQL and SQLite database handling
* Python-based data analysis
* Data cleaning and preprocessing
* Feature engineering
* Exploratory Data Analysis
* Business metric calculation
* Customer churn analysis
* Data visualization
* Translating analytical findings into business insights

---

## 👨‍💻 Author

**Shreyash Vats**

B.Tech CSE | Aspiring Data Analyst

**Skills:** SQL · Python · Power BI · Excel

[GitHub](https://github.com/Shrey2503) · [LinkedIn](https://www.linkedin.com/in/shreyash-vats-1a22232a4/)

---

## 📄 License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.
