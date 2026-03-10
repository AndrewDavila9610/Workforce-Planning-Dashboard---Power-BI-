# Workforce Planning Dashboard — Power BI

## Overview

This dashboard is a self-built workforce planning tool developed to demonstrate enterprise-grade Power BI skills including advanced DAX, dynamic filtering, fiscal year logic, and cost ownership modeling. It was inspired by the types of reporting requirements encountered during a People Analytics internship, but **all data is entirely fake and AI-generated**. This project does not represent, replicate, or disclose any proprietary data, systems, or projects associated with Sony Pictures Entertainment or any other organization.

---

## Dashboard Pages

### 1. Executive Summary
The top-level view. Seven KPI cards summarize the full picture at a glance: Starting Budget, Dollar Change, Ending Budget, Severance Cost, Start HC, HC Change, and Future HC. Below the cards, four charts break down net savings by Leader 2, Business Unit, Action Type, and Action Timing — giving leadership an immediate read on where reductions are concentrated and when they take effect.
<img width="1282" height="723" alt="Screenshot 2026-03-09 224239" src="https://github.com/user-attachments/assets/9fd2abf6-81e4-4783-a28f-661ee5191412" />

### 2. Action Timing
Focused on the cadence of workforce changes over time. Key cards show reductions that are complete, pending, and due this month. A dual-axis combo chart tracks cumulative headcount reductions alongside cumulative net savings, making it easy to see whether the savings trajectory is on pace. An action composition stacked bar breaks down action types (Demote, Employee Retire, Position Add, etc.) by fiscal year. A matrix at the bottom cross-tabs net savings by Business Unit and year with expandable rows.
<img width="1286" height="720" alt="Screenshot 2026-03-09 224259" src="https://github.com/user-attachments/assets/02cc8cd0-4f32-4a7b-beee-4430ff857aa1" />

### 3. Headcount Change
Answers the question: *what happened to headcount and where?* Start HC, HC Change, Future HC, HC Change %, Reductions, and Additions are all surfaced as cards. A waterfall chart breaks down the headcount movement step by step (Position Add → Employee Retire → Position Removal → Total). A clustered bar compares Start vs Future HC by org level, and a matrix shows the same breakdown by Management Level with HC Change % highlighted in conditional formatting.
<img width="1285" height="729" alt="Screenshot 2026-03-09 224313" src="https://github.com/user-attachments/assets/c3cda994-9d9b-433e-bcca-e195e4516e22" />

### 4. Cost Owner Details
The most distinctive page in the dashboard. A dropdown lets the viewer select any Cost Owner — or view the full company — and all visuals update accordingly. The key insight this page surfaces is the **supervision gap**: an employee may roll up through one leadership hierarchy but be financially owned by a completely different leader. The "Not Supervised %" card quantifies exactly this — what percentage of a cost owner's headcount they own financially but do not directly supervise. Supporting visuals include a savings waterfall, a pie chart of savings by Business Unit, a gauge showing savings vs. the leader's target, a cost center breakdown table, and a scatter plot of net savings per HC change by country.
<img width="1278" height="724" alt="Screenshot 2026-03-09 224325" src="https://github.com/user-attachments/assets/0a847520-fa52-4778-b176-ca5fd94d0bae" />

### 5. Detailed Table View
A full granular record of all 1,000 employees with every field visible — Employee ID, Type, Org Level, Management Level, Lens flags, Business Unit, Division, Leader 2, Leader 3, and more. A dynamic record count card in the top right updates based on all active filters. A disclaimer note is pinned to the bottom confirming the data is synthetic.
<img width="1283" height="726" alt="Screenshot 2026-03-09 224339" src="https://github.com/user-attachments/assets/d2a2f371-2cbd-4756-b431-7b766d2602ff" />

### 6. Line Item Cost Summary
A clean financial summary table listing every cost component: Annual Salary, Bonus, Fringe, Reduction Savings, Demotion Savings, Promotion Cost, Position Add Cost, Net Savings, and Severance Cost. This gives finance stakeholders a single-pane view of the full cost model without navigating across pages.
<img width="350" height="327" alt="Screenshot 2026-03-09 224409" src="https://github.com/user-attachments/assets/75ad49e7-5c02-4ccc-83c0-0aef577bcdd7" />

---

## Key Technical Features

### Dynamic Lens Filter
A slicer allows users to toggle between three views: no filter, **People Lens** (employees flagged under Lens1), and **Finance Lens** (employees flagged under Lens2). Rather than duplicating every measure, a central `SelectedLens` measure drives a `SWITCH(TRUE(), ...)` pattern embedded in every metric. This keeps the data model clean and ensures all visuals respond consistently to a single selection.
 
### Fiscal Year-to-Date (FYTD) Slicer
The fiscal year runs April–March, not January–December. A date slicer lets users select any month and see all data from the start of that fiscal year through the selected date. The core challenge is that a naive month comparison breaks down across the fiscal boundary — March (month 3) would incorrectly rank before June (month 6) in a standard comparison. This was solved by remapping calendar months to fiscal positions using a MOD-based shift:
<img width="1001" height="831" alt="image" src="https://github.com/user-attachments/assets/32cb696f-1255-43f3-986d-ff33da9990dc" />

```dax
Fiscal Month = MOD(MONTH([Date]) - 4 + 12, 12) + 1
```

This makes April = 1, May = 2, ... March = 12, so comparisons across the fiscal year are always valid. The `SelectAsofFYTD` measure then filters records where the fiscal year matches and the fiscal month is less than or equal to the selected date's fiscal month.

### SUMX Pattern for Aggregations
All cost measures (salary, bonus, fringe, severance) use a `SUMX` + `FILTER` pattern to apply the FYTD filter at the Employee ID level before aggregating:

```dax
SUMX(
    FILTER(VALUES(Data[Employee ID]), CALCULATE([SelectAsofFYTD] = 1)),
    CALCULATE(MAX(Data[Annual Salary]))
)
```

A critical detail: `MAX` is used inside the iterator instead of `SUM`. Using `SUM` inside `SUMX` causes double-counting because it re-aggregates the entire table at each row rather than reading only the current employee's value. `MAX` safely returns the single row value since the iterator has already scoped to one Employee ID at a time.

### Bookmarks & Navigation
All page navigation is handled through bookmark buttons rather than the default Power BI tab bar, giving the dashboard a clean app-like feel. A hidden filter pane is also toggled via bookmark — a button reveals and collapses the filter panel without exposing the native Power BI filter pane UI, keeping the visual experience polished for executive viewers.

### Cost Owner Modeling
The cost ownership data model enforces a many-to-one relationship — each employee has exactly one cost owner, but cost owners can own employees across any Business Unit regardless of reporting hierarchy. A `Cost Owner L2` column resolves L3 cost owners up to their L2 for rollup reporting, enabling the dashboard to answer both "who owns this cost?" and "who is accountable at the L2 level?"

---

## Tools & Stack

| Tool | Purpose |
|------|---------|
| Power BI Desktop | Dashboard development |
| DAX | All measures and calculated columns |
| Python (pandas) | Synthetic data generation |
| Excel | Data staging |

---

## Data

All 1,000 records are synthetically generated using Python. The dataset covers a fictional entertainment studio org with three Business Units, six L2 leaders, six L3 leaders, and employees distributed across US and European locations. No real employee, financial, or organizational data is used anywhere in this project.

**Disclaimer:** This dashboard was independently developed for portfolio purposes using entirely synthetic, AI-generated data. It does not represent, replicate, or disclose any proprietary data, systems, or projects associated with Sony Pictures Entertainment or any other organization. The requirements reflected — fiscal year filtering, dynamic lenses, cost ownership modeling, workforce actions — are common workforce planning concepts used broadly across industries. The author encountered similar reporting challenges during a People Analytics internship, which served as general inspiration for the scope of this project.
