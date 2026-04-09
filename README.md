# Olist E-Commerce ETL Pipeline

Automated Python pipeline that extracts, cleans, and loads the Olist Brazilian e-commerce dataset into a SQLite data warehouse — ready for SQL analysis or dashboarding.

**Stack:** Python · pandas · SQLite  
**Dataset:** [Olist Brazilian E-Commerce (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — 100k orders, 9 relational tables

---

## What it does

The raw Olist data comes as 9 separate CSVs with Portuguese category names, text-formatted dates, and missing values scattered across tables. This pipeline automates the full cleanup:

| Stage | What happens |
|---|---|
| **Extract** | Loads all 9 CSVs, reports row counts and null rates per table |
| **Transform** | Fixes date types, translates product categories from Portuguese to English, adds `delivery_days` and `is_late` flags, builds a master orders join |
| **DQ Check** | Compares before/after row counts, flags remaining nulls — no silent data loss |
| **Load** | Writes 10 clean tables to `olist_warehouse.db` (SQLite) |
| **Verify** | Runs 4 SQL queries against the warehouse to confirm integrity |

---

## Key findings from the data

**Late deliveries tank reviews.**  
On-time orders average a 4.14 review score. Late orders drop to 2.55 — a 1.6-point gap that directly translates to lost repeat business. Only 7.9% of orders were late (8,714 out of 110,197 delivered), but those orders are doing serious damage to seller ratings.

**Revenue grew 20x from 2016 to 2018.**  
The platform scaled rapidly: from 329 orders and R$76k in 2016, to 45,101 orders and R$9.3M in 2017, to 54,011 orders and R$11.1M in 2018.

**Top 5 categories by revenue:**

| Category | Items Sold | Revenue (R$) |
|---|---|---|
| Bed Bath Table | 11,115 | 1,712,553 |
| Health Beauty | 9,670 | 1,657,373 |
| Computers Accessories | 7,827 | 1,585,330 |
| Furniture Decor | 8,334 | 1,430,176 |
| Watches Gifts | 5,991 | 1,429,217 |

---

## How to run

**Requirements:** Google Colab (free) + the Olist dataset downloaded from Kaggle.

1. Put all 9 Olist CSVs into a Google Drive folder called `olist`
2. Open `olist_etl_pipeline.ipynb` in Google Colab
3. Run all cells (`Runtime → Run all`)
4. Output: `olist_warehouse.db` saved back to your Drive folder

No local Python setup needed. Runs entirely in the browser.

---

## Output schema

The pipeline produces a `master_orders` table joining all 9 source tables, plus individual clean tables for each entity:

```
master_orders     — orders + items + payments + products + customers + reviews
orders            — cleaned with date types + delivery_days + is_late + time features
products          — with English category names
reviews           — null comment fields filled
order_items       — pass-through
order_payments    — pass-through
customers         — pass-through
sellers           — pass-through
geolocation       — pass-through
```

---

## Project context

This is P6 of a 7-part portfolio series built on the same Olist dataset:

- P1 — Python data cleaning (pandas)
- P2 — SQL analysis (PostgreSQL)
- P3 — Excel dashboard with VBA
- P4 — Power BI report
- P5 — Tableau Public dashboard
- **P6 — ETL pipeline (this project)**
- P7 — Full case study write-up

---

*Built by Aiman · ZETL Data Consultancy*
