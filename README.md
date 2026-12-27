# Sales-Operations-Analytics--06
End-to-end Excel &amp; Google Sheets Sales Operations Analytics case study diagnosing data quality anomalies, multi-table relational lookups, conditional aggregations, pivot metrics, and sales rep performance rankings.

# Sales Operations Analytics – Excel & Google Sheets Project

## 📌 Project Overview

Sales Operations Analytics is a Data Analytics minor project focused on auditing real-world messy retail operations data and solving 30 executive business questions across six Indian cities using Google Sheets and Microsoft Excel.

The project integrates five relational datasets containing ~2,000 order transactions, 300 customer profiles, 60 product SKUs, 30 sales representatives, and a 30 × 12 monthly target matrix. All 30 business questions across Lookup Functions (Q1), Data Cleaning & Quality Diagnostics (Q2), Conditional Aggregation (Q3), Pivot Tables (Q4), and Advanced Analytics (Q5) are solved dynamically inside the workbook without modifying raw data sheets.

## 🎯 Objectives

- Execute multi-hop relational lookups, directional `INDEX/MATCH` queries, two-way target matrix lookups, approximate discount slab classifications, and team-lead self-joins
- Diagnose real-world data quality anomalies including duplicate order IDs, leading/trailing customer name whitespace, inconsistent city casing, orphan foreign keys, discontinued SKUs, and high-discount cancelled orders
- Compute conditional revenue, average order values, multi-sheet customer segment/category metrics, and monthly rep target attainment tiers
- Analyze cross-regional product category revenue, peak rep-month performance, row-level revenue shares, quarterly totals, and profit margins via Pivot Table logic
- Rank all 30 sales representatives dynamically, track Jan–Aug cumulative revenue, identify top regional products, and extract multi-condition maximum order values

## 🔍 Key Analytical Areas & Spreadsheet Patterns

- **Q1 – Lookup Functions (Q1.1–Q1.8):** Exact `VLOOKUP`, directional `INDEX/MATCH` for left-column retrieval, two-way `INDEX/MATCH` across the `Targets` matrix, multi-sheet chain lookups (`order_id → product_id → category`), approximate-match discount slab classification, string concatenation, and `Sales_Reps` self-joins (`team_lead_id → rep_name`)
- **Q2 – Data Cleaning & Quality Diagnostics (Q2.1–Q2.6):** Duplicate `order_id` detection (`COUNTIF` + `SUMPRODUCT`), leading/trailing whitespace auditing (`LEN` vs. `LEN(TRIM)`), case-standardized distinct city counts (`PROPER` + `TRIM` + `UNIQUE`), broken foreign-key detection (`MATCH` + `ISNA`), discontinued SKU order counts (`is_active = FALSE`), and high-discount cancelled order anomaly tracking (`COUNTIFS`)
- **Q3 – Conditional Aggregation (Q3.1–Q3.6):** Case-insensitive Q3 Mumbai revenue (`SUMIFS`), high-discount completed order volume (`COUNTIFS`), cross-sheet Corporate Electronics average order value (`AVERAGE` + `FILTER` + `VLOOKUP`), top-3 rep combined revenue (`LARGE` + `SUMIFS`), Nov-24 rep target attainment tier classification (`Below` / `On Track` / `Exceeds`), and Corporate age-bracket (30–40) revenue aggregation
- **Q4 – Pivot Tables (Q4.1–Q4.5):** 2D regional-by-category revenue breakdown (`South × Electronics`), peak rep-month revenue identification across the 12 × 30 matrix, `% of Row Total` share for North Apparel, Q4 2024 quarterly revenue grouping, and Delhi profit margin calculation (`(unit_price - unit_cost) / unit_price`)
- **Q5 – Advanced Analytics (Q5.1–Q5.5):** Full sales rep revenue ranking (`SORT` + `HSTACK` + `BYROW`), Jan–Aug 2024 cumulative running revenue (`SUMIFS`), West-region #2 product ranking, top-5 rep leaderboard formatting (`TEXTJOIN`), and multi-condition maximum order extraction (`MAX` + `FILTER`)

## 🛠️ Technologies Used

- Google Sheets & Microsoft Excel
- Dynamic Array & Lambda Functions (`FILTER`, `SORT`, `HSTACK`, `BYROW`, `BYCOL`, `LAMBDA`, `UNIQUE`, `SEQUENCE`, `TEXTJOIN`)
- Lookup & Conditional Functions (`VLOOKUP`, `INDEX`, `MATCH`, `SUMIFS`, `COUNTIFS`, `COUNTIF`, `SUMPRODUCT`, `LARGE`, `EOMONTH`)
- Pivot Tables & Calculated Fields

## ⚙️ How It Works

1. Create a personal editable copy of the project workbook and preserve all five raw data tabs (`Sales_Reps`, `Orders`, `Customers`, `Products`, `Targets`) untouched.
2. Audit data quality issues across `Orders`, `Customers`, and `Products` (20 duplicate order IDs, 15 whitespace names, 6 standardized cities, 30 orphan customer references, 174 discontinued SKU orders, and 58 high-discount cancellations).
3. Populate dynamic, self-recalculating formulas in the yellow answer cells across all five question modules (`Q1` through `Q5`).
4. Cross-verify regional, quarterly, and calculated profit margin metrics against Pivot Table summaries.

## 📂 Project File

`ARATHI_A_Minor_Project_06_DA_DS.xlsx`

This workbook contains the five raw operational datasets (`Sales_Reps`, `Orders`, `Customers`, `Products`, `Targets`) and all 30 dynamic formula solutions across the five assessment tabs.

## 📊 Expected Output

The workbook generates dynamic answers and summary metrics covering:

- Resolved lookup values for customer IDs, product names/categories, discount slabs, rep-region labels, and team leads
- Data quality audit counts for duplicates (20), whitespace anomalies
