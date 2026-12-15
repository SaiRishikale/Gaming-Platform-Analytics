# Gaming Platform Analytics Dashboard

A professional Excel-based data analytics dashboard for an Indian gaming platform, tracking player engagement, revenue trends, session quality, and suspicious activity detection.

## 📊 Project Overview

This project converts raw player activity and in-game transaction data into actionable business insights using Microsoft Excel. The dashboard helps product and marketing teams monitor key performance indicators (KPIs), identify fraud risks, and make data-driven decisions about platform performance.

## 🎯 Business Problem

India's gaming industry is growing rapidly, with millions of players logging in daily. Gaming companies need robust analytics to:
- Monitor user engagement across regions and platforms (Mobile, PC, Console)
- Analyze monetization strategies and revenue per user
- Track session success and failure rates (Completed, Crashed, Exited Early, Incomplete)
- Detect abnormal player behavior that may indicate bots or fraud

Without a centralized dashboard, managers cannot quickly answer: *Which regions perform best? Which platforms drive revenue? Are there signs of bot activity?*

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `Gaming_Case_Study_Dashboard.xlsx` | Interactive Excel dashboard with KPIs, charts, and slicers |
| `Gaming_Case_Study_Excel_Dataset.xlsx` | Raw dataset: 500 sessions across 5 games, 3 platforms, 6 regions |

## 🔧 Project Workflow

1. **Data Understanding** – Identified transactional, session-level, and user-level fields
2. **Data Cleaning** – Removed duplicates, normalized Region/Platform names, handled missing Purchase Type values
3. **Data Transformation** – Derived Year-Month, Session Success flags, Revenue flags, and Suspicious session flags using Excel formulas
4. **Pivot Table Analysis** – Built pivots for Regional Volume, Monthly Trends, Platform Usage, Session Status Distribution, and Suspicious Sessions by Region
5. **Dashboard Creation** – Assembled KPI cards, charts, and slicers into a single interactive Excel sheet

## 📈 Key Metrics (KPIs)

- **Total Sessions:** 500
- **Unique Players:** 489
- **Total Revenue:** ₹2,631.27
- **ARPU (Average Revenue Per User):** ₹5.38
- **Session Success Rate:** 72.00%
- **Suspicious Session %:** 20.60%

## 📊 Dashboard Features

- **KPI Cards** – At-a-glance business metrics
- **Regional Volume Chart** – Session counts by geographic region
- **Monthly Trends Chart** – Sessions and revenue over time
- **Platform Usage Chart** – Mobile vs PC vs Console distribution
- **Session Status Distribution** – Completed vs Crashed vs Exited Early vs Incomplete
- **Suspicious Sessions by Region** – Fraud risk heatmap across regions
- **Interactive Slicers** – Filter all charts by Region, Platform, Game Name, Player Type, and Year-Month

## 🛠️ Tools Used

- **Microsoft Excel** – Data cleaning, pivot tables, charts, dashboard layout
- **Excel Formulas** – COUNTIF, SUMPRODUCT, IFERROR, AVERAGEIF, SUMIF
- **GitHub** – Version control and project hosting

## 🔍 Key Insights

1. **Retention Challenge:** 500 sessions but only 489 unique players indicates low repeat engagement.
2. **Monetization Gap:** Only ~30% of players are paying; ARPU is relatively low at ₹5.38.
3. **Session Quality Issue:** 28% of sessions ended prematurely (Crashed, Exited Early, Incomplete), suggesting technical or UX problems.
4. **Fraud Alert:** 20.6% of sessions are flagged as suspicious, concentrated in specific regions requiring immediate investigation.

## 🚀 How to Use

1. Download `Gaming_Case_Study_Dashboard.xlsx`
2. Open in Microsoft Excel (desktop version recommended for full slicer functionality)
3. Use the slicers on the right side to filter data by Region, Platform, Game, Player Type, or Month
4. All charts and KPIs update automatically based on your selections

## 🔮 Future Improvements

- Add RFM (Recency, Frequency, Monetary) player segmentation
- Build cohort retention analysis
- Create automated data refresh using Power Query
- Export dashboard summary to PDF for executive reporting

## 📄 License

This project is licensed under the MIT License.

## 👤 Author

**Sai Rishi Kale**  
GitHub: [https://github.com/SaiRishikale](https://github.com/SaiRishikale)
