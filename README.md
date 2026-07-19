# 🚨 Emergency Calls Analytics Dashboard (Mobile View)

## 📌 Project Overview
An interactive Power BI mobile dashboard designed for the public sector to analyze and monitor emergency responses and incidents. The dashboard provides comprehensive insights into incident trends, emergency response times, common incident locations, and peak call windows to help improve resource allocation and response planning.

---

## 🗺️ Data Modeling (Star Schema)
The project utilizes a clean **Star Schema** data model optimized for performance and precise analytical granularity:
* **Fact Table:** `Public Sector - Emergency Calls` (Contains metrics like Distance, Response Time, and Incident keys).
* **Dimension Tables:**
  * `Dim Incident Type`: Category and specific incident code mapping.
  * `Dim Geography`: Location details (Country, State, City, Station ID).
  * `Dim Date`: Date hierarchies for time-series analysis.
  * `measures`: Dedicated calculated measures folder.

---

## ⚡ Key Features & DAX Implementation
The project implements advanced **DAX functions** and data transformation methodologies in **Power Query** to extract actionable insights:

* **Incident Details Column:** A detailed, dynamic summary string for each incident using `UNICHAR(10)` formatting for neat alignment.
* **Incident Time Grouping:** Custom bins crafted via DAX to divide operational cycles into distinct 2-hour windows (`00-02`, `02-04`, etc.) for heatmap tracking.
* **Core Metrics Calculated:**
  * Total Incidents (`No.Incident`)
  * Average Daily Incidents (`Avg Daily Incidents`)
  * Average Response Time (`Avg Time From call to Arrival`)

---

## 📊 Dashboard Visualizations & Insights

### 1. Welcome & Main KPIs
* **Total Incidents:** 10,041 calls tracked across the period.
* **Average Time from Call to Arrival:** 8.31 minutes.
* **Incident Breakdown:** Fires account for the massive majority of emergency calls (**90.66%**), followed by Gas Leaks (**8.52%**).
* **Most Common Incident Type:** *Fire alarm (assembly)* ranks as the highest recurring trigger with 6,841 instances.

### 2. Incident Heatmap & Timing Analysis
* **Weekly Trends:** Sunday, Saturday, and Thursday represent the peak days for incoming emergency calls.
* **Hourly Density:** The matrix heatmap highlights critical peak operational periods between **08:00 - 14:00** across almost all weekdays.

### 3. Geographical Mapping & Hotspots
* Interactive map tracking incident clusters across city zones (e.g., Atlanta, GA).
* **Top Incident Location:** Zip code `30312` ranks #1 with 1,286 incidents, averaging 5 incidents daily.

---

## 🛠️ Tech Stack & Tools Used
* **Power BI Desktop** (Dashboard Design & Mobile-Optimized View UI)
* **Power Query** (M Language - ETL, data extraction, custom date/time columns insertion)
* **DAX** (Data Analysis Expressions for custom metrics and dynamic grouping)
