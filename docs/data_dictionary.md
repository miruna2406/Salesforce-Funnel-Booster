# Data Dictionary
## Salesforce Funnel Booster Dataset

---

## dim_accounts
Companies/customers in the CRM.

| Column | Type | Description |
|--------|------|-------------|
| AccountID | Text | Primary key (ACC-0001) |
| Account_Name | Text | Company name |
| Industry | Text | 15 industries (Technology, Healthcare, etc.) |
| Employee_Count | Text | Size bucket (1-50, 51-200, 201-500, etc.) |
| Annual_Revenue | Number | Estimated annual revenue in USD |
| Region | Text | 5 regions (North America - East/West, EMEA, APAC, LATAM) |
| Office_Location | Text | City (New York, London, Singapore, etc.) |
| Account_Tier | Text | Enterprise, Mid-Market, or SMB |
| Created_Date | Date | Date the account was created |
| Website | Text | Company URL |

---

## dim_contacts
People at accounts.

| Column | Type | Description |
|--------|------|-------------|
| ContactID | Text | Primary key (CON-0001) |
| AccountID | Text | Foreign key → dim_accounts |
| First_Name | Text | Contact first name |
| Last_Name | Text | Contact last name |
| Title | Text | Job title (standardized via mapping table) |
| Seniority_Level | Text | C-Suite, VP, Director, Manager, Individual |
| Email | Text | Corporate email |
| Phone | Text | Phone number (standardized to +1-XXX-XXX-XXXX) |
| Department | Text | Sales, Marketing, IT, Engineering, etc. |
| Created_Date | Date | Date the contact was created |

---

## dim_campaigns
Marketing campaigns.

| Column | Type | Description |
|--------|------|-------------|
| CampaignID | Text | Primary key (CMP-001) |
| Campaign_Name | Text | Campaign name |
| Type | Text | Webinar, Email Nurture, Paid Search, Trade Show, etc. |
| Channel | Text | Digital, Paid, Events, Organic, Partner, Direct |
| Start_Date | Date | Campaign start date |
| End_Date | Date | Campaign end date |
| Budget_USD | Number | Campaign budget in USD |
| Status | Text | Completed, Active, or Planned |
| Target_Leads | Number | Target lead count for the campaign |

---

## dim_sales_reps
Sales team members.

| Column | Type | Description |
|--------|------|-------------|
| RepID | Text | Primary key (REP-001) |
| Rep_Name | Text | Full name |
| Manager | Text | Manager name |
| Team | Text | Enterprise East/West, Mid-Market, Growth, Strategic |
| Region | Text | Territory region |
| Hire_Date | Date | Date hired |
| Quota_USD | Number | Annual sales quota in USD |
| Role | Text | Account Executive, SDR, Senior AE, Enterprise AE |

---

## fact_leads
Lead funnel data — every lead with its progression through stages.

| Column | Type | Description |
|--------|------|-------------|
| LeadID | Text | Primary key (LD-0001) |
| First_Name | Text | Lead first name |
| Last_Name | Text | Lead last name |
| Company | Text | Lead's company name |
| Title | Text | Lead's job title |
| Email | Text | Lead's email |
| Lead_Source | Text | Source (standardized): Website, Paid Search, LinkedIn Ads, etc. |
| CampaignID | Text | Foreign key → dim_campaigns |
| RepID | Text | Foreign key → dim_sales_reps (lead owner) |
| Lead_Status | Text | New, MQL, SQL, Converted, Disqualified |
| Lead_Score | Number | Score 1-100 (higher = more likely to convert) |
| Created_Date | Date | Date lead entered the system |
| MQL_Date | Date | Date lead became MQL (null if not MQL) |
| SQL_Date | Date | Date lead became SQL (null if not SQL) |
| Converted_Date | Date | Date lead converted (null if not converted) |
| Converted_AccountID | Text | Account created on conversion |
| Converted_ContactID | Text | Contact created on conversion |
| Converted_OpportunityID | Text | Opportunity created on conversion |
| Industry | Text | Lead's industry |
| Employee_Range | Text | Lead's company size |

---

## fact_opportunities
Sales pipeline — every deal from creation to close.

| Column | Type | Description |
|--------|------|-------------|
| OpportunityID | Text | Primary key (OPP-0001) |
| Opportunity_Name | Text | Deal name (Account - Product) |
| AccountID | Text | Foreign key → dim_accounts |
| ContactID | Text | Foreign key → dim_contacts |
| RepID | Text | Foreign key → dim_sales_reps |
| CampaignID | Text | Foreign key → dim_campaigns (Primary Campaign Source) |
| Stage | Text | Prospecting, Discovery, Proposal, Negotiation, Closed Won, Closed Lost |
| Amount_USD | Number | Deal value in USD |
| Product | Text | Product sold |
| Created_Date | Date | Date opportunity was created |
| Close_Date | Date | Date deal was closed (null if still open) |
| Probability_Pct | Number | Win probability percentage |
| Days_In_Current_Stage | Number | Days the deal has been in its current stage |
| Sales_Cycle_Days | Number | Total days from creation to close |
| Loss_Reason | Text | Reason for lost deals (null for non-lost) |
| Lead_Source | Text | Original source of the deal |
| Next_Step | Text | Next action item |
| Forecast_Category | Text | Pipeline, Best Case, Commit, Closed, Omitted |

---

## fact_activities
Sales touchpoints tied to opportunities.

| Column | Type | Description |
|--------|------|-------------|
| ActivityID | Text | Primary key (ACT-00001) |
| Activity_Type | Text | Call, Email, Meeting, Demo, Follow-up Email, LinkedIn Message, etc. |
| OpportunityID | Text | Foreign key → fact_opportunities |
| ContactID | Text | Foreign key → dim_contacts |
| RepID | Text | Foreign key → dim_sales_reps |
| Activity_Date | Date | Date of the activity |
| Duration_Minutes | Number | Length of activity in minutes |
| Outcome | Text | Connected, Left Voicemail, Positive Response, etc. |
| Subject | Text | Activity description |
| Direction | Text | Inbound or Outbound |

---

## dim_date (DAX-generated)
Calendar table for time intelligence.

| Column | Type | Description |
|--------|------|-------------|
| Date | Date | Primary key — continuous date range |
| Year | Number | Calendar year |
| Quarter | Text | Q1, Q2, Q3, Q4 |
| Month | Text | Full month name |
| MonthNum | Number | Month number (1-12) |
| YearMonth | Text | YYYY-MM format |
| YearQuarter | Text | YYYY-Q# format |
| MonthShort | Text | 3-letter month (Jan, Feb, etc.) |

---

## FunnelStages (disconnected)
Lookup table for the funnel visual. Not related to any other table.

| Column | Type | Description |
|--------|------|-------------|
| Stage | Text | Stage label (Total Leads, MQL, SQL, Converted to Opp, Won from Leads) |
| StageOrder | Number | Sort order (1-5) |
