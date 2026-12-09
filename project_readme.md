# 📊 Sales & Business Performance Excel Dashboard

**Author:** Riya Sharma  
**File:** `RiyaSharma_ExcelDashboard.xlsx`  

## 📌 Project Overview
This project is a dynamic, interactive Microsoft Excel dashboard designed to analyze sales performance, profitability, and customer trends across multiple dimensions. It transforms raw transactional data into actionable business insights through clean visual storytelling, KPI tracking, and interactive filtering.

---

## 🎯 Key Objectives
* **Track Core KPIs:** Monitor Total Revenue, Total Profit, Profit Margin %, and Order Volume at a glance.
* **Identify Trends:** Analyze month-over-month and year-over-year sales trajectories to spot seasonal peaks and dips.
* **Segment Performance:** Break down performance by Region, Product Category, and Customer Segment to identify top-performing areas and underperforming segments.
* **Enable Self-Service Exploration:** Provide interactive slicers and timelines so stakeholders can dynamically filter data without altering the underlying dataset.

---

## ✨ Key Features & Visualizations
1. **Executive KPI Cards:** Dynamic summary cards highlighting top-level metrics with conditional formatting for quick health checks.
2. **Sales & Profit Trend Line Chart:** Tracks revenue and profit progression over time.
3. **Regional Performance Map / Bar Chart:** Compares sales distribution across different geographic territories.
4. **Category & Sub-Category Breakdown:** Highlights top-selling product lines and their respective profit margins.
5. **Interactive Slicers & Timelines:** Filter the entire dashboard seamlessly by **Year/Quarter**, **Region**, **Category**, and **Segment**.

---

## 🗂️ Workbook Structure
To maintain best practices in data modeling and reporting, the workbook is organized into distinct tabs:
* **`Dashboard`:** The main presentation layer containing all charts, KPIs, and interactive slicers.
* **`Pivot_Tables` / `Analysis`:** The calculation engine housing all underlying Pivot Tables and dynamic formulas (`SUMIFS`, `INDEX/MATCH`, `XLOOKUP`) that feed the dashboard.
* **`Raw_Data`:** The clean, structured master dataset formatted as an official Excel Table (`Ctrl + T`) to ensure automatic range expansion when new data is added.

---

## 🚀 How to Use
1. **Download & Open:** Open `RiyaSharma_ExcelDashboard.xlsx` in Microsoft Excel (Excel 2019, 2021, or Microsoft 365 recommended for full slicer and chart compatibility).
2. **Enable Content:** If prompted by Protected View, click **Enable Editing** and **Enable Content** to allow interactive controls to function.
3. **Filter Data:** Click on any of the **Slicers** (e.g., Region, Category) or use the **Timeline** slider to dynamically update all charts and KPIs. To reset filters, click the *Clear Filter* icon in the top-right corner of each slicer.
4. **Refresh Data:** If new rows are appended to the `Raw_Data` tab, navigate to the **Data** tab on the top ribbon and click **Refresh All** (`Ctrl + Alt + F5`) to update all Pivot Tables and visuals.

---

## 🛠️ Tools & Techniques Used
* **Microsoft Excel**
* **Data Cleaning & Formatting:** Excel Tables, Text-to-Columns, Remove Duplicates, Data Validation
* **Data Analysis:** Pivot Tables, Pivot Charts, Calculated Fields, `XLOOKUP` / `INDEX-MATCH`, `SUMIFS`
* **Dashboard Design:** Custom Color Palette, Interactive Slicers, Timelines, Dynamic Chart Titles, Conditional Formatting

---

## 📬 Contact & Feedback
Created by **Riya Sharma**.  
*Feel free to reach out for questions, feedback, or collaboration opportunities!*