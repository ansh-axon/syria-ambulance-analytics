#  Syria Ambulance Response Analytics

An **End-To-End Data Analytics Project** Where I Analyzed 1,82,578 Emergency Ambulance Response Records From Syria (2024-2025) — From Cleaning Raw Data to Building a Dashboard And Extracting Meaningful Insights — Completed Step-by-Step, Entirely on My Own.

---

##  Tools & Technologies
- **Python** (Pandas, NumPy, Matplotlib) — Data Cleaning, Profiling & Outlier Handling
- **MySQL** — Star Schema Data Modeling + SQL Queries (Joins, CTEs)
- **Power BI** — 10+ Interactive Visuals + Custom DAX Measures

---

##  Dataset
- **1,82,578 Records** (Jan 2024 – May 2025)
- **18 Columns Originally → 17 After Cleaning**
- Fields: Location (governorate/district), Operation_type, Demographics (children, men, women, IDPs, host), and Dates

---

##  Methodology
1. **Data Cleaning (Python)** — Profiled The Data, Removed An Unused Column, Fixed Date Types, Standardized Text, Handled Outliers, and Removed Duplicates.
2. **Data Modeling (MySQL)** — Normalized The Flat Data Into a **Star Schema** (1 Fact + 3 Dimension Tables) and Wrote KPI Queries Using **JOINs & CTEs**.
3. **Visualization (Power BI)** — Built An Interactive Dashboard With KPI Cards, Charts, Custom **DAX Measures** and Slicers.

---

##  Dashboard
![Dashboard](dashboard.png)

---

##  Key Insights
- **2,83,482 Beneficiaries** Served Across **1,82,578 Operations**
- **64% Were IDPs** (Displaced) Vs **36% Host Community**
- **Idleb (1.85L)** and **Aleppo (91K)** Accounted For Most Operations
- Top Operations — Internal Diseases, Discharge to Home, Hemodialysis
- Operations **Declined Over The Year** (23K → 11K)

---

##  Project Structure
​```
├── cleaning_pipeline.ipynb   # Python cleaning notebook
├── queries.sql               # Star schema + KPI queries
├── dashboard.pbix            # Power BI file
├── dashboard.png             # Dashboard screenshot
└── insights.pdf              # Presentation
​```

---

##  Author
**Rahul Kumar**
LinkedIn — www.linkedin.com/in/rahul-verma-axon      •  GitHub — https://github.com/ansh-axon
