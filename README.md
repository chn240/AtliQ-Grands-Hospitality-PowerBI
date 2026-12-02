# AtliQ Grands — Hospitality Revenue & Performance Analysis

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## Project Overview
**AtliQ Grands** owns multiple five-star luxury and business hotels across India. Facing stiff competition and declining market share due to reactive decision-making, the revenue management team needed a centralized analytics solution to monitor property performance, pricing efficiency, and booking behavior.

This interactive **Power BI dashboard** transforms raw booking and capacity records into actionable revenue insights across cities, properties, room classes, and booking platforms.

---

## Dashboard Preview
> *(Replace the paths below with your exported dashboard screenshots)*
![Dashboard Overview](assets/dashboard_overview.png)

---

## Data Model & Architecture
The report is built on a **Star Schema** data model:
* **Fact Tables:**
  * `fact_bookings` — Granular booking-level records (revenue generated, revenue realized, ratings, booking status, platform).
  * `fact_aggregated_bookings` — Daily property-level capacity and successful bookings.
* **Dimension Tables:**
  * `dim_hotels` — Property ID, property name, category (Luxury / Business), and city.
  * `dim_rooms` — Room ID and room class (Standard, Elite, Premium, Presidential).
  * `dim_date` — Calendar dates, week numbers, months, and weekday/weekend flags.

---

## Key Hospitality Metrics Tracked (DAX)
* **Revenue & Realization %:** Total revenue generated vs. actual revenue realized after cancellations/no-shows.
* **Occupancy %:** Ratio of total rooms booked to total rooms available.
* **ADR (Average Daily Rate):** Average rental revenue earned per occupied room (`Total Revenue / Rooms Sold`).
* **RevPAR (Revenue Per Available Room):** Overall room revenue efficiency (`Total Revenue / Total Available Rooms`).
* **Operational Capacity KPIs:**
  * **DSRN** — Daily Sellable Room Nights
  * **DBRN** — Daily Booked Room Nights
  * **DURN** — Daily Utilized Room Nights
* **WoW % Change:** Week-over-Week performance tracking across key metrics.

---

## Key Insights & Findings
* **City & Property Performance:** Metro hubs like **Mumbai, Bengaluru, Hyderabad, and Delhi** drive the bulk of revenue, with luxury properties (such as *AtliQ Exotica*) leading total revenue generation.
* **Cancellation Leakage:** High cancellation rates (~24–25%) significantly impact realized revenue, particularly across high-volume booking platforms and upper-tier room classes.
* **Weekday vs. Weekend Dynamics:** Distinct demand shifts occur between business weekdays and leisure weekends, highlighting opportunities for dynamic rate adjustments.
* **Pricing Consistency vs. Demand:** Static ADR across fluctuating occupancy weeks indicates under-utilized dynamic pricing.

---

## Strategic Recommendations
1. **Implement Dynamic Pricing:** Adjust room tariffs dynamically based on weekday/weekend demand, seasonality, and lead time rather than keeping ADR static.
2. **Reduce Cancellation Losses:** Revise last-minute cancellation penalties and offer non-refundable early-bird discounts on high-cancellation channels.
3. **Boost Direct Bookings:** Introduce loyalty perks or website-exclusive packages to shift share away from high-commission third-party aggregators.
4. **Targeted Weekday Promotions:** Bundle corporate breakfast/workspace packages to lift mid-week occupancy in business-heavy properties.

---

## Tools & Techniques Used
* **Power BI Desktop:** Interactive report design, custom tooltips, slicers, and KPI cards.
* **Power Query:** Data cleaning, type formatting, and transformation.
* **DAX:** Time-intelligence (`WoW %`) and hospitality-specific KPI calculations.

---

## How to Use
1. Clone this repository or download `AtliQ_Hospitality_Dashboard.pbix`.
2. Open the `.pbix` file in **Microsoft Power BI Desktop**.
3. Use the top/side slicers (**City, Property, Room Class, Booking Platform, Week No**) to explore granular trends.
