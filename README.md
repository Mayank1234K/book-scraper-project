# 📊 User Story 5: Visualize Scraped Book Data with Power BI

## 📌 Overview
This project implements data visualization for scraped book data using Microsoft Power BI.  
The goal is to generate interactive dashboards to analyze book pricing, ratings, and stock availability trends.

---

## 🎯 Objectives
- Import and clean scraped CSV data
- Convert all prices from GBP to USD
- Create calculated columns and DAX measures
- Build interactive visualizations
- Enable dynamic filtering and drill-down analysis

---

## 📂 Dataset
File Used:
- `books_data.csv`

Columns:
- Title
- Price (GBP)
- Rating (1–5)
- Availability

---

## 🛠 Data Cleaning & Transformation

Performed in Power Query:

- Removed encoding characters (Â, £)
- Converted Price to Decimal
- Trimmed whitespace
- Removed duplicates
- Handled null values
- Converted all prices from GBP to USD  
  (Exchange Rate: 1 GBP = 1.32 USD)

---

## 🧮 Calculated Columns

### 1️⃣ Price_USD
```DAX
Price_USD = books_data[Price] * 1.32