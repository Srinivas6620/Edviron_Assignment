# Edviron - Data Analyst (Revenue & Settlement Analytics)

This repository contains the completed assignment for the **Data Analyst - Excel & VBA** role at Edviron. The project focuses on cleaning transactional data, computing tiered revenue metrics, and building an interactive financial dashboard.

## 📁 Project Structure
- **`Edviron_Revenue_Analytics.xlsm`**: The core submission file (Macro-Enabled). Includes:
  - **Dashboard**: Strategic view with KPI Tiles, Revenue Split, and Payment Mix charts.
  - **Calc_Model**: Normalized data sheet with absolute INR per-transaction revenue computations.
  - **Reports**: Pivot-based summaries for daily/weekly/monthly trends and partner performance.
- **`Explanation_Note.pdf`**: Professional documentation covering financial logic, assumptions, and dashboard design rationale.
- **`VBA_Code.txt`**: Source code for the dynamic dashboard filters (Start Date, End Date, and Institute).

## 📊 Key Calculations
- **ERP Revenue** = `Merchant Pricing - Partner Pricing`
- **Edviron Net Revenue** = `Partner Pricing - Edviron Buying`
- **Edviron Gross Revenue** = `ERP Revenue + Edviron Net Revenue`
- **Exposure Metric**: Standardized "Pending Exposure" to track risk on unsecured transactions.

## 🛠️ Technology Used
- **Excel Power Modeling**: Complex formulas for adaptive INR conversion (Flat vs %).
- **VBA (Visual Basic for Applications)**: Custom macro to enable high-speed filtering across 5000+ data points.
- **Data Engineering**: Robust parsing of non-standard date strings and payment mode variants.

## 🚀 How to Use the Dashboard
1. Open the `.xlsm` file.
2. Enable Macros if prompted.
3. Input your desired **Start Date**, **End Date**, and **Institute Name** on the Dashboard tab.
4. Run the `ApplyDashboardFilters` macro (linked to the Filter cell/button) to update all KPIs and visualizations instantly.

---
*Created by [Your Name] | March 2025*
