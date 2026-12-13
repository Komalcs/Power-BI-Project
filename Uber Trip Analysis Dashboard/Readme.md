

## 📌 Project Overview
The **Uber Trip Analysis Dashboard** is a multi-page Business Intelligence solution built in **Microsoft Power BI**. Designed to analyze ride-hailing operations across **103.7K bookings** and **$1.6M in total booking value**, this report provides comprehensive visibility into rider demand, vehicle tier performance, geographic pickup/dropoff hotspots, and peak travel windows.

## 🎯 Key Objectives
* **Track Core Ride Metrics:** Monitor overall bookings, gross revenue, average fare, total mileage, average trip distance, and trip duration at a glance.
* **Analyze Vehicle Tier Performance:** Compare booking volumes, revenue generation, and mileage across **UberX**, **UberXL**, **Uber Comfort**, **Uber Black**, and **Uber Green**.
* **Identify Geographic Hotspots:** Pinpoint top pickup and drop-off locations as well as longest-distance routes to optimize driver positioning.
* **Uncover Temporal & Surge Patterns:** Evaluate ride demand across days of the week, hours of the day, and Day vs. Night shifts to support dynamic pricing and fleet allocation.

## 📊 Dashboard Pages & Features
The report includes persistent global filters for **Date** and **City** alongside interactive metric toggles and drill-through capabilities.

### 1. 📈 Overview Analysis (Executive Summary)
Provides a high-level snapshot of overall trip volume, fleet utilization, and location trends:
* **Top KPI Banner:** Total Bookings (`103.7K`), Total Booking Value (`$1.6M`), Avg Booking Value (`$15.0`), Total Trip Distance (`349K miles`), Avg Trip Distance (`3 miles`), and Avg Trip Time (`16 min`).
* **Total Bookings by Day:** Area trend line tracking daily ride fluctuations across a 30-day cycle.
* **Trip Distance by Day/Night:** Donut chart comparing Day Trip vs. Night Trip revenue and distance share.
* **Most Preferred Vehicle for Pickup:** Ranked horizontal bar chart showing **UberX** (`7.7K`) leading ahead of **Uber Comfort** (`3.4K`), **Uber Black** (`3.4K`), **UberXL** (`3.4K`), and **Uber Green** (`2.9K`).
* **Location Analysis & Top Locations:** Highlights the **Most Frequent Pickup Point** (*Penn Station/Madison Sq West*), **Most Frequent Dropoff Point** (*Upper East Side North*), and **Farthest Trip** (*Lower East Side → ...*), paired with a top-5 location volume chart.
* **Vehicle Type Analysis Table:** Custom visual table with vehicle icons comparing Total Bookings, Total Booking Value, Avg Booking Value, and Total Trip Distance across all five Uber tiers (led by **UberX** with `38,744` bookings and `$583,879.6` in value).

### 2. ⏰ Time Analysis (Peak Demand & Scheduling)
Focuses on temporal booking patterns with interactive metric switchers (**Total Bookings**, **Total Booking Value**, **Total Trip Distance**):
* **Total Bookings by Pickup Time:** Continuous 24-hour area chart showing demand ramping up at `6:00 AM` and peaking between `3:00 PM` and `6:00 PM`.
* **Total Bookings by Day Name:** Weekly trend curve illustrating higher weekend demand on **Saturday** (`18.7K`) and **Sunday** (`19.2K`) compared to mid-week dips on **Friday** (`9.3K`).
* **Total Bookings by Hour / Day Heatmap:** Matrix cross-tabulating hours (`0`–`23`) against days (`Mon`–`Sun`) alongside an hourly distribution bar chart to pinpoint peak rush hours.

### 3. 📋 Details (Granular Trip Log)
An operational, record-level table designed for auditing individual rides:
* Displays **Trip ID**, **Pickup Date**, **Pickup Hour**, **Vehicle**, **Payment Type** (*Uber Pay*, *Cash*), **No. of Passengers**, **Trip Distance**, **Booking Value**, **Pickup Location**, and **Total Bookings** with summary totals at the bottom (`146,478` passengers, `348,933.81` miles, `$1,553,672.8` total value, `103,728` bookings).

## 🛠️ Tools & Techniques Used
* **Microsoft Power BI Desktop:** Multi-page report architecture, custom visual formatting, and interactive filtering.
* **DAX (Data Analysis Expressions):** Measures for total/average booking values, trip distances, dynamic metric switching (Field Parameters / Bookmarks), and top-N location cards.
* **Power Query (M):** Data cleaning, datetime parsing (Pickup Hour, Day Name, Day/Night classification), and standardized location formatting.
* **UI/UX Design:** Cohesive periwinkle/indigo theme, custom KPI cards with vector icons, interactive bookmark buttons, and conditional heatmap matrices.


   git clone [https://github.com/your-username/uber-trip-analysis-dashboard.git](https://github.com/your-username/uber-trip-analysis-dashboard.git)
