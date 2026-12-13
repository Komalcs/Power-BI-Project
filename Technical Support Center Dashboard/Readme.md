
## 📌 Project Overview
The **Technical Support Center Dashboard** is an interactive, multi-page Business Intelligence solution built in **Microsoft Power BI**. Designed for support managers, team leads, and operations analysts, this report transforms raw helpdesk ticketing data (`2,330` total tickets) into actionable insights across ticket volume, Service Level Agreement (SLA) compliance, regional demand, and individual agent performance.

## 🎯 Key Objectives
* **Monitor Ticket Lifecycle & Volume:** Track real-time ticket statuses (Open, In Progress, Resolved, Closed) alongside submission trends by day, hour, and product group.
* **Evaluate SLA Compliance:** Measure First Response and Resolution SLA achievement rates to pinpoint bottlenecks across priority levels and communication channels.
* **Optimize Staffing & Peak Hours:** Identify high-traffic days and hours using heatmaps to align agent shift schedules with customer demand.
* **Assess Agent Efficiency & CSAT:** Benchmark individual support agents based on ticket volume, SLA adherence, average resolution time, interaction counts, and customer star ratings.

## 📊 Dashboard Pages & Features
The report features a clean, cohesive UI with persistent global slicers (**Source, Priority, Status, Topic, Week Number, Day**) and a one-click **Clear All Selection** button for seamless cross-filtering.

### 1. 📈 Ticket Volume (Executive Overview)
Provides a high-level pulse of overall support center demand and workload distribution:
* **KPI Summary Cards:** Total Tickets (`2,330`), Open (`18`), In Progress (`400`), Resolved (`739`), and Closed (`1K`), broken down by Priority (**High:** `416`, **Medium:** `722`, **Low:** `1K`) and Source (**53%**, **36%**, **11%**).
* **Workdays vs. Weekends:** Donut chart comparing weekday (`84.94%`) vs. weekend (`15.06%`) ticket creation.
* **Work Hours Distribution:** Horizontal bar chart categorizing tickets across *Standard Work Hours* (`41%`), *Overnight* (`26%`), *Late Night* (`15%`), *Early Work Hours* (`9%`), and *Late Work Hours* (`8%`).
* **Product Group Breakdown:** Distribution across *Ready to use Software* (`43%`), *Custom Software Development* (`28%`), *Other* (`15%`), and *Training & Consulting Services* (`14%`).
* **Hourly & Daily Creation Heatmap:** Matrix visualizing peak ticket arrival times across all 7 days of the week and 24 hours of the day.
* **Monthly Tickets Trend:** Bar chart tracking monthly ticket volume from January to December.

### 2. 📋 Ticket Log (Granular Audit View)
A detailed, searchable operational table designed for drill-down auditing and ticket-level tracking:
* Displays **Ticket ID**, **Country Flag**, **Topic**, **Source**, **Priority**, **Status**, **Created Date & Time**, **First Response SLA Status**, **Resolution SLA Status**, **Assigned Agent**, **# of Agent Interactions**, and **Customer Rating (1–5 Stars)**.

### 3. ⏱️ Content & SLA (Compliance & Geographic Insights)
Focuses on service speed, SLA breaches, and international ticket distribution:
* **First Response SLA:** `86.65%` achieved (`2,019` tickets) vs. `13.35%` violated (`311` tickets), with an average residual time of `4 Min` and dynamic narrative insights.
* **Resolution SLA:** `66.39%` achieved (`1,547` tickets) vs. `33.61%` violated (`783` tickets), with an average residual time of `16 Min`.
* **SLA Breakdown Matrices:** Evaluates SLA violation percentages by **Ticket Priority** (High, Medium, Low) and **Channel Source** (Chat, Email, Phone).
* **Global Ticket Creation Statistics:** Country-by-country matrix (featuring dynamic country flags) cross-tabulated with ticket topics (*Bug report, Feature request, Pricing & licensing, Product setup, Purchasing & invoicing, Training request, Other*).

### 4. 🏆 Agent Performance (Team & CSAT Scorecard)
Evaluates individual productivity, efficiency, and customer satisfaction across support representatives:
* **Resolution Time by Topic:** Average minutes from ticket creation to resolution across different issue categories (e.g., *Bug reports* averaging `77 mins`).
* **Agent Interactions by Topic:** Average number of back-and-forth interactions required to resolve a ticket (e.g., *Other* at `6.6`, *Bug report* at `6.0`).
* **Agent SLA Scorecard:** Conditional-formatted table tracking each agent's total tickets, average resolution SLA, and counts of tickets *Within SLA* vs. *Violated SLA* for both First Response and Resolution.
* **Customer Rating Matrix:** Heatmap displaying the distribution of 1-star to 5-star customer ratings received by each agent.

## 🛠️ Tools & Techniques Used
* **Microsoft Power BI Desktop:** Data modeling, report layout, and interactive visualization.
* **DAX (Data Analysis Expressions):** Custom measures for SLA percentages, residual time calculations, dynamic narrative text summaries, and conditional formatting rules.
* **Power Query (M):** Data cleaning, date/time extraction (WeekNum, Day of Week, Hour bands), and flag URL integration.
* **UI/UX Design:** Custom background templates, page navigation tabs, bookmark-driven filter resets, and accessible color-coded heatmaps.

