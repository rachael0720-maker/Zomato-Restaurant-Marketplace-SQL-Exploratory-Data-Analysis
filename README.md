# Zomato Restaurant Marketplace — SQL Exploratory Data Analysis

## Overview
An end-to-end SQL exploratory analysis of **65,535 Zomato restaurant listings** (56,617 unique restaurant names) across **7 major Indian metropolitan areas** and **997 neighborhoods**. Driven by 23 core business questions, this project evaluates marketplace supply, cuisine diversity, pricing tiers, customer rating behavior, online ordering penetration, table reservation adoption, and SQL query performance optimization.

---

## Problem Statement
To support marketplace discovery and restaurant partner growth, this analysis answers 23 operational questions across four pillars:
1. **Marketplace Supply & Footprint:** Total restaurant and cuisine counts, city-level distribution, and area-level density (Delhi NCR, Mumbai, Bengaluru, Pune, Kolkata, Hyderabad, Chennai).
2. **Pricing & Value Positioning:** Minimum and maximum cost for two, plus high-value eateries (`Rating > 4.0` and `Cost for Two < ₹500`).
3. **Customer Engagement & Quality:** Rating distributions, top-rated venues by city/area, most-reviewed restaurants, and popular dish trends (`FAMOUS_FOOD`).
4. **Digital Channel Adoption:** Online ordering vs. offline-only split and table reservation availability (overall and city-specific such as Mumbai).

---

## Key Analytical Findings

| Metric / Dimension | Finding | Supporting Data |
| :--- | :--- | :--- |
| **Marketplace Scale** | **65,535 listings** across **56,617 unique restaurants** and **8,917 cuisine combinations** | **Delhi NCR** (24,449; 37.3%) and **Mumbai** (15,279; 23.3%) make up **60.6%** of supply. |
| **Pricing Spectrum** | Cost for two ranges from **₹50 to ₹30,000** | Median cost is **₹350** (mean **₹465.77**). Highest: *Ocean Private Dining, Sahara Star Mumbai* (₹30,000); Lowest: ₹50 street-food venues in Delhi NCR. |
| **Ratings & Quality** | **44,829 rated** venues (mean **3.50★**, max **4.9★**); **20,706 unrated** (`-`) | **4,211** restaurants exceed **4.0★**; **23,664** sit between **3.5★ and 4.5★**. Top-reviewed: *Byg Brewski Brewing Company, Bengaluru* (4.9★, 19,305 ratings). |
| **Value Sweet Spot** | **1,090 restaurants** pair **>4.0★ ratings** with **cost for two under ₹500** | Averages **4.22★**—ideal for budget-friendly discovery collections. |
| **Online Ordering** | **46.7% online adoption** (30,589 online vs. 34,946 offline-only) | **Hyderabad (61.7%)** and **Kolkata (52.8%)** outpace **Delhi NCR (46.5%)** and **Mumbai (43.2%)**. |
| **Table Reservations** | Only **4.7% of listings (3,056)** offer reservations, yet they average **4.02★** vs. **3.50★** overall | **Delhi NCR (896)** and **Mumbai (760)** lead reservation volume; **1,427** reservation venues exceed **4.0★**. |
| **Cuisines & Dishes** | **North Indian** (6,165) and **North Indian, Chinese** (4,392) lead listings | Across **19,858** dish-tagged venues, *Pasta*, *Pizza*, *Butter Chicken*, *Dal Makhani*, and *Biryani* lead dish mentions. |

---

## SQL Performance & Schema Audit (Lessons Learned)
Running the 23 queries on the raw dataset surfaced critical schema and query-tuning opportunities for production analytics:
* **Prevent `VARCHAR` Numeric Sorting Traps:** Columns `RATING`, `RATING_COUNT`, and `COST_FOR_TWO` contain `'-'` placeholders, causing CSV imports to default to string types. Sorting or filtering strings (`ORDER BY COST_FOR_TWO DESC` or `COST_FOR_TWO < 500`) evaluates lexicographically (`'500' > '30000'`). Always clean placeholders via `NULLIF(col, '-')` and cast to `DECIMAL` / `INT`.
* **Normalize Multi-Value Fields (`CUSINE` & `FAMOUS_FOOD`):** Because dishes and cuisines are stored as comma-separated lists, exact-match filters (`WHERE famous_food = 'Panipuri'`) return only **2 rows**, whereas pattern matching (`LIKE '%Pani%Puri%'`) captures **271 venues**. In production, normalize these into bridge tables or add `FULLTEXT` indexes.
* **Index High-Selectivity Filter Columns:** Adding composite indexes on `(CITY, RATING)`, `(ONLINE_ORDER, RATING)`, and `(TABLE_RESERVATION)` eliminates full-table scans across 65.5K rows.

-
