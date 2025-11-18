# 🛍 Loyalty Lens – Retail Data Processing (Hackathon Use Case 1)

*Hackathon:* HCL Tech Hiring Hackathon – Data Science Track  
*Team Members:* [Add Your Names]  
*Use Case:* Loyalty Lens – Customer Segmentation & CLV Scoring  
*Selected Optional Task:* ✅ Option 2 – CLV Potential Score (not Option 1)

---

## 📌 Problem Statement

We are given a typical retail data scenario where customers make purchases and may be part of a loyalty program. The idea is to process high-volume transaction data, clean it up, calculate loyalty points, and then use this to generate customer insights and segmentation.

The pipeline should be able to:
- Ingest raw data from CSVs
- Apply data quality rules
- Load clean records into structured tables
- Calculate and update loyalty points for each transaction
- Build customer RFM metrics (Recency, Frequency, Monetary)
- Segment customers into "High-Spenders" and "At-Risk"
- (Optional Task 2) Predict *Customer Lifetime Value (CLV Potential Score)* for each customer

---

## 🚀 Project Approach

We divided the solution into clear, modular stages so that each step handles one part of the process. Here's a step-by-step overview of what we’re building.

---

### 1. *Raw Data Ingestion*

- CSV transaction files will be dropped into a folder or object store.
- Each file is picked up and loaded into a *staging table* as raw text, preserving the original line and filename.
- This staging layer ensures no raw data is lost and allows for reprocessing if needed.

---

### 2. *Parsing & Data Quality Checks*

Each staged row is:
- Parsed into structured fields (like transaction ID, amount, timestamp, customer ID, etc.)
- Run through data validation checks like:
  - Missing fields (e.g., no transaction ID or amount)
  - Invalid amounts (e.g., negative values)
  - Invalid dates
  - Duplicate transactions
- Clean records are inserted into the main transactions table
- Invalid/bad records are moved to a rejected_records table with a reason for later review

---

### 3. *Transaction Table – Clean Load*

Valid transactions are loaded into a structured table with fields like:
- txn_id
- customer_id
- txn_time
- amount
- store/channel
- items purchased

This table is the foundation for all further calculations.

---

### 4. *Loyalty Points Calculation*

We apply a simple rule to calculate loyalty points:

> *1 point for every ₹100 spent*

For each transaction:
- Points are calculated and recorded in a loyalty_ledger table
- Customer’s total points and lifetime spend are updated in the customer_details table
- We ensure *idempotency* using transaction IDs — no transaction is double-counted

---

### 5. *Customer Table Maintenance*

We maintain a customer_details table that stores:
- Current point balance
- Lifetime spend
- Last transaction date
- Contact info (if available)

If a customer is new, a record is created when their first transaction is processed.

---

### 6. *RFM (Recency, Frequency, Monetary) Metrics*

For each customer, we calculate:
- *Recency* – Days since their last transaction
- *Frequency* – Number of transactions in the past 12 months
- *Monetary* – Total spend in the past 12 months

These are stored in a separate customer_rfm table and updated regularly.

---

### 7. *Customer Segmentation*

Using the RFM and point data, we create two segments:

#### ✅ High-Spenders
- Customers who are in the *top 10% by total spend*
- Identified using a percentile threshold on monetary value

#### ✅ At-Risk Customers
- Customers who *haven’t shopped in the last 30+ days* but still have *unused loyalty points*
- These users are valuable but becoming inactive

Segment labels can be used for targeted campaigns and retention strategies.

---

## ⭐ Optional Task (Option 2 Selected): CLV Potential Score

We are going ahead with Option 2 from the use case:

### 🎯 Objective

> Predict the future *Customer Lifetime Value (CLV Potential Score)* to identify users who might become high-value in the future — even if they’re not currently High-Spenders.

### 🧠 How we plan to do it:

We'll create a *scoring model* using the following inputs:
- *Average Order Value (AOV) trend* – Is it increasing over time?
- *Purchase Frequency* – How often the customer shops
- *Product Breadth* – Number of distinct product categories purchased
- *Engagement signals* – Recency and regularity of transactions
- *Loyalty Points Earned vs. Redeemed* – To see if they're interacting with the loyalty program

### 📈 Output:

Each customer will be assigned a *CLV Potential Score* (e.g., from 0 to 100).  
Higher score = more likely to become a high-value, loyal customer.  
This can be used for:
- Prioritizing offers
- Early targeting for retention
- Custom discount strategies

---

## 🧩 Data Model Summary

| Table Name             | Purpose                                |
|------------------------|----------------------------------------|
| staging_transactions_raw | Raw rows ingested from CSV files     |
| transactions         | Cleaned and validated transactions     |
| rejected_records     | Rows rejected with reasons             |
| customer_details     | Master data with points, spend, etc.   |
| loyalty_ledger       | History of loyalty point credits       |
| customer_rfm         | RFM metrics and segment labels         |
| clv_scores (optional)| Final CLV potential scores (0-100)     |

---

## ✅ Final Deliverables (Planned)

- Clean, working data pipeline (CSV → DB)
- Loyalty point calculator (with ledger + balance updates)
- Customer RFM and segmentation engine
- CLV Potential Score generation (Option 2)
- Simple visualizations / CSV exports (if time permits)
- All scripts, SQL, and notebooks documented in GitHub

---

## 🧠 Future Ideas (If Time Allows)

- Add real-time ingestion (Kafka or stream processing)
- Visual dashboard using Streamlit or Power BI
- Email/SMS integration for segment campaigns
- Redeem points feature and tracking

---

## 👨‍💻 Tech Stack

- *Language:* Python (pandas, SQLAlchemy, psycopg2)
- *Database:* PostgreSQL (local or cloud)
- *Scheduling:* Cron / Python scripts (for now)
- *IDE:* VS Code / Jupyter
- *Collaboration:* GitHub

---

## 👥 Team Roles (Optional Section – Update Before Submission)

| Member Name | Contribution                            |
|-------------|------------------------------------------|
| A           | Data ingestion, validation scripts       |
| B           | Loyalty logic, RFM metrics               |
| C           | CLV scoring model, segmentation strategy |

---

## 📞 Questions?  
Feel free to check our code/scripts or drop a message if anything is unclear.  
Thanks for reviewing our approach!