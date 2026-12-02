# Superstore Sales Dashboard | Power BI Data Analytics Project

## Project Overview

The **Superstore Sales Dashboard** is an interactive data analytics and visualization project developed using Microsoft Power BI Desktop. The project focuses on analyzing sales performance, profitability, product categories, regional performance, customer information, and order-level details using the Sample Superstore Sales Dataset.

The main objective of this project is to transform raw sales data into meaningful business insights through data cleaning, data transformation, interactive visualizations, KPI cards, slicers, filters, and cross-filtering.

The report provides an easy-to-understand interface that allows users to explore business performance, identify sales trends, compare product categories, analyze regional profitability, and examine individual order details.

This project was completed as part of **Power BI Practical Report 1 (PR 1)** at Red & White Skill Education.

---

## Project Information

| Project Detail | Description |
|---|---|
| Project Name | Superstore Sales Dashboard |
| Project Type | Data Analytics and Business Intelligence |
| Institute | Red & White Skill Education |
| Subject | Power BI |
| Practical Report | PR 1 |
| Tool | Microsoft Power BI Desktop |
| Dataset | Sample Superstore Sales Dataset |
| Dataset Source | Kaggle |
| File Format | CSV |
| Original Dataset Records | 9,994 Rows |
| Original Dataset Columns | 21 |
| Report Pages | 3 |
| Visualization | Interactive Dashboard |
| Project Status | Completed |

---

## Project Objectives

The main objectives of this project are:

- Connect Power BI Desktop with a CSV dataset.
- Understand and explore the Power Query Editor interface.
- Perform data cleaning and transformation using Power Query.
- Identify and correct column data types.
- Remove unnecessary columns and handle missing values.
- Filter records based on business requirements.
- Create meaningful KPI cards for business performance analysis.
- Develop interactive charts to analyze sales and profit.
- Compare sales performance across different product categories.
- Analyze profitability across different geographical regions.
- Implement slicers and filters for interactive analysis.
- Configure cross-filtering between report visuals.
- Apply a professional report theme and consistent formatting.
- Create a dedicated Home Page with navigation buttons.
- Develop a detailed Order Details page for transaction-level analysis.

---

## Dataset Information

The project uses the **Sample Superstore Sales Dataset**, which contains historical sales transaction information for a retail business.

### Dataset Source

Kaggle – Sample Superstore Sales Dataset

https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

### Dataset Statistics

| Attribute | Details |
|---|---|
| Dataset Name | Sample Superstore Sales Dataset |
| Original Records | 9,994 |
| Original Columns | 21 |
| File Format | CSV |
| Data Type | Retail Sales Transaction Data |

### Dataset Columns

The original dataset contains the following fields:

| Column Name | Description |
|---|---|
| Row ID | Unique row identifier |
| Order ID | Unique order identification number |
| Order Date | Date when the order was placed |
| Ship Date | Date when the order was shipped |
| Ship Mode | Shipping method used |
| Customer ID | Unique customer identification |
| Customer Name | Name of the customer |
| Segment | Customer segment |
| Country | Country of the transaction |
| City | Customer city |
| State | Customer state |
| Postal Code | Postal code |
| Region | Geographical sales region |
| Product ID | Unique product identification |
| Category | Main product category |
| Sub-Category | Product sub-category |
| Product Name | Name of the product |
| Sales | Sales amount |
| Quantity | Number of products sold |
| Discount | Discount applied |
| Profit | Profit generated |

---

## Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and data visualization |
| Power Query Editor | Data cleaning and transformation |
| DAX | Data analysis and calculations where required |
| CSV Dataset | Source data |
| GitHub | Project documentation and version control |

---

# Project Structure

The Power BI report is divided into three main pages:

1. Home Page
2. Sales Dashboard
3. Order Details

Each page has a different purpose and provides a user-friendly experience for exploring sales information.

---

# 1. Home Page

The Home Page is the starting point of the Power BI report.

It provides a professional landing interface with a blue-themed sales analytics design.

### Main Features

- Professional dashboard title.
- Welcome section for users.
- Sales analytics theme.
- Interactive navigation buttons.
- Sales performance overview.
- Product analysis section.
- Regional insights section.
- Customer overview section.

### Navigation Buttons

Two main navigation buttons are available:

**View Dashboard**

Redirects users to the main Sales Dashboard page.

**Order Details**

Redirects users to the Order Details page.

The Home Page makes navigation between report pages simple and convenient.

### Screenshot

![Home Page](Superstore-Sales-Dashboard/Screenshorts/Home_Page.png)


---

# 2. Sales Dashboard

The Sales Dashboard is the main analytical page of the project.

It provides an overview of business performance using KPI cards, charts, slicers, and regional analysis.

### 2.1 Key Performance Indicators (KPIs)

Four KPI cards are created to display important business metrics.

| KPI | Description | Dashboard Value |
|---|---|---:|
| Total Sales | Overall revenue generated | 1.50M |
| Total Profit | Total profit earned | 178.57K |
| Total Quantity | Total quantity of products sold | 25K |
| Average Discount | Average discount offered | 16% |

These KPI cards help users understand the overall business performance quickly.

### 2.2 Sales Performance by Product Category

A horizontal bar chart is created to analyze total revenue generated by different product categories.

**Categories Included:**

- Technology
- Furniture
- Office Supplies

This visualization helps compare the revenue contribution of each product category.

### 2.3 Profit by Region

A horizontal bar chart is used to compare profit generated across four geographical regions.

**Regions Included:**

- West
- East
- South
- Central

This visualization helps identify the regions contributing the most profit.

### 2.4 Regional Insights

A regional visual is included to provide an overview of the four sales regions:

- Central
- South
- East
- West

Users can explore geographical performance through regional selections.

### 2.5 Total Sales by Category

A column chart displays sales performance across the three major product categories.

It helps compare the contribution of Technology, Furniture, and Office Supplies to total sales.

### 2.6 Sales Performance by Sub-Category

A horizontal bar chart displays sales performance across different product sub-categories.

The visualization helps identify high-performing product groups, including:

- Chairs
- Phones
- Storage
- Tables
- Binders

This analysis helps understand which product sub-categories contribute significantly to overall sales.

### 2.7 Category Slicer

A Category slicer is provided to filter the dashboard based on product categories.

Available selections:

- Furniture
- Office Supplies
- Technology

Users can select a category to explore the related sales and profit information.

### 2.8 Regional Filtering

The regional selection visual allows users to explore business performance for individual regions.

### 2.9 Interactive Visualizations

The dashboard supports interactive visual analysis through cross-filtering and visual interactions.

Selecting a data point in one visual can filter or highlight related information in other visuals, depending on the configured interaction settings.

This makes the dashboard more dynamic and useful for business analysis.

## KPI Measures

The dashboard includes four key performance indicators to monitor overall business performance.

| KPI | DAX Measure | Description |
|---|---|---|
| Total Sales | `Total Sales = SUM(Orders[Sales])` | Calculates total revenue generated. |
| Total Profit | `Total Profit = SUM(Orders[Profit])` | Calculates total profit earned. |
| Total Quantity | `Total Quantity = SUM(Orders[Quantity])` | Calculates the total quantity of products sold. |
| Average Discount | `Average Discount = AVERAGE(Orders[Discount])` | Calculates the average discount offered. |

### DAX Measures

**1. Total Sales**
```dax
Total Sales = SUM(Orders[Sales])
```

**2. Total Profit**
```dax
Total Profit = SUM(Orders[Profit])
```

**3. Total Quantity**
```dax
Total Quantity = SUM(Orders[Quantity])
```

**4. Average Discount**
```dax
Average Discount = AVERAGE(Orders[Discount])
```

These measures dynamically calculate KPI values based on the selected slicers and filters in the dashboard.

### Screenshot

![Sales Dashboard](Superstore-Sales-Dashboard/Screenshorts/Sales_Dashboard.png)


---

# 3. Order Details Page

The Order Details page provides a detailed tabular view of individual sales transactions.

Unlike the main dashboard, which focuses on summarized business performance, this page allows users to explore detailed order-level information.

### Information Included

The table contains fields such as:

- Region Code
- Order Year
- Order Number
- Year
- Quarter
- Month
- Day
- Customer Name
- Product Name
- Category
- Sales Information

### Main Features

- Detailed transaction-level information.
- Customer identification.
- Product-level information.
- Order date analysis.
- Year, quarter, month, and day information.
- Region code identification.
- Tabular sales information.
- Total row for aggregated values.

This page is useful for examining individual transactions and understanding the details behind the summarized dashboard results.

### Screenshot

![Order Details](Superstore-Sales-Dashboard/Screenshorts/Order_Details.png)


---

# Data Cleaning and Transformation

Data preparation was performed using the Power Query Editor in Power BI Desktop.

The purpose of this stage was to prepare the original dataset for accurate analysis and visualization.

### Power Query Tasks

The following transformations were included in the project workflow:

| No. | Transformation | Description |
|---|---|---|
| 1 | Connect to Dataset | Imported the Superstore CSV file into Power BI. |
| 2 | Explore Power Query | Identified Queries Pane, Data Preview, and Applied Steps. |
| 3 | Data Profiling | Enabled Column Quality, Column Distribution, and Column Profile. |
| 4 | Rename Columns | Renamed selected columns for better readability. |
| 5 | Change Data Types | Corrected date, decimal, and whole number data types. |
| 6 | Remove Null Values | Checked important columns such as Sales and Profit for null values. |
| 7 | Filter Rows | Retained Consumer and Corporate segments. |
| 8 | Split Column | Split Order ID using the hyphen delimiter to extract the region code. |
| 9 | Remove Unnecessary Columns | Removed Row ID, Country, and Postal Code. |
| 10 | Close and Apply | Loaded the transformed data into the Power BI data model. |

### Data Type Configuration

The following data types were considered:

| Column | Data Type |
|---|---|
| Order Date | Date |
| Sales | Decimal Number |
| Quantity | Whole Number |
| Discount | Decimal Number |
| Profit | Decimal Number |

These transformations help maintain data consistency and improve the accuracy of visual analysis.

---

# Power BI Tasks Completed

The project follows the 13-task structure provided in the Practical Report 1 instructions.

| Task No. | Task Description |
|---|---|
| 1 | Connect to Data Source |
| 2 | Explore Power Query Editor |
| 3 | Perform Table Transformations |
| 4 | Explore Fields Pane |
| 5 | Explore Visualizations Pane |
| 6 | Create KPI Cards |
| 7 | Create Bar Charts |
| 8 | Format Visuals, Titles, Colours, and Data Labels |
| 9 | Add Slicers |
| 10 | Configure Filter Panel |
| 11 | Report Page Formatting |
| 12 | Apply Theme |
| 13 | Configure Visual Interactions and Cross-Filtering |

---

# Dashboard Design and Formatting

A professional blue-themed design was used throughout the report.

### Design Elements

- Blue and white colour combination.
- Professional dashboard headings.
- Consistent typography.
- KPI cards with clear numerical values.
- Organized chart layouts.
- Informative chart titles.
- Consistent visual spacing.
- Navigation buttons on the Home Page.
- Light background for better readability.

### Report Formatting

The report follows the 16:9 page layout specified in the practical instructions.

The visuals are arranged to maintain a clean and structured dashboard appearance.

---

# Key Business Insights

The dashboard provides several useful business insights.

### 1. Overall Sales Performance

The Total Sales KPI displays approximately 1.50M in revenue, providing a quick overview of business sales performance.

### 2. Profitability

The Total Profit KPI displays approximately 178.57K, helping users understand the overall profit generated.

### 3. Product Category Analysis

Technology, Furniture, and Office Supplies contribute significantly to total sales.

The category charts allow users to compare their individual performance.

### 4. Regional Profitability

The Profit by Region chart highlights differences in profitability across West, East, South, and Central regions.

### 5. Product Sub-Category Performance

The Sales Performance by Sub-Category chart helps identify important product groups contributing to overall revenue.

### 6. Discount Analysis

The Average Discount KPI displays approximately 16%, providing an overview of the discount level.

### 7. Detailed Order Analysis

The Order Details page allows users to examine customer, product, date, and sales information at the transaction level.

---

# Project Learning Outcomes

Through this project, I gained practical experience in:

- Importing CSV datasets into Power BI.
- Understanding the Power BI Desktop interface.
- Working with Power Query Editor.
- Performing data cleaning and transformation.
- Managing data types.
- Filtering and splitting columns.
- Understanding the Fields and Visualizations panes.
- Creating KPI cards.
- Developing bar and column charts.
- Working with slicers and filters.
- Configuring cross-filtering and visual interactions.
- Applying themes and formatting.
- Designing professional dashboard layouts.
- Creating report navigation buttons.
- Presenting business information through interactive dashboards.

---

# Repository Structure

The GitHub repository can be organized using the following structure:

```text
Superstore-Sales-Dashboard/
│
├── Dataset/
│   └── Sample - Superstore.csv
│
├── PowerBI/
│   └── Superstore_Sales_Dashboard.pbix
│
├── Screenshots/
│   ├── Home_Page.png
│   ├── Sales_Dashboard.png
│   └── Order_Details.png
│
└── README.md
```

---

# How to Use This Project

Follow these steps to explore the project:

1. Clone or download this GitHub repository.
2. Open the PowerBI folder.
3. Download the `.pbix` file.
4. Install and open Microsoft Power BI Desktop.
5. Open the Superstore Sales Dashboard file.
6. If required, update the dataset source path.
7. Refresh the data.
8. Navigate through the Home Page, Sales Dashboard, and Order Details pages.
9. Use slicers and interactive visuals to explore the data.

---

# Dataset Credits

The dataset used in this project is the Sample Superstore Sales Dataset available on Kaggle.

**Dataset Source:**

https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

The dataset is used for educational and analytical purposes.

---

# Conclusion

The Superstore Sales Dashboard demonstrates how raw retail transaction data can be transformed into an interactive business intelligence report using Microsoft Power BI.

By combining data cleaning, transformation, KPI cards, charts, slicers, filters, and interactive report pages, the project provides a structured approach to analyzing sales performance and profitability.

The three-page report makes it easier to navigate between the main dashboard and detailed order information.

Overall, this project strengthened my practical understanding of Power BI, data preparation, data visualization, and business intelligence reporting.

---

## Author

**Vishakha Maisuriya**

GitHub: [@vishakhamaisuriya17-hub](https://github.com/vishakhamaisuriya17-hub)

## Project Repository

[Superstore Sales Dashboard – Power BI](https://github.com/vishakhamaisuriya17-hub/Superstore-Sales-Dashboard-Power-BI)

---
**Developed by Vishakha Maisuriya | Power BI Project**

**Project:** Superstore Sales Dashboard

**Tool:** Microsoft Power BI Desktop

**Institute:** Red & White Skill Education

**Subject:** Power BI – Practical Report 1

