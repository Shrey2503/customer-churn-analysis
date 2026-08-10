# Customer Churn Analysis using SQL and Python

An end-to-end customer churn analysis project built with **SQLite, Python, Pandas, NumPy, Matplotlib, and Seaborn**. The project demonstrates how to clean raw customer data, engineer churn-related features, merge multiple tables, analyze customer behavior, and generate business insights.
The final dataset contains customer demographics, subscription information, support interactions, churn indicators, and engineered churn-risk features used for exploratory analysis and business insight generation.

## Project Objective

The goal of this project is to identify patterns associated with customer churn and understand how subscription type, contract type, charges, complaints, escalations, and churn score relate to customer retention.

---

## Files Included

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

* **customer_churn_data_raw.xlsx** – Raw source data with three sheets:

  * `db_customer`
  * `db_subscription`
  * `db_support`
* **customer_churn.db** – SQLite database containing the same three tables.
* **exported_churn_data.csv** – Final merged and cleaned churn dataset created from the notebook.
* **Churn_Analysis.ipynb** – Complete analysis notebook.
* **Test_Database.sqlite** – Separate SQLite practice database used for SQL operations.

---

## Dataset Structure

### Customer Table (`db_customer`)

Contains customer demographics:

* Customer ID
* Name
* Country
* State
* Gender
* Date of Birth

### Subscription Table (`db_subscription`)

Contains subscription details:

* Subscription type
* Plan type
* Contract type
* Monthly charges
* Renewal date
* Cancellation date
* Cancellation reason
* Customer lifetime value (CLTV)
* Churn score

### Support Table (`db_support`)

Contains support interactions:

* Complaint date
* Escalation flag
* CSAT score

---

## Workflow Performed

### 1. Data Extraction

* Connected to SQLite using `sqlite3`
* Loaded all tables into Pandas DataFrames

### 2. Data Cleaning

* Renamed columns
* Removed unnecessary columns (`interests`, `pincode`, `col_1`, `comment`)
* Converted date columns to datetime format
* Standardized gender values
* Filled missing country values using state-country mapping

### 3. Feature Engineering

* Created `churn_flag`
* Calculated `complaint_count`
* Merged customer, subscription, and support tables
* Exported the final analytical dataset to CSV

### 4. Business Metrics

Calculated:

* Churn Rate
* Retention Rate
* Churn by Plan Type
* Churn by Subscription Type
* Churn by State
* Average Revenue Per User (ARPU)
* Revenue at Risk
* Escalation Rate
* Average Complaints per User
* Correlation between Escalation and Churn
* Churn Risk Segmentation

### 5. Visualizations

Created visualizations using **Matplotlib** and **Seaborn**:

* Monthly churn trend
* Churn by plan type
* Churn by state
* Churn by cancellation reason
* Correlation heatmap
* Pairplot
* Catplot
* Pivot table summaries

### 6. SQL Practice

Demonstrated:

* Table creation
* Data insertion
* Data retrieval
* Aggregation queries using SQLite and Pandas

---

## Key Insights

* Customers with **month-to-month contracts** showed higher churn.
* Certain **plan types** experienced significantly higher churn rates.
* Customers with **higher churn scores** were more likely to churn.
* Complaint escalations showed a positive relationship with churn.
* Revenue from churned customers represented measurable **revenue at risk**.

---

## Technologies Used

* Python 3
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SQLite
* Jupyter Notebook

---

## How to Run

1. Clone the repository.
2. Install dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Place the database and notebook in the same folder.
4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```
5. Open `Churn_Analysis.ipynb` and run all cells.

---

## Learning Outcomes

This project demonstrates practical skills in:

* SQL database handling
* Data cleaning
* Feature engineering
* Exploratory Data Analysis (EDA)
* Business metric calculation
* Data visualization
* Customer churn analysis

---

## Author

**Shreyash Vats**
B.Tech CSE | Aspiring Data Analyst

GitHub: [@Shrey2503](https://github.com/Shrey2503)  
Repository: [customer-churn-analysis](https://github.com/Shrey2503/customer-churn-analysis)
