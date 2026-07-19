# 💰 Personal Finance & Wealth Analytics Dashboard

## 📌 Project Overview
A sophisticated, interactive Power BI dashboard designed for personal wealth management and expense tracking. The project visualizes net worth adjustments, maps transactional behaviors, monitors budget distributions, and evaluates cash flow channels to enable precise long-term financial forecasting and optimization.

---

## 🗺️ Data Modeling (Star Schema)
The architecture is structured as a highly scalable **Star Schema** to manage personal ledgers seamlessly:
* **Fact Table:** `Personal_Financial` (Tracks every ledger record with specific Transaction IDs, Account links, Dates, and Amounts).
* **Dimension Tables:**
  * `Dim Account`: Connects specific checking or savings accounts to targeted bank profiles (e.g., First National Bank, City Savings Bank).
  * `Dim Recipients`: Maps transactions to individuals complete with dynamic profile image assets (`Picture`).
  * `Dim Category`: Classifies funds into core pillars (Taxes, Entertainment, Salary, Freelance, etc.).
  * `Subcategoryimages`: Merges dynamic vector icons and branding logotypes (e.g., Spotify, Netflix, Apple, Amazon) directly into the operational view.
  * `Dim Status`: Monitors processing queues (Pending, Cancelled, Completed).
  * `Mesuress`: Clean collection center for transactional metrics.

---

## ⚡ Key Features & DAX/ETL Implementation
* **Dynamic Logotype & Avatar Integration:** Utilized advanced Power Query staging to map clean vector URLs, rendering dynamic corporate icons and user profiles directly inside data grids.
* **Month-Over-Month Time Intelligence:** Formulated specialized DAX metrics evaluating variance versus the previous month (**PV_M**) to instantly capture spending deviations.
* **Core Measures Implemented:**
  * `Total Amount` & `Net Income`
  * `Total Income` vs. `Total Expense`
  * Dynamic conditional formatting configurations (`Revenue Color`, `Qty Color`).

---

## 📊 Dashboard Visualizations & Insights (March 2023 Analysis Example)

### 1. High-Level Liquidity Metrics
* **Total Ledger Volume:** $257,243.75 tracked across the active timeframe.
* **Income vs. Expense Balance:** Cash inflows dominate the ledger at **69.61% ($179.07K)**, while total operational spending is constrained to **30.39% ($78.17K)**.
* **Net Yield Surplus:** Calculated at **$100.90K**, representing a healthy variance over the previous month's baseline ($84.40K).

### 2. Category & Subscription Breakdown
* **Top Yield Drivers:** *Freelance pipelines ($44,678.93)* and *Shopify Store allocations ($44,439.86)* represent the primary pillars of incoming capital.
* **Subscription & Expense Leaks:** The dashboard accurately tracks micro-payments and recurring enterprise outlays, highlighting channels like *Beauty ($14.4K)*, *Airbnb ($4.5K)*, and *Apple services ($4K)*.

### 3. Recipient Tracking Ledger
* Interactive sub-components mapping outbound transfers to specific profiles, highlighting localized allocations (e.g., Patricia King receiving $2.6K).

---

## 🛠️ Tech Stack & Tools Used
* **Power BI Desktop** (UX/UI Grid Layout & Slicer Panel Styling)
* **Power Query (M)** (Data cleaning, replacing text anomalies, column expansion, and structural integrity steps)
* **DAX** (Custom Month-over-Month calculations, dynamic totals, and condition-based status alerts)
