# 📊 Data Analyst Internship – Task 8  
## Simple Sales Dashboard Design (Power BI)

---

## 🎯 Objective

The objective of this task was to design a clean and interactive sales dashboard that visually represents business performance across:

• Product Categories  
• Regions  
• Time (Month-Year)  

The dashboard helps business stakeholders quickly understand sales trends and make informed decisions.

---

## 🛠 Tools & Technologies Used

• Power BI Desktop  
• Superstore Sales Dataset (CSV)  
• Basic Data Modeling & Formatting  

---

## 📂 Dataset Overview

The dataset used contains the following important columns:

• Order Date  
• Region  
• Category  
• Sales  
• Profit  

These columns were used to analyze:

• Monthly Sales Trends  
• Regional Sales Performance  
• Category-wise Sales Distribution  

---

## 🔄 Data Preparation Steps

1. Imported CSV file into Power BI.
2. Ensured "Order Date" data type was set to Date.
3. Created a Month-Year column using DAX:

```DAX
MonthYear = FORMAT('superstore_sales_dataset'[Order Date], "MMM YYYY")
```

4. Used this column for time-series analysis.

---

## 📊 Visualizations Created

### 1️⃣ Line Chart – Sales Over Months
Shows monthly sales trend to identify peak and low-performing months.

X-Axis: Month-Year  
Y-Axis: Sum of Sales  

---

### 2️⃣ Clustered Bar Chart – Sales by Region
Compares total sales across different regions.

Y-Axis: Region  
X-Axis: Sum of Sales  

---

### 3️⃣ Donut Chart – Sales by Category
Displays percentage contribution of each product category.

Legend: Category  
Values: Sum of Sales  

---

### 4️⃣ Region Slicer
Added an interactive slicer to filter dashboard by region.

When a region is selected:
• Line chart updates  
• Bar chart updates  
• Donut chart updates  

This makes the dashboard dynamic and interactive.

---

## 🎨 Dashboard Design Principles Applied

• Clean white background  
• Consistent font sizing  
• Proper visual alignment  
• Limited and professional color palette  
• Clear and meaningful chart titles  

---

## 🔎 Key Insights from Dashboard

1. August recorded the highest sales among all months.
2. South region showed strong overall sales performance.
3. Technology category contributed the largest share of revenue.
4. Sales experienced a dip in July before increasing in August.

---

## 📈 Business Value

This dashboard allows stakeholders to:

• Monitor monthly sales trends  
• Compare regional performance  
• Identify top-performing product categories  
• Apply interactive filters for focused analysis  

---

## 📁 Files Included in Repository

• Superstore_Sales.csv  
• Task8_Sales_Dashboard.pdf (or screenshot)  
• Insights.txt  
• README.md  
• Interview_QA_Task8.md  

---

## 🚀 Author  
Vivek Kumar  

Beginner Data Analyst / Python Learner