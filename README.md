# 🏢 Gulf Traders LLC — Sales Performance Dashboard

## 📌 Project Overview
An interactive Power BI dashboard analyzing the sales 
performance of a UAE-based trading company across regions, 
products, and salespersons for the year 2024.

## 🎯 Business Problem
The company needed a centralized view to:
- Track revenue performance across UAE regions
- Identify top and underperforming salespersons
- Understand product category contribution to revenue
- Monitor monthly revenue trends

## 📊 Dashboard Pages
### Page 1 — Sales Overview
- Total Revenue, Orders, Avg Order Value, Quantity KPIs
- Revenue by Region (Dubai, Abu Dhabi, Sharjah)
- Monthly Revenue Trend
- Revenue by Category (Electronics vs Furniture)
- Interactive slicers by Region and Salesperson

### Page 2 — Performance Analysis
- Revenue by Salesperson
- Revenue by Product
- Profit Margin % (29.70%)
- Salesperson detail table

## 🧮 DAX Measures Used
- Total Revenue = SUM(Sales[Total_Sale])
- Total Orders = COUNTROWS(Sales)
- Avg Order Value = DIVIDE([Total Revenue],[Total Orders])
- Total Quantity = SUM(Sales[Quantity])
- Dubai Revenue = CALCULATE([Total Revenue],
                  Sales[Region]="Dubai")
- Profit Margin % = DIVIDE(Revenue - Cost, Revenue) * 100

## 💡 Key Insights
- Dubai contributes the highest regional revenue
- Video Conference Systems are the top revenue product
- Electronics drive 87.54% of total revenue
- Ahmed is the top performing salesperson
- Profit margin of 29.70% shows room for improvement

## 🛠️ Tools Used
- Microsoft Power BI Desktop
- Microsoft Excel (Data Source)
- DAX (Data Analysis Expressions)

## 📁 Files
- `GulfTraders_SalesDashboard_2024.pbix` - Power BI file
- `GulfTraders_Dataset.xlsx` - Raw data source

## 👤 Author
Fidha Nesrin M
https://www.linkedin.com/in/fidha-nesrin-50832b381
