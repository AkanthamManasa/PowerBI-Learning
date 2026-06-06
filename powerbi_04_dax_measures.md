# Date: June 6, 2026
# Topics Covered — Drill-through, Bookmarks, Publish to Web

---

## What I Learned Today
Added multiple pages, drill-through navigation and
bookmarks for saved views

---

## Multiple Pages

### Why Multiple Pages?
Each page answers a different business question.
Keeps dashboard clean and focused.

### My Pages
Page 1 — Overview: KPI cards + pie + bar + slicers
Page 2 — Education Analysis: education breakdown
Page 3 — Property Area Detail: drill-through target

---

## Drill-Through

### What it does
Right click a data point → jump to a detail page
filtered to that specific value.

### How to set up
1. Create a detail page
2. Add visuals on detail page
3. Drag a column into "Drill through" box
4. Go back to main page
5. Right click a data point → Drill through → detail page

### My Example
Right click Semiurban bar →
Drill through to Property Area Detail page →
See only Semiurban data in detail

### Real World Use
Manager sees summary → clicks on
underperforming region → drill through shows
detailed breakdown without running new queries.

---

## Bookmarks

### What it does
Saves current state of dashboard:
which filters are selected, which visuals show.
Switch between saved states with one click.

### How to create
View tab → Bookmarks panel → Add →
set filters → Add another bookmark

### My Bookmarks
Bookmark 1: Graduate View
Bookmark 2: Not Graduate View

### Bookmark Buttons
Insert → Buttons → Blank →
Format → Action → Bookmark →
select bookmark name

---

## Dashboard Final Structure

Page 1 Overview:
- Text box title at top
- 4 KPI cards (614, 68.73%, 422, 192)
- Pie chart: Approval Status
- Bar chart: Applications by Area
- 2 Slicers: Education + Property Area
- 2 Bookmark buttons

Page 2 Education Analysis:
- Bar chart: Applications by Education
- Clustered bar: Approved vs Rejected by Education
- Card: Avg Income
- Slicer: Property Area

Page 3 Property Area Detail (Drill-through):
- 2 Cards: Total Apps + Approval Rate
- Bar chart: Loan Status
- Table: detailed data

---

## What Confused Me Today
Confused how to format the cards,slicers and charts.

## How I Solved It
By seeing some dashboards in linkedIn , got some idea and arranged.
---

## Practice File
See: practice/powerbi_04_dax_measures.pbix

## Screenshots
1.powerbi_04_page1_overview.png
2.powerbi_04_page2_education.png
3.powerbi_04_page3_detail.png
---

## Tomorrow's Topics
DAX revision