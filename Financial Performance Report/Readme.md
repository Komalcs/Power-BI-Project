# Financial Performance Report Dashboard

An interactive, multi-page **Financial Performance Report Dashboard** designed to track, analyze, and visualize revenue, expenses, profitability, and operational efficiency across multiple business lines (**Sports Equipment**, **Sportswear**, and **N & F Support**).

## Dashboard Preview

| Overview | Profit Breakdown |
| :---: | :---: |
| ![Overview](images/overview.png) | ![Profit Breakdown](images/profit-breakdown.png) |

| Expense Breakdown | Income / Expense Breakdown |
| :---: | :---: |
| ![Expense Breakdown](images/expense-breakdown.png) | ![Income/Expense Breakdown](images/income-expense-breakdown.png) |

## Key Features

- **Executive KPI Cards (Top Ribbon):** Displays real-time snapshots of **Revenue**, **Expense**, **Gross Profit (Margin)**, and **Net Profit (Margin)** with prior-period variance indicators and category breakdowns.
- **Interactive Navigation & Filtering:**
  - Dedicated sidebar navigation buttons to switch between **Overview**, **Profit Breakdown**, **Expense Breakdown**, and **Income/Expense Breakdown**.
  - Interactive **Month Slicer** (January – December) to dynamically filter all visuals.
- **Multi-Dimensional Business Line Analysis:** Granular performance tracking across three core units:
  1. `Sports equipment`
  2. `Sportswear`
  3. `N & F Supp` (N & F Support)

## Report Pages & Structure

### 1. Overview
- **Monthly Breakdown of Total Revenue and Total Expense:** Stacked bar comparison across all 12 months.
- **Revenue vs. Target by Business Line:** Column chart comparing actual business line revenue against target benchmarks.
- **Expense vs. Target by Business Line:** Tracks cost discipline relative to targets.
- **Monthly Comparison (Total Revenue vs. Target Revenue):** Smooth line trend with a dashed target baseline (`$1.5M`).
- **Monthly Revenue by Business Line:** Multi-line trend showing seasonal trajectories for each business line.

### 2. Profit Breakdown
- **Operating Profit (Monthly & Quarterly Breakdown):** Combo chart illustrating revenue/cost bars alongside gross/operating profit margin trends.
- **COGS & EBIT Summary Cards:** Dedicated KPIs highlighting **COGS** (`507K`) and **EBIT** (`578K`) split by business line.
- **Monthly & Quarterly Net Profit with Profit Margin:** Bar and trendline analysis tracking net profit margins across the year.
- **Monthly & Quarterly EBIT with EBIT Margin:** Monitors Earnings Before Interest and Taxes alongside margin percentages.

### 3. Expense Breakdown
- **Monthly Breakdown (COGS, Opex, and Interest & Tax):** Stacked column chart showing monthly cost composition.
- **Expense Breakdown by Subgroup:** Bar chart isolating major cost drivers (*Labor*, *Materials*, *Sales*, *Shipping*, *Equipment*, *Marketing*, *Payroll*, *R&D*, *Rent*).
- **Detailed Matrix Visuals (with inline data bars):**
  - **COGS Breakdown by Business Line** (*Labor, Materials, Other, Packaging*)
  - **Opex Breakdown by Business Line** (*Equipment, Marketing, Other, Payroll*)
  - **Interest & Tax Breakdown by Business Line**

### 4. Income / Expense Breakdown
- **Income Statement Table:** Quarterly (`Q1`–`Q4`) and `YTD` totals grouped by Business Line and Revenue Group (*Consulting and professional services*, *Other income*, *Sales*).
- **Expense Statement Table:** Quarterly (`Q1`–`Q4`) and `Total` expense summary grouped by Business Line and Expense Category (*COGS*, *Opex*, *Interest and tax*).
- **Dynamic Narrative Insights:** Embedded executive summaries explaining quarterly peaks, trends, and variances.

## Sample KPI Snapshot (February Selection)

| Metric | Value | Comparison / Margin | Variance |
| :--- | :---: | :---: | :---: |
| **Revenue** | `1.57M` | From `1.95M` | `-19.56%` |
| **Expense** | `1.09M` | From `1.25M` | `-13.19%` |
| **Gross Profit** | `1M` | `67.66%` Margin | `-17.55%` |
| **Net Profit** | `479K` | `30.54%` Margin | `-31.07%` |

## Key Analytical Insights

- **N & F Support:** Delivered strong Q1 sales (`405,450`) with consulting revenue peaking in Q3. Operating expenses peaked in Q1 (`360,900`) and tapered slightly by Q4.
- **Sports Equipment:** Recorded its highest sales in Q4 (`1,950,000`), though consulting revenue declined from Q1 to Q4. COGS peaked in Q2 (`954,200`), while Opex trended upward to `689,200` in Q4.
- **Sportswear:** Started strong with Q1 sales at `1,351,500` before tapering off across later quarters. COGS peaked in Q2 (`525,000`), while Opex remained steady, ending at `434,000` in Q4.

## Tools & Technologies

- **BI Tool:** Microsoft Power BI *(update if using Excel/Tableau)*
- **Data Modeling & Calculations:** DAX / Power Query (ETL, star schema modeling, time-intelligence measures)
- **Visualization Design:** Custom dark-mode theme with grid background, KPI variance badges, page navigation, and inline table data bars.


