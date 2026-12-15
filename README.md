# Gaming Platform Analytics Dashboard

A professional Excel-based data analytics dashboard for an Indian gaming platform, tracking player engagement, revenue trends, session quality, and suspicious activity detection.

---

## 📊 Project Overview

This project converts raw player activity and in-game transaction data into actionable business insights using Microsoft Excel. The interactive dashboard helps product and marketing teams monitor key performance indicators (KPIs), identify fraud risks, and make data-driven decisions about platform performance.

**Dataset:** 500 gameplay sessions across 5 games, 3 platforms, and 6 regions in India.

---

## 🎯 Business Problem

India's gaming industry is growing rapidly, with millions of players logging in daily. Gaming companies need robust analytics to answer critical questions:

- Which regions and platforms drive the highest engagement and revenue?
- What is the breakdown of free vs. paid players and their monetization behavior?
- How many sessions are completing successfully versus crashing or exiting early?
- Are there signs of suspicious or bot-like player behavior that requires investigation?

Without a centralized dashboard, managers cannot quickly spot trends, detect fraud, or optimize player experience.

---

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `Gaming_Case_Study_Dashboard.xlsx` | Final interactive Excel dashboard with KPI cards, charts, and slicers |
| `Gaming_Case_Study_Excel_Dataset.xlsx` | Raw dataset: 500 sessions with player, game, platform, region, and transaction data |
| `README.md` | Project documentation (this file) |
| `dashboard_screenshot.png` | Dashboard preview image |

---

## 🔧 Project Workflow

### Step 1: Data Understanding
Identified and categorized fields into transactional (purchase amount, purchase type), session-level (duration, status, level reached), and user-level (player ID, player type, region, platform).

### Step 2: Data Cleaning
- Removed duplicate sessions
- Normalized Region names (e.g., "North-East" standardization)
- Normalized Platform names (Mobile, PC, Console)
- Filled missing Purchase Type values with "None"
- Ensured numeric formatting for duration and purchase columns

### Step 3: Data Transformation
Derived calculated fields using Excel formulas:
- **Year-Month** from Session Date for time-series analysis
- **Session Success Flag** (1 = Completed, 0 = Crashed/Exited Early/Incomplete)
- **Revenue Flag** (paying vs. non-paying sessions)
- **Suspicious Session Flag** based on three rules:
  - Very high session duration (top 5th percentile)
  - Frequent sessions by same player in one day (>5)
  - Multiple purchases by same player in one day (>3)

### Step 4: Pivot Table Analysis
Built pivot tables for:
- Regional Volume
- Monthly Trends (sessions + revenue)
- Platform Usage
- Session Status Distribution
- Suspicious Sessions by Region

### Step 5: Dashboard Creation
Assembled KPI cards, charts, and interactive slicers into a single Excel dashboard sheet.

---

## 🖼️ Dashboard Preview

![Gaming Platform Analytics Dashboard](dashboard_screenshot.png)

---

## 📈 Key Metrics (KPIs)

| Metric | Value |
|--------|-------|
| Total Sessions | 500 |
| Unique Players | 489 |
| Total Revenue | ₹2,631.27 |
| ARPU (Average Revenue Per User) | ₹5.38 |
| Session Success Rate | 72.00% |
| Suspicious Session % | 20.60% |

---

## 📊 Charts & Visualizations

| Chart | Business Purpose |
|-------|------------------|
| **Suspicious Sessions by Region** | Identify regions with highest fraud/bot risk |
| **Sessions by Region** | Compare geographic engagement volume |
| **Monthly Trends** | Track session count and revenue over time (Dec 2024 – Jun 2025) |
| **Platform Usage** | Compare Mobile, PC, and Console engagement |
| **Session Status Distribution** | Measure session quality (Completed vs Crashed vs Exited Early vs Incomplete) |

---

## 🔍 Key Insights

1. **Retention Challenge:** 500 sessions but only 489 unique players indicates low repeat engagement — most players try once and do not return.
2. **Monetization Gap:** Only ~30% of players are paying users; ARPU is relatively low at ₹5.38, suggesting under-monetized free players.
3. **Session Quality Issue:** 28% of sessions end prematurely (Crashed, Exited Early, or Incomplete), pointing to technical performance or UX problems.
4. **Fraud Alert:** 20.6% of sessions are flagged as suspicious, with notable concentration in North, Central, and West regions requiring immediate investigation.
5. **Platform Performance:** Mobile drives session volume, but revenue distribution across platforms needs deeper analysis.

---

## 💡 Recommendations

- **Investigate High-Suspicion Regions:** Prioritize bot detection and account verification in North, Central, and West regions.
- **Improve Session Stability:** Reduce crash and early-exit rates to increase the 72% success rate toward 85%+.
- **Convert Free to Paid:** Launch targeted promotions for the ~70% of free players to boost ARPU beyond ₹5.38.
- **Analyze Mobile Retention:** Understand why Mobile has high volume but potentially lower stickiness compared to PC/Console.
- **Implement Real-Time Monitoring:** Extend this Excel model into an automated reporting pipeline for weekly fraud and performance reviews.

---

## 🚀 How to Use

1. Download `Gaming_Case_Study_Dashboard.xlsx`
2. Open in **Microsoft Excel** (desktop version recommended for full slicer functionality)
3. Use the slicers on the right side to filter all charts by:
   - Region
   - Platform
   - Game Name
   - Player Type
   - Year-Month
4. All KPI cards and charts update automatically based on your selections.

---

## 🛠️ Tools & Technologies

- **Microsoft Excel** – Data cleaning, pivot tables, charts, dashboard layout
- **Excel Formulas** – COUNTIF, SUMPRODUCT, IFERROR, AVERAGEIF, SUMIF, TEXT
- **GitHub** – Version control and project hosting

---

## 🔮 Future Improvements

- Add RFM (Recency, Frequency, Monetary) player segmentation
- Build cohort retention analysis
- Create automated data refresh using Power Query
- Export dashboard summary to PDF for executive reporting
- Add conditional formatting alerts for suspicious activity thresholds

---

## 📄 License

This project is licensed under the MIT License.

---

## 👤 Author

**Sai Rishi Kale**  
Aspiring Data Analyst  
GitHub: [https://github.com/SaiRishikale](https://github.com/SaiRishikale)

---

*"Transforming raw gaming data into actionable business insights with Excel."*
