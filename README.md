# 📊 Sales Performance & Financial Analytics Dashboard

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=flat-square&logo=power-bi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Expressions-0078D4?style=flat-square&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/dax/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

> A professional, interactive multi-page business intelligence solution built using Microsoft Power BI. The dashboard transforms raw financial data into actionable insights, helping stakeholders track key performance indicators (KPIs), analyze product and segment profitability, and monitor regional sales distributions.
>
> 🚀 Developed by **Manas Deshmukh** | BE Artificial Intelligence & Data Science

---

## 🎬 Overview & Business Objectives

The objective of this project is to analyze sales and financial metrics to drive data-backed strategic decisions. By structuring raw data and building analytical visuals, the dashboard helps stakeholders:
1. Monitor overall business performance (Sales, Profit, COGS, Units Sold).
2. Track sales and profit trends over time to identify seasonal patterns.
3. Identify top-performing categories, segments, and products.
4. Analyze regional performance across key countries.
5. Identify key drivers and growth influencers.

---

## 🔑 Key Pages & Visuals

The dashboard is structured into **5 main analytics sections**, utilizing a modern sidebar-based navigation system and a premium Glassmorphism layout:

### 1. Finance Dashboard (Overview)
Provides an executive-level summary of the entire business performance, including key KPIs and broad trends.
![Finance Overview](screenshots/dashboard_overview.png)
- **KPIs Tracked**: Total Sales (₹118.73M), Total Profit (₹16.89M), Total COGS (₹101.83M), Units Sold (700).
- **Core Visuals**: Sales Trend Over Time (Line Chart), Profit by Country (Bar Chart), Sales by Product (Donut & Tree Map), and Sales/Profit by Segment (Clustered Column Chart).

---

### 2. Revenue Analysis
Drills down specifically into revenue-generating channels, product performance, and year-over-year growth.
![Revenue Analysis](screenshots/revenue_analysis.png)
- **KPIs Tracked**: Total Revenue (₹118.73M), Profit Margin % (14.23%), Best Selling Product (Paseo), Unique Units Sold (510).
- **Core Visuals**: Revenue Trend Over Time, Revenue by Country (Pie Chart), Revenue by Segment, Revenue by Year/Quarter (Waterfall Chart), and Revenue Per Product (Bar Chart).

---

### 3. Detailed Analytics
Focuses on deep-dive performance grids, average discounts, and detailed segment analysis.
![Detailed Analytics](screenshots/detailed_analytics.png)
- **KPIs Tracked**: Total Sales, Total Profit, Average Discount % (7.20%), Total Units Sold.
- **Core Visuals**: Sales vs Profit by Country, Sales by Segment, and a comprehensive **Country × Product Performance Matrix** (Pivot Table).

---

### 4. Product Performance
Specifically monitors the sales volume, profit margins, and averages for the individual products sold.
![Product Performance](screenshots/product_performance.png)
- **KPIs Tracked**: Total Products (6), Total Sales, Total Profit, Units Sold.
- **Core Visuals**: Sales Trend Over Time, Unit Sold by Product, Sales by Product (Bar Chart), and a detailed **Product Sales & Profitability Table**.

---

### 5. Insights & Analytics
Leverages Power BI's advanced analytical capabilities to present key contributors, highest margins, and segment ranking.
![Insights](screenshots/insights.png)
- **KPIs Tracked**: Most Selling Product (Paseo), Highest Profit Country (France), Best Performing Segment (Government), Profit Margin % (14.23%).
- **Core Visuals**: Sum of Sales by Month and Product, Sales by Segment (Funnel), Sales by Product (Scatter Plot), and AI-based Key Influencer Analysis.

---

## 🛠️ Technologies & BI Stack

| Layer / Component | Technologies Used |
| --- | --- |
| **BI Platform** | Microsoft Power BI Desktop |
| **Query Editor** | Power Query (Data cleaning, type casting, and filtering) |
| **Data Modeling** | Star Schema Relationships and Date Dimension table mapping |
| **Language** | DAX (Data Analysis Expressions) for calculated measures & KPIs |
| **UI/UX Design** | Custom theme with Glassmorphism sidebar, cards, and consistent visual layouts |

---

## 📂 Repository Structure

| File / Folder | Description |
| --- | --- |
| `dataset/` | Folder containing the source data (`Finance_Dataset.xlsx`) |
| `docs/` | Folder for documentation and project guidelines |
| `screenshots/` | Folder containing dashboard screenshots and visual assets |
| [dashboard.pbix](dashboard.pbix) | Power BI Dashboard Source File |
| [report.pdf](report.pdf) | PDF format report of the dashboard results |
| [README.md](README.md) | Comprehensive Project Documentation |
| [LICENSE](LICENSE) | MIT License Documentation |

---

## 🎯 Key Learnings & Concepts Applied

During the development of this dashboard, the following core BI and data engineering concepts were applied:
- **Data Cleaning & Transformation**: Handled missing values, formatted columns, and structured raw tables using Power Query.
- **Data Modeling**: Built relationships between different fact and dimension tables to establish a cohesive schema.
- **DAX Measures**: Formulated custom measures for Profit Margin %, Growth %, Running Totals, and dynamic KPI calculations.
- **Advanced Visual Design**: Implemented dashboard design principles focusing on visual hierarchy, color palettes, and interactive filters/slicers.

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open the [dashboard.pbix](dashboard.pbix) file using **Microsoft Power BI Desktop**.
3. Use the navigation sidebar on the left side of the screen to move between the 5 dashboard pages.
4. Interact with the visual elements using the **Country**, **Year/Quarter**, and **Segment** slicers at the top of each page.

---

## 👥 Author

**Manas Deshmukh**
- **Education**: BE Artificial Intelligence & Data Science
- **Focus Areas**: Power BI | Data Analytics | Business Intelligence

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
