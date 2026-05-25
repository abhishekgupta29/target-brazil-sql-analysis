# 🎯 Target Brazil – E-Commerce Operations Analysis (SQL)

> End-to-end SQL analysis of 100,000+ e-commerce orders placed on Target Brazil between 2016–2018.

---

## 📌 Project Overview

This project analyzes Target's e-commerce operations in Brazil using structured SQL queries across 8 relational datasets. The goal is to extract actionable business insights around order trends, customer behavior, logistics performance, and payment patterns.

**Role:** Data Analyst (Case Study)  
**Tool:** SQL (BigQuery / PostgreSQL compatible)  
**Dataset Period:** 2016 – 2018  
**Total Orders Analyzed:** ~100,000

---

## 🗂️ Dataset Schema

The dataset consists of **8 CSV files** forming a relational model:

| Table | Description |
|---|---|
| `customers.csv` | Customer ID, location (city, state, zip) |
| `orders.csv` | Order status, purchase & delivery timestamps |
| `order_items.csv` | Product-level pricing and freight per order |
| `payments.csv` | Payment type, installments, and total value |
| `products.csv` | Product category, dimensions, and weight |
| `sellers.csv` | Seller ID and location |
| `reviews.csv` | Customer review scores and comments |
| `geolocation.csv` | Latitude/longitude mapping for zip codes |

---

## 🔍 Analysis Breakdown

### 1. 🏗️ Initial Data Exploration
- Data types of all columns in the `customers` table
- Time range of orders placed in the dataset
- Count of unique cities and states of ordering customers

### 2. 📈 In-Depth Trend Exploration
- Year-over-year growth in order volumes
- Monthly seasonality patterns in order placement
- Time-of-day segmentation of orders:
  - 🌙 Dawn (0–6 hrs) | 🌅 Morning (7–12 hrs) | ☀️ Afternoon (13–18 hrs) | 🌆 Night (19–23 hrs)

### 3. 🗺️ E-Commerce Evolution by Region
- Month-on-month order counts per state
- Customer distribution across all Brazilian states

### 4. 💰 Economic Impact Analysis
- % increase in order cost from 2017 to 2018 (Jan–Aug window)
- Total and average order price per state
- Total and average freight value per state

### 5. 🚚 Delivery & Freight Performance
- Actual delivery time vs. estimated delivery date per order
- Top 5 states with **highest** and **lowest** average freight value
- Top 5 states with **highest** and **lowest** average delivery time
- Top 5 states where deliveries arrived **fastest vs. estimate**

### 6. 💳 Payment Behavior Analysis
- Month-on-month orders broken down by payment type
- Order distribution by number of payment installments

---

## 💡 Key Insights & Recommendations

### 📊 Insights

- **Order Growth:** There is a clear upward trend in orders from 2016 to 2018, with a significant spike mid-2018, indicating rapid e-commerce adoption in Brazil.
- **Peak Ordering Time:** Afternoon (13–18 hrs) sees the highest order volume, suggesting customers shop during lunch breaks or post-work hours.
- **Seasonal Patterns:** November shows a noticeable spike — consistent with Black Friday and end-of-year sale events.
- **Freight Disparities:** States in the northern and northeastern regions (e.g., RR, AP, AM) face significantly higher freight costs due to geographic remoteness.
- **Delivery Delays:** Some states consistently receive orders later than the estimated date, pointing to last-mile logistics gaps.
- **Payment Preferences:** Credit card is the dominant payment method; a large proportion of users opt for installment-based payments (3–6 installments), highlighting the importance of EMI flexibility for Brazilian consumers.

### ✅ Recommendations

1. **Optimize Logistics in High-Freight States:** Partner with regional carriers or establish fulfillment centers in states like AM, RR, and AP to reduce freight costs and delivery times.
2. **Targeted Promotions in Peak Hours:** Run flash sales or push notifications during afternoon hours (13–18 hrs) to capitalize on peak ordering behavior.
3. **Double Down on November Campaigns:** Invest heavily in Black Friday and year-end campaigns given the clear seasonal uplift in Q4.
4. **EMI-First Marketing:** Since installment payments are popular, promote "0% EMI" or extended installment plans to drive higher average order values.
5. **Delivery Promise Accuracy:** Improve delivery time estimates for remote states to set realistic customer expectations and reduce dissatisfaction from delays.
6. **State-Level Personalization:** Use state-wise order and pricing data to offer localized promotions for underperforming but high-potential states.

---

## 📁 Repository Structure

```
target-brazil-sql-analysis/
│
├── README.md                   # Project overview (this file)
├── queries/
│   ├── 01_initial_exploration.sql
│   ├── 02_trend_analysis.sql
│   ├── 03_regional_ecommerce.sql
│   ├── 04_economic_impact.sql
│   ├── 05_delivery_freight.sql
│   └── 06_payment_analysis.sql
└── outputs/
    └── screenshots/            # Query output screenshots (first 10 rows)
```

> 📝 *Note: SQL queries are written to be compatible with BigQuery syntax. Minor adjustments may be needed for MySQL or PostgreSQL.*

---

## 🛠️ How to Run

1. Download the dataset from [Google Drive](https://drive.google.com/drive/folders/1TGEc66YKbD443nslRi1bWgVd238gJCnb)
2. Load all 8 CSV files into your SQL environment (BigQuery / PostgreSQL / MySQL)
3. Run queries from the `queries/` folder in order

---

## 🧰 Tech Stack

- **Language:** SQL
- **Platform:** Google BigQuery (also compatible with PostgreSQL)
- **Visualization:** *(optional)* Google Looker Studio / Tableau / Power BI

---

## 👤 Author

**Summy**  
Senior Backend Engineer | Aspiring Data & Engineering Lead  
📍 Bengaluru, India

---

## 📄 License

This project is for educational and portfolio purposes only. Dataset sourced from a structured business case study.
