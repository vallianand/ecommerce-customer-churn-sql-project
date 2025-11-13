# Project Title 
# 📘 E-Commerce Customer Churn SQL Project

## 📝 Description  
This project focuses on **data cleaning, transformation, and exploratory analysis** of an e-commerce customer churn dataset using **MySQL**.  
It explores customer behavior, churn patterns, and purchase insights to support data-driven business decisions.  

---

## ⚙️ Getting Started  

### 🔧 Dependencies  
- MySQL Server 8.0+  
- MySQL Workbench  
- SQL-compatible environment  
- GitHub (for version control)  

### 💻 Installing  
1. Clone or download the repository.  
2. Open MySQL Workbench.  
3. Run the SQL scripts sequentially:  
   - `ecommerce_customer_churn_project.sql`  
   - `customer_returns.sql`  

---

## ▶️ Executing Program  

### 🚀 How to Run  
1. Import and execute the SQL file in MySQL Workbench.  
2. Review each section to understand:  
   - Data Cleaning  
   - Feature Engineering  
   - Exploratory Analysis  
3. Observe insights like churn trends, payment preferences, and customer segmentation.  

### 🧩 Example Commands  
```sql
-- Use database  
USE ecomm;

-- View churned vs active customers  
SELECT ChurnStatus, COUNT(*) 
FROM customer_churn 
GROUP BY ChurnStatus;


🧰 Features Implemented

Data Cleaning (handling nulls, outliers, and inconsistent values)

Standardization of text fields

Feature Engineering (ComplaintReceived, ChurnStatus, distance categories)

Data Transformation and renaming

Exploratory Data Analysis (customer churn insights)

Relational Analysis (joining return data with churn dataset)

💡 Help

If you face “safe update mode” errors in MySQL Workbench:

Go to Edit → Preferences → SQL Editor

Uncheck “Safe Updates”

Reconnect to MySQL

👩‍💻 Author

## valli Anandhan
Data Analyst | SQL | Power BI | Python

GitHub: https://github.com/vallianand
LinkedIn: https://www.linkedin.com/in/valli-a-89466b20b/

🕒 Version History

v1.0 – Initial SQL Project Release
v1.1 – Added Data Cleaning & Transformation
v1.2 – EDA & Customer Behavior Analysis

📄 License

This project is open-source and free to use for learning and portfolio purposes.

🙌 Acknowledgments

Inspired by real-world e-commerce datasets and SQL data analytics case studies.
