# Salesforce Funnel Booster — Power BI Dashboard

**A 4-page interactive Power BI dashboard built on Salesforce CRM data that tracks the full B2B sales funnel from Lead → MQL → SQL → Opportunity → Closed Won, identifies pipeline bottlenecks, measures campaign ROI, and benchmarks rep performance.**

Built for RevOps, Sales Ops, and Marketing Ops teams running Salesforce who need visibility beyond native CRM reports.

---

## Dashboard Preview

### Page 1 — Lead-to-Revenue Funnel
*Where do leads drop off? Which sources convert best?*

![Funnel](screenshots/funnel.png)

### Page 2 — Where Deals Get Stuck
*Pipeline velocity, aging deals, stage bottlenecks*

![Pipeline](screenshots/pipeline.png)

### Page 3 — Which Campaigns Drive Revenue
*Campaign ROI, spend vs revenue by channel, lead quality by type*

![Campaigns](screenshots/campaigns.png)

### Page 4 — Sales Team Scorecard
*Rep performance vs team benchmarks, quota attainment, activity efficiency*

![Reps](screenshots/reps.png)

---

## What This Dashboard Solves

**For RevOps / Sales Ops:**
- Where in the funnel are we losing the most leads?
- How long do deals sit in each stage before moving?
- Which reps are efficient closers vs high-effort grinders?
- Are we on track to hit quota this quarter?

**For Marketing Ops / Demand Gen:**
- Which campaigns actually generate revenue, not just MQLs?
- What's the true cost per won deal by channel?
- Which lead sources produce volume vs quality?
- Where should we reallocate budget next quarter?

---

## Key Metrics & KPIs

| Page | Metrics |
|------|---------|
| Funnel | Total Leads, MQL Count, SQL Count, Win Rate, Won Revenue, Conversion Rates (Lead→MQL, MQL→SQL, SQL→Opp), vs Prior Year deltas |
| Pipeline | Pipeline Velocity ($/day), Weighted Pipeline, Deals at Risk, Avg Sales Cycle, Deal Aging Status |
| Campaigns | Campaign ROI, Cost per Won Deal, Cost per MQL, Spend vs Revenue by Channel, Lead Quality by Campaign Type |
| Reps | Quota Attainment, Avg Deal Size, Pipeline per Rep, Activities per Won Deal, Won vs Lost by Rep |

All pipeline KPIs use **conditional accent bars** with industry-standard thresholds (green/yellow/red) so health status is visible at a glance without reading numbers.

---

## Data Model

Star schema with 4 dimension tables, 3 fact tables, 1 date table, and 1 disconnected funnel stages table.

![Data Model](screenshots/dm.png)

### Tables

| Table | Type | Rows | Description |
|-------|------|------|-------------|
| dim_accounts | Dimension | 120 | Companies — industry, size, tier, region |
| dim_contacts | Dimension | 422 | People at accounts — title, department, seniority |
| dim_campaigns | Dimension | 30 | Marketing campaigns — type, channel, budget |
| dim_sales_reps | Dimension | 18 | Sales team — manager, team, quota |
| fact_leads | Fact | 2,000 | Full funnel: Lead → MQL → SQL → Converted |
| fact_opportunities | Fact | 273 | Sales pipeline with stage, amount, probability |
| fact_activities | Fact | 2,602 | Sales touchpoints — calls, emails, meetings, demos |
| dim_date | Dimension | — | Calendar table for time intelligence (DAX-generated) |
| FunnelStages | Disconnected | 5 | Lookup table for funnel visual |

### Key Relationships
- Campaigns → Leads (CampaignID)
- Campaigns → Opportunities (CampaignID)
- Sales_Reps → Leads, Opportunities, Activities (RepID)
- Accounts → Opportunities, Contacts (AccountID)
- Date → Leads (Created_Date)

---

## Data Cleaning & Transformation

Raw data was loaded with **31 types of real-world data quality issues** mimicking actual Salesforce CRM exports: inconsistent casing, mixed date formats, currency stored as text, duplicate records, and naming variants across multiple columns.

All cleaning was done in **Power Query** using professional, scalable techniques:

![Power Query](screenshots/pq.png)

### Techniques Used

**Reusable M Function (fnApplyMapping)** — A custom function that standardizes any messy text column using a lookup/mapping table and merge. Applied to: Region, Lead Source, Job Title, Activity Type. One function, reusable across any column and any table.

![fnApplyMapping](screenshots/pq2.png)

**Mapping Tables** — Created dedicated lookup CSVs (MAP_Region, MAP_Lead_Source, MAP_Job_Title, MAP_Activity_Type) with raw→clean value pairs. Loaded as reference-only queries (Enable Load = Off) to keep the data model lean.

**Other Transformations:**
- Removed duplicates across all tables (Accounts: 3, Contacts: 5, Leads: 8, Opportunities: 2)
- Standardized date formats: replaced separators, parsed with US locale
- Cleaned currency fields: stripped "$" and "," symbols, converted to numeric
- Normalized phone numbers: extracted digits, reformatted to +1-XXX-XXX-XXXX
- Filled missing values: Company, Seniority_Level derived from Title
- Created calculated columns: Days_to_MQL, Days_MQL_to_SQL, Deal_Size_Bucket, Is_Open, Data_Quality_Flag

---

## DAX Highlights

**36 measures** organized into 6 groups: Funnel, Pipeline, Prior Year Comparisons, Campaigns, Rep Performance, and Funnel Visual.

Selected examples:

**Pipeline Velocity** — The single most important pipeline health metric:
```dax
Pipeline Velocity = 
DIVIDE(
    [Won Deals] * [Avg Deal Size] * [Win Rate],
    [Avg Sales Cycle Days], 0
)
```

**Funnel Value** — Powers the funnel table using a disconnected FunnelStages table:
```dax
Funnel Value = 
SWITCH(
    SELECTEDVALUE(FunnelStages[Stage]),
    "Total Leads", [Total Leads],
    "MQL", [MQL Count],
    "SQL", [SQL Count],
    "Converted to Opp", [Converted to Opportunity],
    "Won from Leads", [Won from Leads], BLANK()
)
```

**Funnel Conversion Rate** — Calculates stage-over-stage conversion dynamically:
```dax
Funnel Conversion = 
VAR CurrentOrder = SELECTEDVALUE(FunnelStages[StageOrder])
VAR CurrentVal = [Funnel Value]
VAR PrevVal =
    CALCULATE(
        [Funnel Value],
        FILTER(ALL(FunnelStages), FunnelStages[StageOrder] = CurrentOrder - 1)
    )
RETURN IF(CurrentOrder = 1, BLANK(), DIVIDE(CurrentVal, PrevVal, 0))
```

---

## Technical Decisions

**Why a Table visual for the funnel instead of a Funnel chart?**
The native Funnel visual breaks when the top stage (2,000 leads) is 50x larger than the bottom stage (41 converted). Data bars inside a Table visual auto-scale and remain readable at any ratio, while also displaying the conversion rate column inline.

**Why conditional accent bars instead of vs Prior Year on pipeline cards?**
Pipeline metrics are point-in-time snapshots. Comparing current pipeline to last year's pipeline is misleading because deals are different. Industry-standard fixed thresholds (e.g., 3x pipeline coverage = healthy) give instant, universally understood health signals.

**Why no direct Lead → Opportunity relationship?**
Only 2% of Leads convert to Opportunities. A relationship on a 98% empty column creates ambiguity. Instead, Campaigns connect to both Leads and Opportunities independently via CampaignID, enabling campaign attribution without a sparse bridge.

---

## Files

```
├── Sales_pipeline___CRM_Analytics.pbix   ← Open in Power BI Desktop
├── README.md
├── screenshots/
│   ├── funnel.png
│   ├── pipeline.png
│   ├── campaigns.png
│   ├── reps.png
│   ├── dm.png                            ← Data model
│   ├── pq.png                            ← Power Query transformations
│   └── pq2.png                           ← fnApplyMapping function
├── data/
│   ├── 01_DIM_Accounts.csv
│   ├── 02_DIM_Contacts.csv
│   ├── 03_DIM_Campaigns.csv
│   ├── 04_DIM_Sales_Reps.csv
│   ├── 05_FACT_Leads.csv
│   ├── 06_FACT_Opportunities.csv
│   └── 07_FACT_Activities.csv
└── docs/
    └── data_dictionary.md
```

---

## How to Use

1. Download the `.pbix` file
2. Open in Power BI Desktop (free)
3. Click through the 4 pages using the tabs at the bottom
4. Use the slicers (Period, Lead Source, Campaign, Rep, etc.) to filter
5. Hover over any visual for detailed tooltips

---

## About

I build data products on CRM and marketing data — Salesforce, Marketo, and operational data across sales, marketing, and service.

This means I don't just create dashboards. I work across the full analytics stack: data modeling, transformation logic in Power Query and Databricks, DAX measures designed for real business workflows, and visualizations that operations teams actually use to make decisions.

**What I work with:**
- **CRM & marketing data:** Salesforce (Sales Cloud, Service Cloud), Marketo
- **Analytics & engineering:** Power BI (DAX, Power Query/M, data modeling), Databricks (medallion architecture)
- **Domain expertise:** B2B SaaS funnels, pipeline analytics, campaign attribution, service operations

**Interested in a similar dashboard on your data?** Reach out via LinkedIn — happy to walk you through this project in 15 minutes and discuss what's possible with your CRM data.
