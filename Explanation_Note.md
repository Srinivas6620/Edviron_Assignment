# EDVIRON - Data Analyst Assignment (Excel & VBA)
## Explanation Note: Revenue, Commission & Settlement Analytics

---

### 1. Revenue Calculation Logic
The core revenue model follows a tiered pricing structure:
- **ERP Revenue** = `Merchant Pricing (School Rate) - Partner Pricing (ERP Rate)`
- **Edviron Net Revenue** = `Partner Pricing (ERP Rate) - Edviron Buying (Base Cost)`
- **Edviron Gross Revenue** = `ERP Revenue + Edviron Net Revenue` (The total margin captured by Edviron's gateway integration before settling with partners).

**Handling Pricing Types (Flat vs Percent):**
All pricing fields were normalized into absolute **INR values per transaction**:
- If Pricing Type is **FLAT**: `INR_Value = Rate`
- If Pricing Type is **PERCENT**: `INR_Value = (Rate * Transaction Amount) / 100`

---

### 2. Data Cleaning & Normalization Approach
- **Compilation:** Consolidated raw data from all relevant partner sheets (AKIRA, Yahweh, CampusPro, SparkIT).
- **Date Standardization:** Handled mixed date formats (ISO standards vs. informal `DD/MM/YYYY, HH:MM am/pm` strings) using robust datetime parsing to ensure accurate time-based trending.
- **Payment Method Uniformity:** Cleaned and standardized variants like "upi", "UPI", "Upi" into a consistent uppercase "UPI" for reliable charting.
- **Missing Values:** Missing Pricing Rate fields were treated as 0 logic; missing Student Names or Order IDs were flagged but retained to avoid data loss in GMV calculations.

---

### 3. Dashboard Design Rationale
The dashboard is designed for **high-level business visibility** with deep-dive capabilities:
- **KPI Tiles:** Focus on key business health metrics:
    - **GMV:** Total volume flowing through the platform.
    - **Gross Margin:** Split between ERP share and Edviron's net take.
    - **Risk Disclosure:** "Pending Exposure" metric to track unsecured transaction volume.
- **Visualizations:**
    - **Partner Share (Pie Chart):** Highlights which ERP partners are driving the most revenue volume.
    - **Payment Methods (Column Chart):** Identifies the most popular payment modes (UPI vs. Cards) to optimize gateway routing.
- **Interactivity:** The provided VBA macro enables filtering by **Institute (Partner)** and **Date Range**, allowing the user to refresh metrics on-demand without manual cell filtering.

---

### 4. Technical Assumptions
1. **Pricing Base:** Assumed that the percentage rate applies to the `Transaction Amt` column.
2. **Exposure Definition:** All transactions with a status other than `SUCCESS` (i.e., `PENDING`, `FAILED`, `CAPTURE PENDING`) are considered within "Risk/Exposure" volume.
3. **Unicity:** "Unique Users" are determined by the distinct count of `Student Name` strings.

---

### 5. Final Files Provided
- `Edviron_Revenue_Analytics_Dashboard.xlsx`: The core analytics model and dashboard.
- `VBA_Code.txt`: The filter automation script (VBA).
- `Calc_Model Sheet`: The audit-ready calculation log showing per-transaction revenues.
