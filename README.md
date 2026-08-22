# AdventureWorks Performance Dashboard

End-to-end **Power BI** project built on the AdventureWorks dataset for a fictional sports and cycling company (bikes, accessories, clothing, etc.).

This project covers the full process from data cleaning to interactive dashboard development.

---

## Project Overview

The goal of this dashboard is to provide a clear and interactive view of business performance for decision-makers.  
It focuses on:

- Overall business health
- Sales trends
- Product performance
- Customer behavior
- Return analysis

The dashboard includes multiple pages designed for different levels of analysis (Executive, Product, and Customer views).

---

## Process

1. **Data Cleaning** – Used Power Query to clean and transform the raw data
2. **Data Modeling** – Built a proper star-schema style model with lookup tables
3. **DAX Measures** – Created multiple business measures and calculations
4. **Dashboard Development** – Designed interactive multi-page reports in Power BI

---

## Data Model

Main tables used in the model:

- Sales Data
- Returns Data
- Product Lookup
- Product Categories Lookup
- Product Subcategories Lookup
- Customer Lookup
- Territory Lookup
- Calendar Lookup
- Measure Table
- Price Adjustment (What-if parameter)
- Product Metric Selection

---

## Key Measures (DAX)

Some of the main measures created:

- Total Revenue, Profit, Orders, Returns
- Return Rate
- Revenue per Customer
- Rolling calculations (10-day / 90-day)
- Previous Month comparisons
- Adjusted Revenue / Profit (What-if analysis)
- Bike-specific metrics (Bike Sold, Bike Returns, Bike Return Rate)
- % of All Orders / Returns
- High Ticket Orders, Bulk Orders
- Target-related measures

---

## Dashboard Pages

### 1. Executive Dashboard
- High-level KPIs:  
  - Revenue: **$24.9M**  
  - Profit: **$10.5M**  
  - Orders: **25.2K**  
  - Return Rate: **2.2%**
- Revenue trending over time
- Orders by Category
- Monthly performance cards with previous month comparison

### 2. Product Detail
- Product-level performance analysis
- Gauge visuals for Revenue vs Target and Orders vs Target
- Price Adjustment what-if parameter
- Dynamic metric selection (Revenue, Profit, Orders, Returns, Return Rate)
- Trend analysis with trend lines

### 3. Customer Detail
- Total Customers: **17.4K**
- Average Revenue per Customer: **$1.4K**
- Customer segmentation by Income Level and Occupation
- Detailed customer table with Total Orders and Revenue
- Weekly customer trend

### 4. Map & Other Pages
- Geographic analysis
- Supporting tooltip pages

---

## Tools & Skills Used

- Power Query (Data cleaning & transformation)
- Power BI Data Modeling
- DAX (Measures & calculations)
- What-if Parameters
- Interactive visuals and filters
- Dashboard design & data storytelling

---

## Screenshots

### Executive Dashboard
![Exec Dashboard](images/exec-dashboard.png)

### Product Detail
![Product Detail](images/product-detail.png)

### Customer Detail
![Customer Detail](images/customer-detail.png)

---

## How to View

1. Download the `.pbix` file (if available in the repository)
2. Open it using **Power BI Desktop**
3. Explore the interactive filters, slicers, and what-if parameters

---

## Author

**Ali Aghili**  
Statistics Student | Aspiring Data Analyst  

- GitHub: [github.com/aliaghilii](https://github.com/aliaghilii)  
- LinkedIn: [linkedin.com/in/ali-aghili-4b9785363](https://www.linkedin.com/in/ali-aghili-4b9785363)
