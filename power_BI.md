# Power BI – Introduction

## 1. What is Power BI?

Power BI is a Business Intelligence (BI) and Data Visualization tool developed by Microsoft.

It is used to collect, clean, transform, analyze, and visualize data to create interactive reports and dashboards.

**In simple words:**

Power BI helps us convert raw data into meaningful information using charts, graphs, tables, and dashboards.

### Example

Suppose a company has sales data containing:

- Product Name
- Sales Amount
- Customer Name
- Date
- City
- Quantity

Using Power BI, we can:

1. Calculate total sales.
2. Find the best-selling product.
3. Compare sales between different cities.
4. Analyze monthly sales.
5. Create interactive dashboards.

---

## 2. Why Do We Use Power BI?

Power BI is used to understand data and make better business decisions.

### Main Uses

1. **Data Visualization:** Convert data into charts and graphs.
2. **Data Analysis:** Analyze large amounts of data.
3. **Data Cleaning:** Remove duplicate and incorrect data.
4. **Data Transformation:** Change raw data into a useful format.
5. **Dashboard Creation:** Create interactive dashboards.
6. **Business Reporting:** Generate reports for business decisions.
7. **Data Connection:** Connect multiple data sources.

---

## 3. Important Features of Power BI

| Feature | Description |
|---|---|
| Data Visualization | Create charts, graphs and dashboards |
| Power Query | Clean and transform raw data |
| Data Modeling | Create relationships between tables |
| DAX | Perform calculations and analysis |
| Interactive Reports | Create interactive reports |
| Data Connectivity | Connect Excel, CSV, SQL and other sources |
| Power BI Service | Publish and share reports online |

---

## 4. Components of Power BI

Power BI has several important components.

### 1. Power BI Desktop

Power BI Desktop is a Windows application used to:

- Import data.
- Clean data.
- Transform data.
- Create relationships.
- Write DAX formulas.
- Create reports and dashboards.

### 2. Power BI Service

Power BI Service is an online cloud-based platform.

It is used to:

- Publish reports.
- Share reports with others.
- Create and manage dashboards.
- Access reports through a web browser.
- Schedule data refreshes (depending on configuration and licensing).

Website: https://app.powerbi.com/

### 3. Power BI Mobile

Power BI Mobile is an application used to view and interact with Power BI reports and dashboards on smartphones and tablets.

### 4. Power BI Report Server

Power BI Report Server allows organizations to host and manage Power BI reports on their own on-premises servers.

---

## 5. What is Power BI Desktop?

Power BI Desktop is the main application used by Data Analysts to create reports and dashboards.

### Main Tasks

1. Get Data
2. Transform Data
3. Create Data Models
4. Write DAX
5. Create Charts
6. Build Reports

Download: https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop

---

## 6. Important Tools in Power BI

### 1. Power Query

Power Query is a data cleaning and transformation tool.

It helps us:

- Remove duplicate rows.
- Handle NULL values.
- Rename columns.
- Change data types.
- Filter rows.
- Merge tables.

**Example:** Removing duplicate sales records from an Excel file.

### 2. Power Pivot / Data Modeling

Power Pivot is a data modeling technology.

It helps us:

- Create relationships between tables.
- Create data models.
- Perform calculations using DAX.
- Analyze multiple tables together.

In Power BI Desktop, these modeling capabilities are available through its Data Model and DAX features.

### 3. DAX (Data Analysis Expressions)

DAX is a formula language used in Power BI for calculations.

It is used to create:

- Measures
- Calculated Columns
- Calculated Tables

Example:

```dax
Total Sales = SUM(Sales[Sales_Amount])
```

This calculates the total sales amount.

### 4. Data Visualization

Power BI provides different types of charts and visuals.

Examples:

- Bar Chart
- Column Chart
- Line Chart
- Pie Chart
- Donut Chart
- Table
- Matrix
- Card
- Slicer

---

## 7. Supported Data Sources in Power BI

Power BI can connect to different types of data sources.

| Data Source | Description |
|---|---|
| Excel | Excel spreadsheets |
| CSV | Comma-separated files |
| MySQL | Relational database |
| SQL Server | Microsoft database |
| PostgreSQL | Relational database |
| Web | Online data sources |
| JSON | JSON files |
| SharePoint | SharePoint data |

---

## 8. Power BI Workflow

A Data Analyst generally follows these steps:

### Step 1: Get Data

Import data from Excel, CSV, SQL databases, etc.

### Step 2: Data Cleaning

Use Power Query to clean raw data.

### Step 3: Data Modeling

Create relationships between multiple tables.

### Step 4: Data Analysis

Use DAX to perform calculations.

### Step 5: Data Visualization

Create charts, graphs, cards and tables.

### Step 6: Dashboard / Report

Build an interactive report to understand the data.

### Step 7: Publish

Publish the report to Power BI Service to share it with others.

---

## 9. Power BI vs Excel

| Power BI | Excel |
|---|---|
| Mainly used for data analysis and visualization | Used for spreadsheets and calculations |
| Creates interactive reports | Creates worksheets and charts |
| Handles data models and relationships | Supports relationships through its Data Model |
| Uses DAX and Power Query | Uses formulas, Power Query and DAX in the Data Model |
| Designed for interactive business reporting | Designed for general spreadsheet work |

---

## 10. Power BI vs Tableau

| Power BI | Tableau |
|---|---|
| Developed by Microsoft | Developed by Salesforce |
| Integrates with Microsoft products | Strong data visualization capabilities |
| Uses DAX | Uses Tableau calculations |
| Power BI Desktop is available free | Tableau Public is available free with public publishing limitations |
| Power BI Service provides cloud reporting | Tableau Cloud provides cloud reporting |

---

## 11. Advantages of Power BI

1. Easy to learn for beginners.
2. Provides interactive dashboards.
3. Supports multiple data sources.
4. Provides powerful data visualization.
5. Supports data cleaning and transformation.
6. Supports large datasets with suitable data models and configurations.
7. Integrates with Microsoft products.
8. Helps businesses make data-driven decisions.

---

## 12. Limitations of Power BI

1. Some advanced features require paid licenses.
2. Very large datasets may require optimization.
3. DAX can be difficult for beginners.
4. Some data connections require gateways or additional configuration.
5. Advanced reports require knowledge of data modeling.
