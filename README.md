# 🛍️ Zepto E-commerce SQL Data Analyst Project

A complete, real-world data analyst portfolio project based on an e-commerce inventory dataset scraped from **Zepto** — one of India's fastest-growing quick-commerce startups. This project simulates real analyst workflows using SQL, from raw data exploration to business-focused analysis.

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue)
![SQL](https://img.shields.io/badge/SQL-Data%20Analysis-informational)
![CSV](https://img.shields.io/badge/Dataset-CSV-orange)


---

## 📌 Project Overview

The goal of this project is to simulate how actual data analysts in the e-commerce or retail industries work behind the scenes, using SQL to:

- Set up a messy, real-world e-commerce inventory database
- Perform Exploratory Data Analysis (EDA) to explore product categories, availability, and pricing inconsistencies
- Implement data cleaning to handle null values, remove invalid entries, and convert pricing from paise to rupees
- Write business-driven SQL queries to derive insights around pricing, inventory, stock availability, revenue, and more

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **PostgreSQL** | Relational database management |
| **SQL** | Data cleaning, EDA, and business analysis |
| **pgAdmin** | Database administration and query tool |
| **CSV Dataset** | Raw source data |
| **Git & GitHub** | Version control and project hosting |

---

## ❓ Business Problems Solved

- Found the top 10 best-value products based on discount percentage
- Identified high-MRP products that are currently out of stock
- Estimated potential revenue for each product category
- Filtered expensive products (MRP > ₹500) with minimal discount
- Ranked the top 5 categories offering the highest average discounts
- Calculated price per gram to identify value-for-money products
- Grouped products by weight into Low, Medium, and Bulk categories
- Measured total inventory weight per product category

---

## 📊 Dataset Overview

The dataset was sourced from Kaggle and was originally scraped from Zepto's official product listings. It mimics what you'd typically encounter in a real-world e-commerce inventory system.

**Dataset Contains:**
- Product Name
- Category
- MRP
- Discount Percentage
- Selling Price
- Stock Status
- Available Quantity
- Product Weight
- Package Quantity

---

## 🔄 Tasks Performed

**1. Database Design**
- Created SQL tables
- Defined appropriate data types
- Implemented primary keys

**2. Data Cleaning**
- Removed invalid records
- Handled missing values
- Converted prices from paise to rupees
- Standardized the dataset

**3. Exploratory Data Analysis (EDA)**
- Counted total products
- Identified unique categories
- Checked stock availability
- Detected duplicate products
- Analyzed pricing structure

**4. Business Analysis**
Performed SQL queries to answer real business questions, including:
- Top discounted products
- High-value out-of-stock items
- Category-wise revenue estimation
- Average discount by category
- Price per gram analysis
- Inventory weight distribution
- Premium products with low discounts

---

## ✅ Conclusion

This project demonstrates the ability to clean, analyze, and extract business insights from real-world e-commerce data using SQL. It strengthened skills in data cleaning, exploratory data analysis (EDA), and business problem-solving, while providing hands-on experience with PostgreSQL and retail analytics.

---

## 🚀 How to Run This Project

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. Set up a PostgreSQL database and import the dataset using pgAdmin or the `psql` CLI.
3. Run the SQL scripts in order (table creation → data cleaning → EDA → business analysis queries).
4. Explore the query results to review the business insights.

---

## 👤 Author

**Saimoon Ahmed Adnan**
Computer Science student focused on product analytics, data science, machine learning, and software engineering.

- 📧 Email: adnansaimoon@gmail.com
