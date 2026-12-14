# KSA-Inbound-Tourism-PowerBI
Power BI data modeling and interactive dashboard analyzing Saudi Arabia inbound visitors (Q1-Q2 2026) from Saudi Open Data – DS3302, Umm Al-Qura University.
# Saudi Inbound Tourism Dashboard (Q1–Q2 2026)

**Course:** DS3302 – Data Visualization | Umm Al-Qura University  
**Team Size:** 4 Members  

## Project Overview
Interactive Power BI dashboard and star-schema data model analyzing **12,462,108** inbound visitors to Saudi Arabia across Q1 and Q2 2026 using official datasets from the Saudi Ministry of Tourism (Saudi Open Data Portal).

## Key Technical Contributions
- **ETL & Data Preparation (Power Query):** Combined Q1 and Q2 Excel workbooks, handled missing values, and unpivoted travel-purpose columns into a clean 125-row analytical table.
- **Data Modeling & DAX:** Designed a Star Schema (`Fact_Inbound_Visitors` & `Dim_Region`) and authored DAX measures for quarterly comparisons (`QoQ Change %`) and regional share (`Share of Total %`).
- **Interactive Visualization:** Built coordinated Bar, Line, Donut, and Treemap visuals with a dynamic `Region_EN` slicer.

## Key Insights
- **Quarterly Volume:** 8,329,303 visitors in Q1 vs. 4,132,805 in Q2 (-50.38% QoQ change).
- **Regional Concentration:** Makkah accounted for 8,535,819 visitors (68.49% of total inbound volume).
