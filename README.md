# 🛒 Supermarket Sales & Retail Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-blue?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-green?style=for-the-badge)
![Author](https://img.shields.io/badge/Author-Ahmed_Mohamed-cyan?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

---

## 📌 Executive Summary

The **Supermarket Sales & Retail Analytics Dashboard** is an enterprise-grade Business Intelligence solution built in **Power BI**. It connects multi-relational retail data—including sales transactions, inventory costs, product categories, store locations, customer demographics, return records, and calendar dimensions—into a single, unified decision-making ecosystem.

Instead of relying on isolated monthly sales figures, this solution enables retail managers and executive leadership to evaluate total profit margins, monitor month-over-month (MoM) revenue growth, track return ratios, and identify key drivers of store-level profitability.

---

## 🖼️ Visual Preview & Media Assets

### 📊 Interactive Dashboard Snapshot
![Supermarket Sales Analytics Dashboard](dashboard.png)

### 📄 Executive PDF Report & Video Demonstration
- 📄 **[Download / View PDF Executive Report](report.pdf)** - Complete analytical documentation.
- 🎥 **[Watch MP4 Video Demo Walkthrough](demo.mp4)** - Interactive video demonstrating drill-throughs, slicers, and dynamic DAX logic.

---

## 🎯 Business Problem & Key Objectives

Retail management suffered from fragmented data across distinct operational departments. Key business questions that needed answers included:
1. **Profitability vs. Revenue**: Which high-selling product lines generate strong revenue but carry low gross margins due to high product cost?
2. **Customer Return Drivers**: What is the overall return rate, and which store locations/categories experience disproportionately high returns?
3. **Store Efficiency**: How do regional stores perform when comparing total revenue against gross profit margins?
4. **Time Intelligence**: How do current month metrics compare against the previous month (MoM growth)?

---

## 🏗️ Data Architecture & Star Schema Model

The underlying semantic model follows a robust **Star Schema** architecture centered around two Fact tables linked to common Dimension tables:

```
                  ┌──────────────────────┐
                  │    Dim_Calendar      │
                  └──────────┬───────────┘
                             │ (1:N)
┌────────────────┐  (1:N)  ┌─┴────────────┐ (N:1)   ┌────────────────┐
│  Dim_Customer  ├─────────► Fact_Sales   ◄─────────┤  Dim_Product   │
└────────────────┘         └──────┬───────┘         └────────────────┘
                             │ (1:N)
┌────────────────┐           │                      ┌────────────────┐
│   Dim_Store    ├───────────┼──────────────────────┤  Fact_Returns  │
└────────────────┘           │                      └────────────────┘
                             ▼
                  ┌──────────────────────┐
                  │      Dim_Region      │
                  └──────────────────────┘
```

### Key Dimensions & Fact Tables:
- **`Fact_Sales`**: Contains transactional records (Order ID, Customer ID, Product ID, Store ID, Unit Price, Order Quantity, Sales Amount, Total Cost).
- **`Fact_Returns`**: Tracks returned products, order reference IDs, and return quantities.
- **`Dim_Product`**: Product names, categories, subcategories, unit costs, and retail prices.
- **`Dim_Store`**: Store names, square footage, store types, opening dates, and operational status.
- **`Dim_Customer`**: Customer age, gender, loyalty tier, and geographical region.
- **`Dim_Calendar`**: Dedicated date table supporting time intelligence DAX functions (`DATEADD`, `SAMEPERIODLASTYEAR`, `PARALLELPERIOD`).

---

## 📐 DAX Calculations & Key Measures

Below are representative **DAX measures** engineered for this project:

```dax
// 1. Total Sales Amount
Total Sales = SUM(Fact_Sales[Sales Amount])

// 2. Total Cost
Total Cost = SUM(Fact_Sales[Total Cost])

// 3. Gross Profit
Gross Profit = [Total Sales] - [Total Cost]

// 4. Gross Margin %
Gross Margin % = DIVIDE([Gross Profit], [Total Sales], 0)

// 5. Month-over-Month (MoM) Sales Growth
Sales MoM Growth = 
VAR CurrentMonthSales = [Total Sales]
VAR PreviousMonthSales = CALCULATE([Total Sales], DATEADD(Dim_Calendar[Date], -1, MONTH))
RETURN 
DIVIDE(CurrentMonthSales - PreviousMonthSales, PreviousMonthSales, 0)

// 6. Return Rate %
Return Rate % = 
VAR TotalReturnedQty = SUM(Fact_Returns[Returned Quantity])
VAR TotalSoldQty = SUM(Fact_Sales[Quantity])
RETURN 
DIVIDE(TotalReturnedQty, TotalSoldQty, 0)
```

---

## 📈 Dashboard Features & Navigation Pages

1. **Executive Sales Overview Page**:
   - Dynamic KPI cards displaying Total Sales, Gross Profit, Gross Margin %, and Return Rate %.
   - Monthly revenue and gross profit trend lines with MoM indicator badges.
   - Top-performing stores mapped geographically and ranked by net margin.

2. **Products & Store Profitability Page**:
   - Matrix breakdown of Product Categories and Subcategories by sales volume vs. profit contribution.
   - Store efficiency quadrant (Profit Margin vs. Sales Volume per Sq. Ft.).
   - Interactive category slicers and margin threshold parameters.

3. **Customer & Returns Analysis Page**:
   - Customer demographic breakdown (Loyalty program tier, age distribution, purchasing frequency).
   - Return rate decomposition by product group and store location.
   - Identification of anomalous return spikes to prevent revenue leakage.

---

## 💡 Strategic Recommendations & Business Impact

- **Optimized Inventory Mix**: Reallocate marketing spend toward high-margin product subcategories rather than relying solely on high-volume, low-margin products.
- **Return Reduction Strategy**: Audit return root causes in top 2 high-return stores to mitigate inventory write-offs.
- **Targeted Loyalty Campaigns**: Expand high-tier customer incentives in underperforming store regions to boost repeat purchase frequency.

---

## 🛠️ How to Open & Explore

1. Ensure **Power BI Desktop** is installed.
2. Clone this repository:
   ```bash
   git clone https://github.com/albashmohandisahmed/supermarket-sales-retail-analytics-dashboard.git
   ```
3. Open `dashboard.png` or `report.pdf` to review the pre-rendered layout and analytical documentation.
4. Watch `demo.mp4` for a full video walkthrough of the interactive features.

---

## 👨‍💻 Author & Contact

**Ahmed Mohamed Abd El Hamid**  
*Data Analyst | Business Intelligence Analyst*  
📍 Cairo, Egypt  
📧 **Email**: [albashmohandisahmed@gmail.com](mailto:albashmohandisahmed@gmail.com)  
🔗 **LinkedIn**: [linkedin.com/in/ahmed-mohamed-abd-el-hamid-ali](https://linkedin.com/in/ahmed-mohamed-abd-el-hamid-ali)  
🐙 **GitHub**: [github.com/albashmohandisahmed](https://github.com/albashmohandisahmed)
