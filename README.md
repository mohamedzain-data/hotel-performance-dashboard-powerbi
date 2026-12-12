# Hotel Performance Dashboard | Power BI

An interactive Power BI dashboard analyzing the performance of a 7-hotel chain (2021–2024): revenue and costs, housekeeping operations, front desk, and staff.

**Demo video:** [Watch on LinkedIn](https://lnkd.in/p/eu5-8VMB)

![Key Metrics](screenshots/03_kpis.png)

## Business Questions
- Which hotels drive revenue, and how do complaints compare once hotel size is considered?
- How is overtime distributed across hotels and cleaning staff?
- Which roles and departments generate the most complaints?

## Data Model
Star schema with three fact tables linked to shared dimensions:

| Type | Tables |
|---|---|
| Fact | `fact_hotel_daily`, `hk_performance`, `frontdesk_performance` |
| Dimension | `dim_property`, `dim_staff`, `Date` |

![Data Model](screenshots/01_data_model.png)

## Dashboard Pages
1. **Home**: navigation and overview
2. **Key Metrics**: hotels, employees, revenue, cost, ranking by financial performance and complaints
3. **Operations**: cleaning time, quality score, cleaners and overtime per hotel, filter by region
4. **Staff**: complaints by role, tasks completed per year, hourly cost and satisfaction by department

## Key Insights
- Nile Grand and Red Dunes generate nearly half of total revenue.
- Hotel ranking is identical for revenue and complaints, so hotel size drives raw numbers; complaints should be compared relative to revenue.
- Atlas has the fewest cleaners (10) and the highest overtime per employee (~1,500 hrs vs ~570 at Medina Heritage Inn), pointing to understaffing and a chance to rebalance.
- Room Attendant and HK Supervisor (Housekeeping) account for ~44% of complaints among the listed roles.

> Figures are read from the dashboard visuals; verify against the `.pbix` before citing.

## Tools
Power BI, DAX, Data Modeling

## How to Open
Download `hotel_dashboard.pbix` and open it with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).

## Repository Structure
```
├── README.md
├── hotel_dashboard.pbix
├── data/
└── screenshots/
```

## Author
Mohamed Zain | [LinkedIn](https://www.linkedin.com/in/mohamed-zain-a3475b353)
