# Business Process Optimization & Efficiency Dashboard

An Excel-based business analytics portfolio project for identifying process bottlenecks, cost concentration and operational efficiency using synthetic workflow records.

![Excel dashboard preview](Dashboard/Dashboard_Preview.png)

## Project overview

The dashboard analyzes 50 assigned step records across 10 process instances in November 2026. It compares lead time, cost and throughput, and supports prioritization of workflow improvements. All records are synthetic.

## Key results (unfiltered sample)

| Metric | Value |
|---|---:|
| Total tasks | 50 |
| Completed tasks | 47 |
| Completion rate | 94.0% |
| Average completed-step lead time | 32.0 min |
| Total recorded cost | $2153.00 |
| Cost per represented process instance | $215.30 |
| SLA compliance | 51.1% |

## Dashboard features

- Formula-driven KPI cards and four editable Excel charts.
- Process, department and owner dropdown filters.
- Step-level lead time and cost analysis, cost by task owner, weekly SLA compliance and completed-task throughput.
- Filter-responsive ranked top three cost contributors with AI-assisted rule-based improvement recommendations.
- Detailed data-quality checks and interview preparation.

## Repository

- [Dashboard workbook](Dashboard/Business_Process_Optimization_Dashboard.xlsx)
- [Source dataset](Dataset/Process_Data.csv)
- [Insights and recommendations](Documentation/Insights_and_Recommendations.md)
- [Interview Q&A](Documentation/Interview_QA.md)
- [Optional Power BI measures](PowerBI/Process_KPIs.dax)
- [Power BI setup guide](PowerBI/Power_BI_Setup.md)

## How to use

Download the Excel workbook and open it in Microsoft Excel. Choose a process type, department and owner on Dashboard; each dropdown defaults to All. See Analysis, Improvements, Process Data and Start Here for formulas, ranked recommendations, editable source data and metric definitions.

## Methodology and limitations

Cost is expressed in USD. The row grain is one assigned step in a process instance. Lead time is measured for completed steps only (not full process elapsed time). Cost per process is selected recorded cost / distinct represented process instances. SLA compliance is the percentage of completed steps meeting their target. The workbook includes native Excel formulas and charts and was computationally checked and reopened; desktop Excel was not run in the creation environment. Optional DAX and guidance support building a Power BI report; no PBIX/PBIP report is supplied. AI assisted analysis and drafting; the recommendation logic is transparent and rule based, without live model inference. No actual cost savings or real-world organization claims are made.
