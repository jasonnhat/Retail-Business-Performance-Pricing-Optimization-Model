# 📈 Retail Business Performance & Pricing Optimization Model

![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📖 Executive Summary
This project involves a full-cycle business performance analysis for a multi-regional retail company selling Cereal and Chocolate products. Using **Advanced Excel** techniques, I analyzed Q1 2022 sales data to identify profitability drivers, optimize product pricing based on demand elasticity, and model capital budgeting scenarios for market expansion.

The goal was to transition from raw transaction data to actionable strategic insights regarding workforce productivity and revenue growth.

## 💼 Business Objectives
The analysis addressed four core strategic pillars:
1.  **Diagnostic Analytics:** Assessing revenue, gross margin, and market share across 4 regions (North, South, East, West).
2.  **Price Optimization:** Using linear programming to maximize profit based on price elasticity assumptions.
3.  **Workforce Efficiency:** Modeling equitable compensation structures based on revenue-per-employee metrics.
4.  **Growth Strategy:** Conducting a breakeven analysis for a proposed $1.6M R&D investment in the underperforming South region.

## 🛠 Tools & Techniques
* **Data Modeling:** Used `XLOOKUP` and relational logic to link Sales, Customers, Employees, and Product tables.
* **Optimization (Solver):** Configured Excel Solver to find optimal price points (max profit) with constraints on price variance (±15%).
* **What-If Analysis:** Utilized Data Tables for sensitivity analysis to visualize the impact of price changes on revenue vs. profit.
* **Financial Modeling:** Calculated Net Present Value (NPV) logic for breakeven periods and complex gross margin scenarios.

## 📊 Key Insights & Visuals

### 1. Regional Profitability
* **Top Performer:** The **West Region** commands a **30.7% market share** and the highest employee productivity ($434/employee).
* **Growth Opportunity:** The **South Region** has the highest market potential ($209k/day) but the lowest market share (14.2%), signaling a need for intervention.

### 2. Pricing Sensitivity Model
*Using historical sales data, I calculated the base daily demand and applied elasticity factors. The chart below demonstrates the optimal price point for "Peanut Butter Crunch" where profit decouples from revenue.*

![Sensitivity Analysis](image_path_here.png)
*(Note: Upload your Price/Revenue/Profit chart here)*

### 3. Optimization Results
Using Solver, I identified that the current pricing strategy was suboptimal. Adjusting prices based on elasticity yielded significant profit increases:
* **Peanut Butter Crunch:** A **12% price decrease** was projected to increase total profit by capitalizing on high demand elasticity.
* **Choco Chip Delight:** Recommended a **14% price drop** to maximize daily returns.

## 📉 Strategic Recommendations
1.  **Market Expansion:** To raise the South Region's market share to 20%, a daily revenue increase of **$12,107** is required.
2.  **New Product Launch:** The proposed Cereal brand launch ($1.6M investment) has a **breakeven period of 1.28 months** (approx. 40 days) at a $4.00 price point, making it a highly viable low-risk investment.
3.  **Compensation Adjustment:** To align fair pay with productivity (Target: 35), salaries in the West and North regions should be adjusted upward by **43%** and **38%** respectively to retain top talent.

## 📂 Project Structure
* `Sales_Data_Analysis.xlsx`: The comprehensive workbook containing raw data, pivot tables, Solver models, and dashboard views.
* `Solution_Report.pdf`: A detailed breakdown of the business questions and analytical methodology.

---
*Disclaimer: This project was conducted using simulated business data for educational purposes.*
