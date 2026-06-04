# Date: June 4, 2026
# Topics Covered — DAX Basics

---

## What is DAX?
Data Analysis Expressions.
Power BI's formula language for calculations.
Like Excel formulas but dynamic — updates with slicers.

---

## How to Create a Measure
Home tab → New measure →
type formula in formula bar → Enter
Measure appears in Fields panel with calculator icon.

---

## 5 Measures I Created

### 1. Total Applications
Total Applications = COUNTROWS(loans)
Result: 614
What it does: Counts all rows in table.

### 2. Total Approved
Total Approved =
COUNTROWS(FILTER(loans, loans[Loan_Status] = "Y"))
Result: 422
What it does: Counts only rows where status is Y.

### 3. Total Rejected
Total Rejected =
COUNTROWS(FILTER(loans, loans[Loan_Status] = "N"))
Result: 192

### 4. Approval Rate %
Approval Rate % =
DIVIDE(
    COUNTROWS(FILTER(loans,loans[Loan_Status]="Y")),
    COUNTROWS(loans),
    0
) * 100
Result: 68.73%
What it does: Divides approved by total, converts to %.

### 5. Avg Loan Amount
Avg Loan Amount = ROUND(AVERAGE(loans[LoanAmount]),2)
Result: 144.29

---

## Key DAX Functions

| Function    |         What It Does              |                Example         |
|-------------|-----------------------------------|--------------------------------|
| COUNTROWS() | Counts rows in a table            | COUNTROWS(loans) = 614         |
| FILTER()    | Filters table by condition        | FILTER(loans, Loan_Status="Y") |
| DIVIDE()    | Safe division with error handling | DIVIDE(422, 614, 0) = 0.687    |
| AVERAGE()   | Calculates average of column      | AVERAGE(loans[LoanAmount])     |
| ROUND()     | Rounds to decimal places          | ROUND(144.287, 2) = 144.29     |
| SUM()       | Adds all values in column         | SUM(loans[LoanAmount])         |
| CALCULATE() | Changes filter context            | CALCULATE(SUM(), filter)       |

---

## Why DIVIDE Instead of Dividing Normally?

Normal division: 422 / 614
Problem: if 614 is ever 0 — crashes with error

DIVIDE(422, 614, 0)
Solution: if denominator is 0 — returns 0 safely

Always use DIVIDE for division in DAX.

---

## DAX vs Excel vs SQL Comparison

| What I want    |       SQL     |      Excel     |         DAX         |
|----------------|---------------|----------------|---------------------|
| Count all rows | COUNT(*)      | COUNT(A:A)     | COUNTROWS(table)    |
| Count filtered | COUNT + WHERE | COUNTIF        | COUNTROWS(FILTER()) |
| Average        | AVG()         | AVERAGE()      | AVERAGE(table[col]) |
| Safe division  | col1/col2     | IFERROR(a/b,0) | DIVIDE(a,b,0)       |

---

## Dashboard After Adding Measures

Top row of cards:
Total Apps: 614
Approval Rate: 68.73%
Approved: 422
Rejected: 192

All cards update dynamically when slicers are clicked.

---

## What Confused Me Today
I got confused more while writing formulas in dax, because all were similar to SQl and Excel.

## How I Solved It
I  learned formulas and practiced.Continous practice helped a lot.

---

## Practice File
See practice files: 1.powerbi_03_dax.pbix
                    2.powerbi_03_dax_basics.pbix
                    3.powerbi_03_dashboard.png
---

## Tomorrow's Topics
Drill-through and bookmarks