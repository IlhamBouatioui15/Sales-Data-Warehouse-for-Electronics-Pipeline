# Sales Data Warehouse for Electronics Pipeline

## Project Description
This project aims to build a complete **Business Intelligence system** for analyzing the commercial performance of an electronics sales company. The main goal is to enable **data-driven decision making** by providing a robust data pipeline and interactive dashboards.

Key features include:
- A well-structured **Data Warehouse** using a snowflake schema
- End-to-end **ETL processes** using SQL Server Integration Services (SSIS)
- Automated daily data refresh through **SQL Server Agent jobs**
- **Interactive dashboards** with Power BI

---

## Educational Objectives
This project demonstrates skills in:

1. Designing a **Data Warehouse** with a snowflake schema
2. Developing a **complete ETL pipeline**:
   - Extracting data from multiple sources (CSV, Excel, databases, API)
   - Cleaning, transforming, enriching, and aggregating the data
   - Loading data into the Data Warehouse
3. Scheduling daily ETL jobs using **SQL Server Agent**
4. Building **interactive Power BI dashboards** with KPIs and visual charts

---

## Technologies Used
- **Microsoft SQL Server**
- **SQL Server Integration Services (SSIS)**
- **Power BI**
- **Python** (for data preprocessing and automation)

---

## Data Warehouse Schema
A **snowflake schema** was designed with the following structure:

### Fact Table
**FactSales** – contains measures such as:
- Quantity Sold
- Total Revenue
- Total Cost
- Profit Margin

### Dimension Tables

**Product Dimension**
- Brand
- Category
- Sub-category
- Rating

**Store Dimension**
- Country
- State
- Store

**Customer Dimension**
- Continent
- Country
- State
- City

**Time Dimension**
- Year
- Month
- Day

This schema supports **multi-level analysis** and dynamic filtering in Power BI for better insights.

---

## KPIs & Dashboards
The **Power BI dashboard** includes:

- **Revenue and Profit Margin** – displayed as cards
- **Sales by Store** – donut chart
- **Top 10 Products by Revenue** – bar chart
- **Customer Count and Transaction Count** – cards
- **Quantity Sold by Country** – map visualization
- **Annual Revenue Trends** – line chart

All KPIs are **dynamic** and respond to filters such as year, month, country, and brand.

---

## Usage
1. Clone the repository:
```bash
git clone https://github.com/IlhamBouatioui15/Sales-Data-Warehouse-for-Electronics-Pipeline.git
