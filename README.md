# 📊 Excel Sales Performance Dashboard (July–August 2022)

## 🧠 Project Overview
This project analyses sales performance data for the months **July–August 2022** using Microsoft Excel.  
It demonstrates key data analysis skills including **data cleaning, transformation, visualization, and forecasting**.  
The workbook is structured across several sheets, each serving a specific analytical purpose.

---

## 📂 File Contents

### 1️⃣ Data Sheet
Contains detailed sales records including:
- **Date**, **Sales Rep**, and **Shift Type**
- **Cost Price** and **Selling Price**
- Automatically calculated **Profit**, **Profit %**, **Commission**, and **Weekday**

Formulas such as `=F4-E4`, `=IFERROR(IFS(...))`, and `=WEEKDAY(B4,11)` are used to perform core calculations.  
This sheet forms the foundation for all visualizations and summaries.

---

### 2️⃣ Reference Data
Includes lookup tables used throughout the workbook:
- **Commission tiers:** Below 12% = 0%, 12–20% = 0.5%, Above 20% = 1.5%
- **Weekday mappings:** Numeric weekday values converted into names (Mon–Fri)

These reference tables automate key calculations and ensure consistency across the workbook.

---

### 3️⃣ Dashboard
An interactive **Sales Dashboard** summarizing the dataset through:
- **KPI Section:** Total Profit, Total Sales, Best Day, Top Sales Rep  
- **Pie Chart:** Total Profit by Weekday  
- **Bar Chart:** Total Profit by Sales Rep  
- **Forecast Line Chart:** Future profit projections with confidence intervals  

This dashboard provides a quick, at-a-glance view of overall business performance and insights.

---

### 4️⃣ PivotChart
A dynamic visualization built from a PivotTable showing:
- **Sum of Profit by Sales Rep**
- **Percentage contribution to total profit**

This chart validates dashboard results and allows for deeper comparative analysis.

---

### 5️⃣ Predictions
Applies Excel’s built-in **Forecast Sheet** tool to predict future profits.  
Includes:
- Forecast trend line  
- Upper and lower confidence bounds  

This demonstrates introductory predictive analytics within Excel.

---

## 📈 Key Insights
- **Total Sales:** £113,425.75  
- **Total Profit:** £10,985.31  
- **Best Day:** Tuesday  
- **Top Sales Rep:** Jacob  
- **Forecast:** Indicates gradual upward trend with moderate profit stability  

---

## 🧩 Skills Demonstrated
- Advanced Excel formulas and data automation  
- KPI development and data visualization  
- PivotTables and dynamic charting  
- Forecasting and predictive analytics  
- Dashboard design and layout presentation  
