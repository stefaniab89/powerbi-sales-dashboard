# 📊 Sales Dashboard | Power BI

An interactive Power BI dashboard built to analyze sales performance, customer activity, product categories, and regional sales.

This project demonstrates core Business Intelligence concepts including data modeling, KPI creation, DAX calculations, and interactive reporting.

---

## Dashboard Preview

> Add a screenshot of the dashboard here.

![Sales Dashboard](screenshots/dashboard.png)

---

## Features

- Interactive Power BI Dashboard
- Sales Performance Analysis
- KPI Cards
- Monthly Sales Trend
- Sales by Category
- Top Selling Products
- Regional Sales Analysis
- Interactive Filters (Region, Category, Date)

---

## KPIs

- Total Sales
- Orders
- Customers
- Average Order Value

---

## Dataset

The project contains three related datasets:

### Sales
- SaleID
- Date
- CustomerID
- ProductID
- Quantity
- UnitPrice
- Total

### Customers
- CustomerID
- Customer
- City
- Region

### Products
- ProductID
- Product
- Category
- Price

---

## Data Model

The dashboard is based on a relational model.

```
Customers (1)
        │
        │
Sales (*)
        │
        │
Products (1)
```

Relationships:

- Customers → Sales (CustomerID)
- Products → Sales (ProductID)

---

## Dashboard Visualizations

- KPI Cards
- Line Chart – Sales by Month
- Bar Chart – Sales by Category
- Top 10 Products
- Sales by Region
- Interactive Slicers

---

## Tools Used

- Power BI Desktop
- Power Query
- DAX
- Microsoft Excel
- Git
- GitHub

---

## Skills Demonstrated

- Data Import
- Data Cleaning
- Data Modeling
- Relationships
- KPI Design
- DAX Measures
- Interactive Reporting
- Business Intelligence
- Dashboard Design

---

## Repository Structure

```
powerbi-sales-dashboard/
│
├── data/
│   └── sales-data.xlsx
│
├── screenshots/
│   └── dashboard.png
│
├── Sales Dashboard.pbix
│
├── README.md
│
└── LICENSE
```

---

## Author

**Stefania-Anca Bolota**

GitHub:
```
https://github.com/stefaniab89
```