# Sales Analysis with SQL and Power BI

## About this Project and What I did?

Cleaned and analyzed the AdventureWorks Sales dataset using T-SQL, then built a fully interactive Power BI dashboard covering sales, budget, and customer performance. Turned raw backup data into a report ready for real business decisions.

## Setup

- Required SQL Server (SQL Express) and Power BI Desktop
- Used two versions of the AdventureWorks data, Data Warehouse (DW) and Lightweight (LT). Restore instructions are available [here](https://docs.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver15&tabs=ssms)
- Compared DW and LT data to understand the difference between structured and unstructured data. This project worked primarily with the Data Warehouse version
- Updated the Data Warehouse data using [this SQL script](https://github.com/techtalkcorner/SampleDemoFiles/blob/master/Database/AdventureWorks/Update_AdventureWorksDW_Data.sql)

## Business Request and User Stories

[See the Business Request and User Stories file](https://github.com/ron-kothari/Sales_Analysis_With_SQL_PowerBI/blob/main/Example%20Business%20Request.docx)

Before touching any data, I read through a sample business request along with a demand overview and a set of filled out user stories, so I understood exactly what problem this analysis needed to solve.

## Cleaning the Data with T-SQL

- Learned the difference between fact tables and dimension tables
- Used the business request to identify which tables actually mattered for this analysis
- Prepared and transformed the relevant columns in SQL, using renamed columns, combined columns, commented scripts, clean formatting, WHERE clauses, ORDER BY, LEFT JOIN, CASE statements, and ISNULL functions

## Dashboard

<img width="900" height="520" alt="Sales dashboard preview 1" src="https://github.com/user-attachments/assets/9480ccf6-7bab-424b-b27b-38bb8c29b38c" />
<img width="900" height="520" alt="Sales dashboard preview 2" src="https://github.com/user-attachments/assets/10031307-6f90-4721-ac95-5689d64c3e41" />
<img width="900" height="520" alt="Sales dashboard preview 3" src="https://github.com/user-attachments/assets/7cf4cfd9-78fc-4df3-ae53-31d5ae102834" />

[Download the Power BI file](https://github.com/ron-kothari/Sales_Analysis_With_SQL_PowerBI/blob/main/Sales%20Report.pbix) to explore it interactively, or 

[view the PDF](https://github.com/ron-kothari/Sales_Analysis_With_SQL_PowerBI/blob/main/Sales%20Report.pdf) for a quick look at the dashboard.

## Building the Dashboard in Power BI

- Loaded and organized the data tables
- Connected tables to build out the data model
- Imported the Fact_Budget table
- Wrote calculated measures for the KPIs
- Designed the dashboard layout, including a custom visual import
- Built out a measure table, pie chart, line chart, bar charts, and a map graph
- Added top 10 rankings and a gradient color scale on the bar chart
- Included a customer details section and a pivot table

## Tools Used

- SQL Server (SQL Express) for data storage and querying
- T-SQL for cleaning and transforming data
- Power BI Desktop for data modeling and dashboard design
- Power Query for shaping and preparing tables
- DAX for calculated measures and KPIs

## Skills Learned

- Writing T-SQL queries with WHERE clauses, ORDER BY, LEFT JOIN, CASE statements, and ISNULL functions
- Understanding the difference between fact tables and dimension tables
- Reading a business request and translating it into a data analysis plan
- Building a data model with proper table relationships
- Creating calculated measures and KPIs with DAX
- Designing an interactive dashboard using slicers, custom visuals, and multiple chart types
- Presenting data findings in a way that is clear for business stakeholders
