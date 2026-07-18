# Telco Customer Churn Analytics

An end-to-end churn analysis of a telecom customer base, built with **Power BI** (operational KPI reporting) and **Tableau** (exploratory & geographic analysis) on the same dataset — demonstrating both tools on one real business problem.

## Business Question
Which customers are most likely to churn, and what factors drive it?

## Dataset
IBM Telco Customer Churn dataset (~7,000 customers), including demographics, account details, billing information, service subscriptions, and geographic location (California, USA).

## Key Findings
- **Overall churn rate: 26.54%** (1,869 of 7,043 customers)
- **Contract type is the strongest churn driver**:
  - Month-to-month: 42.71% churn
  - One-year contract: 11.27% churn
  - Two-year contract: 2.83% churn
- **Tenure matters heavily**: churn is highest in a customer's first 12 months and drops sharply as tenure increases
- **Geographic distribution**: churned customers are spread across California with no single dominant region, suggesting churn drivers are behavioral/contractual rather than location-based
- Customers on internet-only or no-internet plans behave differently — explored via the interactive slicer in the Power BI dashboard

## Dashboards

### Power BI — Operational KPI Dashboard
- Real-time KPI cards: Total Customers, Churned Customers, Churn Rate %
- Churn Rate by Contract Type (bar chart)
- Churn Rate by Tenure (binned bar chart)
- Interactive slicer by Internet Service type
- File: `Telco_Churn_Dashboard.pbix`

### Tableau — Exploratory Dashboard
- Geographic map of all customers, colored by churn status, sized by Customer Lifetime Value (CLTV)
- Scatter plot: Tenure vs. Monthly Charges, colored by churn status
- Cross-filtering between map and scatter plot
- File: `Telco_Churn_Analysis.twbx`
- **Live dashboard**: https://public.tableau.com/views/Telco_Churn_Analysis_twbx/Dashboard2?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link
- **Power BI**: Power Query (data cleaning, type conversion), DAX measures (`DIVIDE`, `CALCULATE`, `SUM`), binning, slicers
- **Tableau**: Geographic mapping (Lat/Long), calculated color/size encodings, dashboard actions (filter-on-click), cross-chart interactivity
- **Data cleaning**: handled blank/text-typed numeric fields, standardized categorical labels, removed data-entry errors

## Screenshots
See `/screenshots` for dashboard previews.

## Author
Kannapuram Shivateja
