#  Burgrill Sales Performance Analysis (Nov 2025)

##  Project Overview
This project involves a comprehensive analysis of transaction logs for the Rajouri Garden outlet for November 2025. The goal was to optimize staffing, analyze channel profitability, and segregate brand performance to drive strategic decision-making.

##  Key Business Questions Solved
1.  **Brand Performance:** How much revenue does the primary brand contribute vs. the secondary brand?
2.  **Channel Strategy:** Which channels (Aggregators vs. Direct) are driving profit vs. volume?
3.  **Operational Efficiency:** When are the peak rush hours to optimize kitchen staffing?
4.  **Discount Impact:** Is there a correlation between high discounts and specific order sources?

---

##  Dashboard Preview
![Dashboard Screenshot](screenshots/dashboard_overview.png)
*(Note: Visualizes Revenue Trends, Channel Mix, and Peak Hour Heatmaps)*

## Data Processing & Methodology

### 1. Data Cleaning & Integrity
* **Audit:** Conducted a logic check on 15,000+ rows.
* **Completeness:** Verified critical columns (`Gross Amount`, `Order Source`, `Total`) achieved **100% data completeness** (0 missing values).
* **Logic:** Standardized channel names (Zomato, Swiggy, POS) for accurate grouping.

### 2. Brand Segregation Strategy (Crucial)
The dataset contained mixed transactions for two brands: **Burgrill** (Primary) and **The Sausage Fest** (Secondary).
* **Method:** Instead of deleting the secondary brand (which destroys data), I used a **Segregation Approach**.
* **Result:** Created a dynamic comparison table proving that Burgrill contributes **99.8%** of revenue, while the secondary brand (0.2%) was isolated from operational heatmaps to prevent skewing.

### 3. Metric Creation
* **Time Buckets:** Extracted Hour/Day from timestamps to create operational heatmaps.
* **Discount %:** Calculated per transaction (`Discount / Gross Amount`) to reveal cost drivers.

---

## Key Strategic Insights

### Profitability vs. Volume
* **Aggregators (Zomato/Swiggy):** Drive **67% of Volume** but operate at high costs with **~28% Discounting**.
* **Direct Channels (POS/Dine-in):** The most profitable channel with **0% Discounting** and higher Average Order Value (AOV ₹334).

### Staffing & Operations
* **Peak Rush:** Confirmed critical traffic spike between **9:00 PM – 1:00 AM** (~450 orders/hr).
* **Recommendation:** Implement a "Double Staffing" roster for night shifts to handle the surge.

### Customer Retention
* **Repeat Rate:** Currently **10.9%**.
* **Opportunity:** 89% of customers are one-time buyers, indicating a strong need for a Loyalty Program implementation.

## Files in this Repository
* **`Burgrill_Analysis.xlsx`**: The complete workbook containing Raw Data, Cleaned Data, Pivot Analysis, and the Interactive Dashboard.

## How to Use
1.  Download the `.xlsx` file.
2.  Navigate to the **"Dashboard & Analysis"** tab for the visual overview.
3.  Check the **"Readme"** tab in Excel for the live Data Quality Audit.


*Author: Prayag Raj*