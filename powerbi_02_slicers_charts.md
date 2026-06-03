# Date: June 3, 2026
# Topics Covered — Slicers, Pie Chart and Card Visual

---

## What I Learned Today
Built my first proper dashboard layout with
multiple visuals that interact with each other
through slicers.

---

## Concepts Covered

### Card Visual
**What it does:**
Shows one single important number (KPI).
Used for: Total applications, approval rate,
revenue figures — any headline metric.

**How to create:**
Visualizations panel → Card icon →
drag field → select Count/Sum/Average

**My example:**
Total Applications card showing 614

**Real world use:**
Executive dashboards always start with KPI cards.
CEO wants to see headline numbers first.

---

### Pie Chart
**What it does:**
Shows proportions of a whole.
Best for 2-4 categories only.

**How to create:**
Visualizations → Pie chart →
Legend: category column
Values: measure column (Count/Sum)

**My example:**
Loan Status pie: Y=68.73%, N=31.27%

**SQL equivalent:**
SELECT Loan_Status, COUNT(*) FROM loans
GROUP BY Loan_Status

---

### Slicer
**What it does:**
Interactive filter for entire dashboard.
Click a value → all visuals update automatically.

**How to create:**
Visualizations → Slicer →
Field: column you want to filter by

**My example:**
Slicer 1: Education (Graduate/Not Graduate)
Slicer 2: Property_Area (Urban/Semiurban/Rural)

**Real world use:**
Managers use slicers to explore data themselves
without needing an analyst to run new queries.
This is self-service analytics.

---

### Dashboard Layout
Professional layout rule:
- KPI cards at TOP (headline numbers)
- Main charts in MIDDLE (key analysis)
- Slicers on RIGHT SIDE (filters)
- One insight per visual

---

## Power BI vs SQL vs Excel

| What I want to see | SQL | Excel | Power BI |
|---|---|---|---|
| Count by category | GROUP BY | Pivot Table | Bar chart |
| Proportion % | COUNT/SUM | Pie chart | Pie chart |
| Filter by value | WHERE | Filter | Slicer |
| Headline number | SELECT COUNT | SUM formula | Card |

---

## Visuals I Built Today
1. Card — Total Applications (614)
2. Card — Total Approved (422)
3. Pie chart — Loan Status Y vs N
4. Bar chart — Applications by Property Area
5. Slicer — Education
6. Slicer — Property Area

---

## What Confused Me Today
didn't got confused


---

## Screenshots
See: powerbi_02_dashboard.png

---

## Tomorrow's Topics
DAX basics: CALCULATE, SUM, COUNTROWS
Create Approval Rate % measure