# Date: June 2, 2026
# Topics Covered — Basics and Interface

---

## What I Learned Today
Power BI is a business intelligence tool for creating
interactive dashboards and reports. It connects to data
sources and creates visual stories from data.

---

## Power BI Interface — 3 Main Views

### Report View (first icon)
Where you build visuals and dashboards.
The canvas is where charts appear.

### Data View (second icon)
Shows raw data like an Excel spreadsheet.
Used to check if data loaded correctly.

### Model View (third icon)
Shows relationships between tables.
Used when working with multiple tables.

---

## Right Side Panels

### Visualizations Panel
Contains all chart types:
Bar chart, Line chart, Pie chart, Card, Table,
Slicer, Matrix, Scatter plot and more.

### Fields Panel
Shows all columns from your loaded data.
Drag columns into visual fields to build charts.

---

## How to Build a Visual — 3 Steps
1. Click a chart type in Visualizations panel
2. Drag columns from Fields into X-axis and Y-axis
3. Power BI builds the chart automatically

---

## How to Load Data
Home tab → Get Data → Text/CSV →
select file → Load

---

## First Visual I Built
Bar chart: Property Area vs Count of Applications
X-axis: Property_Area
Y-axis: Count of Loan_ID

Finding: Semiurban has most applications

---

## SQL vs Power BI Comparison
SQL: SELECT Property_Area, COUNT(*) FROM loans
     GROUP BY Property_Area
Power BI: Drag Property_Area to X-axis,
          COUNT(Loan_ID) to Y-axis
Same result — different method.

---

## What Confused Me Today
confused after data loaded.I didn't find data ,got confusing on setting fields value.

## How I Solved It
I got to know through google.

---

## Practice File
See: practice/powerbi_01_first_dashboard.pbix

---

## Tomorrow's Topics
- Slicers and filters
- Pie chart and Card visual
- Formatting visuals (titles, colors)