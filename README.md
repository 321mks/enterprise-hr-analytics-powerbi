# Enterprise HR Analytics Dashboard (Power BI)

An end-to-end HR Analytics solution built in Power BI to monitor workforce trends, identify key drivers of employee attrition, analyze compensation vs. performance alignment, and support strategic workforce planning.

## Dashboard Pages Overview
* **Page 1 – Executive Overview:** Total Employees, Active Employees, Attrition Rate, Average Salary, Average Performance, Department-wise Headcount, Gender Distribution, Hiring Trend (Year-wise), and Salary Distribution.
* **Page 2 – Attrition Analysis:** Total Resigned Employees, Attrition Rate %, Attrition by Department, Age Group, Overtime, Salary Band, and Average Tenure of Resigned Employees.
* **Page 3 – Performance & Productivity:** Training Hours vs. Performance, Overtime vs. Performance, Performance by Department, and High Salary – Low Performance employee identification.
* **Page 4 – Workforce Demographics:** Age Distribution, Education Level Distribution, Gender vs. Salary Gap Analysis, and Marital Status vs. Attrition.
* **Page 5 – Advanced Analytics:** Rolling 12-Month Attrition Trend, YTD Hiring vs. YTD Attrition comparison, Employee Risk Score (based on Satisfaction, Overtime, and Performance), and Departmental Workforce Planning Insights.
* **Page 6 – Employee Details (Drill-Through):** Interactive employee-level detail view accessible via drill-through from summary visuals to inspect individual records, risk indicators, compensation, and performance metrics[cite: 1].

### Page 1 – Executive Overview
![Executive Overview](assets/page1-executive-overview.png)

### Page 2 – Attrition Analysis
![Attrition Analysis](assets/page2-attrition-analysis.png)

### Page 3 – Performance & Productivity
![Performance & Productivity](assets/page3-performance-productivity.png)

### Page 4 – Workforce Demographics
![Workforce Demographics](assets/page4-workforce-demographics.png)

### Page 5 – Advanced Analytics
![Advanced Analytics](assets/page5-advanced-analytics.png)

### Page 6 – Employee Details (Drill-Through)
![Employee Details](assets/page6-employee-details.png)

## Repository Contents
* `HR Analytics Report.pbix` — Interactive 6-page Power BI report and star-schema data model
* `data/Advanced_HR_Analytics_Dataset.csv` — Primary Employee Master dataset (500 records)
* `docs/Enterprise_HR_Analytics_Project_Requirement.docx` — Business requirements specification[cite: 1]

## Data Model & Key DAX Measures
* **Data Model:** Star schema with a dedicated Calendar/Date Table (`Year`, `Month`, `Quarter`) linked to `HireDate`, plus calculated columns for Age Group and Salary Band.
* **Core KPIs:**
  * `Total Employees = COUNT(Employee[EmployeeID])`
  * `Active Employees = CALCULATE(COUNT(Employee[EmployeeID]), Employee[EmploymentStatus] = "Active")`
  * `Total Attrition = CALCULATE(COUNT(Employee[EmployeeID]), Employee[EmploymentStatus] = "Resigned")`
  * `Attrition Rate = DIVIDE([Total Attrition], [Total Employees])`
  * `Average Salary = AVERAGE(Employee[Salary])`
  * `Average Performance = AVERAGE(Employee[PerformanceRating])`
* **High Salary – Low Performance Flag (Percentile Logic):**
  * Top 25% salary (`P75`) AND Bottom 25% performance (`P25`) using `PERCENTILEX.INC`[cite: 1].

## Business Impact
Enables HR leadership to proactively reduce attrition, detect high-risk employees, optimize compensation strategy, and make data-driven workforce decisions[cite: 1].