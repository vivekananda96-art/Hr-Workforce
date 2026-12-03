# HR Workforce & Attrition Driver Analysis

An end-to-end people analytics project examining **5,000+ employee records** to identify primary drivers of voluntary turnover, monitor flight risk, evaluate salary parity, and provide actionable retention strategies.

---

## Executive Summary

Voluntary attrition drains institutional knowledge, increases hiring and onboarding costs, and strains remaining teams. By combining structured data preparation in **Excel**, statistical correlation testing in **Python**, and visual monitoring in **Power BI**, this project isolates the operational and compensation factors most closely tied to voluntary exits and translates those findings into targeted retention actions.

---

## Project Workflow & Methodology

### 1. Data Cleaning & Transformation (Excel & Power Query)
* Processed and standardized **5,000+ HR records** using **Power Query** to handle missing values, format dates/categories, and normalize department and role labels.
* Built dynamic lookups and aggregations with **`XLOOKUP`** and **`SUMIFS`** to reconcile headcount, tenure cohorts, overtime hours, and compensation bands.

### 2. Statistical Correlation Analysis (Python)
* Analyzed relationships between voluntary attrition and key workforce variables, including **tenure**, **overtime**, and **compensation**.
* Ranked primary turnover drivers so leadership can prioritize high-impact levers rather than applying broad, costly changes.

### 3. Interactive Reporting (Power BI)
* Built a multi-view **Power BI dashboard** tracking:
  * **Departmental attrition rates** across business units and roles.
  * **Flight risk indicators** highlighting elevated turnover signals.
  * **Salary parity distributions** comparing compensation across teams and tenure levels.

### 4. Strategic Retention Recommendations
* Synthesized statistical and visual findings into an executive summary with practical recommendations focused on workload/overtime balance, targeted compensation adjustments, and early retention interventions for high-risk segments.

---

## Repository Structure

```text
├── data/                  # Raw or sample/anonymized HR datasets (exclude sensitive PII)
├── excel/                 # Power Query models and XLOOKUP / SUMIFS workbooks
├── python/                # Scripts/notebooks for correlation analysis and attrition drivers
├── powerbi/               # Power BI (.pbix) dashboard files and report visuals
├── docs/                  # Executive summary and strategic retention recommendations
└── README.md              # Project documentation
