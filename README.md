# UPI Fraud & Suspicious Transaction Detector (SQL Server)

A relational database project built in **Microsoft SQL Server (SSMS)** that automatically detects and logs suspicious UPI transactions using a multi-rule `AFTER INSERT` trigger and analytical SQL queries.

## Database Schema
The database (`UPI_FRAUD_DB`) consists of 4 normalized tables connected with primary keys, foreign keys, and check constraints:
- **`ACCOUNT`** – Stores account holder details, home city, and unique UPI ID.
- **`MERCHANTS`** – Stores merchant names and categories (Food, Electronics, Finance).
- **`TRANSACTIONS`** – Records UPI transactions with amount, city, and timestamp.
- **`ALERT_LOGS`** – Automatically logs flagged transactions with the trigger reason and alert time.

## Automated Fraud Detection Rules
A single `AFTER INSERT` trigger (`TRG_HIGH_VALUE_ALERT`) monitors incoming transactions and flags suspicious activity based on four rules:
1. **High-Value Transaction:** Amount `>= ₹50,000`.
2. **Location Mismatch:** Transaction city differs from the account holder's `HOME_CITY`.
3. **Late-Night Transaction:** Payments made between **12:00 AM and 5:00 AM**.
4. **Rapid Repeat Transactions:** Detects multiple transactions from the same account within a ±10-minute window.

## Analytical Queries Included
- **Readable Alert Report:** Joins `ALERT_LOGS`, `ACCOUNT`, and `TRANSACTIONS` to show customer names, amounts, cities, and alert reasons.
- **Out-of-City Payments:** Filters transactions occurring outside the user's home city.
- **Category-wise Risk Summary:** Uses `GROUP BY` and `COUNT` to rank merchant categories by total alerts generated.

## Screenshots

### 1. Automated Alert Logs (`ALERT_LOGS`)
![Alert Logs](alert_logs.png)

### 2. Detailed Alert Report (JOIN Query)
![Join Report](join_report.png)

### 3. Out-of-City Transactions
![Out of City](out_of_city.png)

### 4. Merchant Category Risk Summary
![Category Risk](category_risk.png)

## Tech Stack
- **Database:** Microsoft SQL Server (SQLEXPRESS)
- **Tool:** SQL Server Management Studio (SSMS)
- **Concepts:** Relational Schema Design, Foreign Keys, Triggers (`AFTER INSERT`), `JOIN`, `DATEPART`/`DATEDIFF`, `GROUP BY`
