# Bike Sales Analysis | Power BI Project

<p align="center">
  <img src="images/bike-sales-banner.png" alt="Bike Sales Analysis banner" width="100%">
</p>

<h1 align="center">🚴 Bike Sales Analysis Dashboard</h1>

<p align="center">
  An interactive Power BI project exploring sales performance, revenue, expenses, profit, returns, products, customers, and geographical trends.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Analytics-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-Measures-512BD4?style=for-the-badge" alt="DAX">
  <img src="https://img.shields.io/badge/Data%20Modeling-Relationships-0078D4?style=for-the-badge" alt="Data Modeling">
  <img src="https://img.shields.io/badge/Interactive-Dashboards-217346?style=for-the-badge" alt="Interactive Dashboards">
</p>

---

## 📌 Project Overview

The **Bike Sales Analysis** project is an interactive business intelligence solution developed entirely in **Microsoft Power BI**. It is designed to explore bike sales performance from multiple business perspectives, including revenue, expenses, profit, orders, returns, product categories, customer segments, and geographical distribution.

The report brings together sales, returns, customer, product, calendar, and territory information in a multi-table data model. DAX measures are used to calculate key performance indicators and time-based metrics, while interactive slicers and report visuals allow users to explore the results from different angles.

The project contains **11 report pages**, including executive dashboards, dedicated financial analysis pages, product and order analysis, map-based exploration, a treemap, and an animated bar chart race.

### Project at a Glance

| Item | Details |
|---|---|
| Project | Bike Sales Analysis |
| Business domain | Retail / Bicycle Sales |
| Primary tool | Microsoft Power BI Desktop |
| Report file | `Bike Analysis Project Done.pbix` |
| Data model | Multi-table model |
| Main analytical areas | Sales, Revenue, Expenses, Profit, Returns, Customers, Products, Territories |
| Report pages | 11 |
| Main calculation language | DAX |
| Report experience | Interactive dashboards, slicers, KPIs, and custom visuals |

## 🎯 Project Objectives

The main objectives of this project are to:

- Monitor overall bike sales and order performance.
- Analyze revenue, expenses, and profit.
- Track product sales and returns across categories and subcategories.
- Compare sales performance across products and product colors.
- Understand customer segments using demographic attributes.
- Analyze weekday and weekend order patterns.
- Explore sales and return performance across territories and countries.
- Monitor financial performance using time-based calculations.
- Compare actual performance against target measures where configured.
- Build interactive dashboards that support business exploration and decision-making.

## 🧰 Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| **Microsoft Power BI Desktop** | Report development and dashboard creation |
| **Power Query** | Data preparation and transformation within the Power BI workflow |
| **DAX** | Measures and analytical calculations |
| **Data Modeling** | Organizing tables and analytical relationships |
| **Power BI Slicers** | Interactive filtering |
| **Power BI KPI and Card visuals** | Monitoring business metrics |
| **Power BI Charts and Maps** | Visual analysis of trends, comparisons, and geography |
| **Custom Visuals** | Scrolling text and animated bar chart race |

## 🗂️ Repository Structure

The following is the recommended structure for this GitHub repository. Add your screenshots to the `images` folder using the suggested filenames. The PBIX file is the project file supplied with this repository.

```text
Bike-Sales-Analysis/
│
├── README.md
│
├── Bike Analysis Project Done.pbix
│
├── images/
│   ├── bike-sales-banner.png
│   ├── executive-dashboard.png
│   ├── executive-dashboard-2.png
│   ├── revenue-analysis.png
│   ├── expenses-analysis.png
│   ├── profit-analysis.png
│   ├── orders-and-products.png
│   ├── map-visuals.png
│   ├── treemap-analysis.png
│   └── animated-bar-chart-race.png
│
└── data/
    └── source-data-file
```

**Repository notes:**
- `README.md` documents the project, data model, report pages, and analytical capabilities.
- `Bike Analysis Project Done.pbix` is the Power BI report file.
- `images/` contains dashboard screenshots used to preview the project on GitHub.
- `data/` is optional. The uploaded PBIX is the report artifact; separate source data files were not included with the file provided for this README.

## 🧱 Data Model & Tables

The Power BI file contains the following model tables:

| Table | Role / Analytical use |
|---|---|
| `BikeSalesAnalysis_Dataset` | Bike sales dataset table |
| `Calendar` | Date dimension for time-based analysis |
| `Customers` | Customer and demographic analysis |
| `ProductCategories` | Product category-level analysis |
| `ProductSubcategories` | Product subcategory-level analysis |
| `Products` | Product-level analysis, including product attributes |
| `Territories` | Geographic and territory-level analysis |
| `SalesRecord` | Sales transaction analysis |
| `Returns` | Returned product and return quantity analysis |
| `Sales2015` | Year-specific sales table |
| `Sales2016` | Year-specific sales table |
| `Sales2017` | Year-specific sales table |
| `Measure Table` | Central location for report measures |

The model supports analysis across sales, returns, dates, products, customers, and territories. The report uses fields from these tables in its visuals and calculations.

### Main Analytical Dimensions

- **Date:** Date, year, quarter, month, month name, day name, and variation.
- **Customer:** Occupation and education level.
- **Product:** Product name, model name, product color, category, and subcategory.
- **Geography:** Country and territory.
- **Transactions:** Orders, quantities, sales, and returns.

## 📊 Report Pages & Dashboard Walkthrough

The PBIX file contains 11 report pages. Their page names and the visuals configured on them are summarized below.

### 1. Page 1 – Sales & Returns Overview

This page includes measures and summaries related to bike sales and product returns.

**Analysis includes:**
- Bike sold quantity.
- Bike returns.
- Return rate and bike return rate.
- Total orders and revenue.
- Product category and subcategory comparisons.
- Quantity sold and return quantity.

**Purpose:** To provide an overview of sales and return performance across product categories.

### 2. Page 2 – Orders & Performance Overview

This page brings together order, quantity, financial, and territory-related metrics.

**Analysis includes:**
- Total orders.
- Weekday orders and weekend orders.
- Quantity sold.
- Revenue, expenses, and profit.
- Bulk orders and regular orders.
- Product-color analysis, including red-color quantity sold.
- Day-wise order summaries.
- Territory-level sales and return summaries.

**Purpose:** To explore order patterns, sales quantities, and business performance.

### 3. Revenue Analysis

The Revenue page focuses on revenue performance and product contribution.

**Analysis includes:**
- Orders by product category, subcategory, and product.
- Returns by category, subcategory, and product.
- Revenue trends over time.
- Year-to-date (YTD) revenue.
- Quarter-to-date (QTD) revenue.
- Month-to-date (MTD) revenue.
- Previous month revenue.
- 10-day rolling revenue.
- Revenue variation and target revenue KPI.

**Purpose:** To monitor revenue performance and understand which product groups contribute to business activity.

### 4. Expenses Analysis

The Expenses page focuses on expense trends and time-based expense measures.

**Analysis includes:**
- Total expenses.
- YTD expenses.
- QTD expenses.
- MTD expenses.
- Previous month expenses.
- 60-day rolling expenses.
- Expense variation.
- Target expenses KPI.

**Purpose:** To track expenses over time and compare current performance with configured targets.

### 5. Profit Analysis

The Profit page is dedicated to profitability and time-based profit tracking.

**Analysis includes:**
- Total profit.
- YTD profit.
- QTD profit.
- MTD profit.
- Previous month profit.
- 90-day rolling profit.
- Profit variation.
- Target profit KPI.

**Purpose:** To monitor profitability across different reporting periods.

### 6. Executive Dashboard

The Executive Dashboard consolidates key business metrics into one view.

**Analysis includes:**
- Revenue.
- Expenses.
- Profit.
- Quantity sold.
- Total orders.
- Territory-level revenue and order summaries.
- Revenue trend and total orders over time.
- Target revenue, target expenses, and target profit KPIs.
- Filters for date, country, product, category, subcategory, occupation, and education level.

**Purpose:** To give users a high-level view of overall business performance with interactive filtering.

### 7. Executive Dashboard 2

This page provides another executive-level view with additional performance indicators.

**Analysis includes:**
- Revenue.
- Expenses.
- Profit.
- Return rate.
- Revenue target gauge.
- Revenue and order trend.
- Territory-level revenue and orders.
- Product category and product color filters.

**Purpose:** To provide an alternative executive view emphasizing financial performance and returns.

### 8. Orders & Products

This page focuses on product-level and order-related trends.

**Analysis includes:**
- Revenue and rate of change of revenue by product.
- Revenue by product model over time.
- Product category filtering.
- Date filtering.
- Revenue target gauge.
- Expense distribution by customer occupation.
- Quantity sold across countries and time.

**Purpose:** To explore product performance, customer-related expense patterns, and geographical sales trends.

### 9. Map Visuals

This page uses a map visual to explore sales geographically.

**Analysis includes:**
- Geographic territories.
- Product-level context.
- Revenue by location.

**Purpose:** To view the geographic distribution of sales performance.

### 10. TreeMap

The TreeMap page uses a treemap visual to analyze revenue by product color.

**Analysis includes:**
- Product color.
- Revenue contribution.

**Purpose:** To compare product-color groups using a space-based visual.

### 11. Animated Bar Chart Race

This page contains an animated bar chart race custom visual.

**Analysis includes:**
- Revenue.
- Product color.
- Date variation.

**Purpose:** To explore how revenue rankings or values change over time through an animated visual.

## 📈 Key Performance Indicators & Measures

The report contains a dedicated `Measure Table` and uses named measures across its pages.

### Sales & Order Metrics

- Total Orders
- Quantity Sold
- Bike Sold
- Weekend Orders
- Weekday Orders
- Total Bulk Order
- Total Regular Order

### Revenue Metrics

- Revenue
- YTD Revenue
- QTD Revenue
- MTD Revenue
- Previous Month Revenue
- 10 Days Rolling Revenue
- Target Revenue
- Rate of Change of Revenue

### Expense Metrics

- Expenses
- YTD Expenses
- QTD Expenses
- MTD Expenses
- Previous Month Expenses
- 60 Days Rolling Expenses
- Target Expenses

### Profit Metrics

- Profit
- YTD Profit
- QTD Profit
- MTD Profit
- Previous Month Profit
- 90 Days Rolling Profit
- Target Profit

### Return Metrics

- Bike Returns
- Return Rate
- Bike Return Rate
- Total Returns
- Return Quantity

These measures support the report's KPI cards, trend visuals, product comparisons, and financial analysis.

## 📅 Time-Based Analysis

The `Calendar` table is used in the report for date-based analysis. The report includes multiple time-intelligence measures and period comparisons.

| Time calculation | Report use |
|---|---|
| YTD | Cumulative performance from the start of the year |
| QTD | Cumulative performance from the start of the quarter |
| MTD | Cumulative performance from the start of the month |
| Previous Month | Comparison with the previous month |
| Rolling 10 Days | Short-term revenue trend |
| Rolling 60 Days | Short-term expense trend |
| Rolling 90 Days | Short-term profit trend |

These measures make it possible to explore performance across different time windows rather than relying only on overall totals.

## 🎛️ Interactivity & User Experience

The report includes interactive slicers and filtering controls to help users explore the data.

Filters configured in the report include:

- Date
- Country
- Product name
- Product category
- Product subcategory
- Product color
- Occupation
- Education level

The report also includes a map drillthrough page configured with Country as its drillthrough field.

This interactive design allows users to move from high-level KPIs to more detailed product, customer, date, and territory analysis.

## 📊 Visualizations Used

The report uses a range of standard and custom Power BI visuals:

| Visual | Purpose |
|---|---|
| KPI | Track performance against configured targets |
| Card | Display important business metrics |
| Gauge | Show progress toward a target |
| Line chart | Analyze trends over time |
| Column chart | Compare product and category performance |
| Donut chart | Explore distributions |
| Ribbon chart | Compare changing rankings or contributions |
| Map | Explore geographical sales |
| Treemap | Compare revenue across product-color groups |
| Matrix / Pivot-style visual | Summarize data across multiple dimensions |
| Animated bar chart race | Explore changes over time |
| Scrolling text | Present scrolling information |

The PBIX also includes custom visual packages for scrolling text and an animated bar chart race.

## 💡 Business Questions Explored

This project is designed to help explore questions such as:

1. What is the overall revenue, expense, and profit performance?
2. How many orders and units have been recorded?
3. Which product categories and subcategories contribute to orders and returns?
4. How does revenue change over time?
5. How do expenses and profit perform across different time periods?
6. How do weekday and weekend orders compare?
7. Which product colors contribute to sales quantity?
8. How do customer occupation and education filters affect the analysis?
9. How is revenue distributed across countries and territories?
10. How does the return rate vary across products and product groups?
11. How does product revenue performance change over time?
12. How does actual performance compare with configured KPI targets?

## 🔍 Analytical Approach

The project follows a business intelligence workflow:

1. **Data organization:** Work with the sales, returns, customer, product, calendar, and territory tables available in the Power BI model.
2. **Data modeling:** Use a multi-table model to support analysis across different business dimensions.
3. **Measure creation:** Use DAX measures for sales, returns, revenue, expenses, profit, and time-based calculations.
4. **KPI development:** Display key business measures using cards, KPI visuals, and gauges.
5. **Visual analysis:** Use charts, maps, treemaps, and custom visuals to explore patterns.
6. **Interactive reporting:** Add slicers and drillthrough functionality to support detailed exploration.
7. **Business interpretation:** Use the report to investigate sales performance, product contribution, customer segments, returns, and financial trends.

## 🧠 Skills Demonstrated

- Microsoft Power BI Desktop
- Power Query
- Data Cleaning and Transformation
- Data Modeling
- DAX Measures
- Time Intelligence
- KPI Development
- Interactive Dashboard Design
- Slicers and Filters
- Drillthrough
- Sales Performance Analysis
- Revenue Analysis
- Expense Analysis
- Profitability Analysis
- Product Analysis
- Customer Segmentation
- Return Rate Analysis
- Geographical Analysis
- Data Visualization
- Business Intelligence Reporting

## 🖼️ Dashboard Preview

Add screenshots of your actual report pages to the `images/` folder and use the following Markdown to display them.

### Executive Dashboard

![Executive Dashboard](images/executive-dashboard.png)

### Revenue Analysis

![Revenue Analysis](images/revenue-analysis.png)

### Expenses Analysis

![Expenses Analysis](images/expenses-analysis.png)

### Profit Analysis

![Profit Analysis](images/profit-analysis.png)

### Orders & Products

![Orders and Products](images/orders-and-products.png)

### Map Visuals

![Map Visuals](images/map-visuals.png)

### TreeMap

![TreeMap](images/treemap-analysis.png)

### Animated Bar Chart Race

![Animated Bar Chart Race](images/animated-bar-chart-race.png)

> Replace the sample image paths with the exact screenshot filenames you upload. The image files are not included automatically by this README.

## 🚀 How to Open the Project

1. Download or clone this GitHub repository.
2. Make sure Microsoft Power BI Desktop is installed.
3. Open `Bike Analysis Project Done.pbix` in Power BI Desktop.
4. If Power BI requests access to an external data source, configure the required source connection and refresh the data.
5. Explore the report pages using the page navigation and slicers.
6. If a custom visual is unavailable in your Power BI environment, install or enable the required visual where permitted.

**Note:** The PBIX file was the project artifact provided for this README. Separate source data files and external connection details were not supplied here, so refresh requirements may depend on the original data source configuration.

## 📌 Project Outcome

This project demonstrates the use of Power BI to build a multi-page, interactive sales analytics report. It brings together financial KPIs, product and customer analysis, returns, time-based measures, and geographical exploration in one report.

The project showcases practical business intelligence skills, including data modeling, DAX calculations, KPI reporting, interactive filtering, and data visualization.

## 👤 Author

**Your Name**

- GitHub: [Add your GitHub profile link](https://github.com/)
- LinkedIn: [Add your LinkedIn profile link](https://www.linkedin.com/)

---

<p align="center">
  <b>⭐ If you find this project useful, consider giving this repository a star!</b>
</p>
