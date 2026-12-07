# DemandIQ NL — Demand Forecasting and Safety Stock Prioritisation

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?style=flat&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9-3776AB?style=flat&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat&logo=powerbi&logoColor=black)
![XGBoost](https://img.shields.io/badge/XGBoost-3.2.0-FF6600?style=flat)
![Prophet](https://img.shields.io/badge/Prophet-1.3.0-4285F4?style=flat)
![Status](https://img.shields.io/badge/Status-Complete-2ECC71?style=flat)

> **End-to-end predictive analytics pipeline** — from raw data ingestion to a boardroom-ready Power BI dashboard — framed as a Dutch FMCG distributor, using PostgreSQL, Python, and machine learning.

> **Scenario, not a real company.** The data is real public sales data from 10 Walmart stores in the US ([M5, Kaggle](https://www.kaggle.com/competitions/m5-forecasting-accuracy)). For this project it is framed as a fictional Utrecht FMCG distributor, called "Patel Mart B.V." in this repository and its PDFs, with Dutch region and category names as labels. It is unrelated to the "Patel Mart" in the [Supply Chain Intelligence](https://github.com/HP85-NL/Supply-chain-intelligence) project. All findings describe the dataset, not a real Dutch business. Source prices are in US dollars and shown as euros.

---

## 📊 Business Impact at a Glance

| Metric | Value | Label |
|---|---|---|
| 💶 Excess inventory vs an assumed 14-day blanket buffer | **€2.37M** | Estimated opportunity |
| 💰 Annual holding cost saving (@ 25%) | **€593K** | Estimated opportunity |
| ⚠️ High-priority SKU × Store combinations | **3,071 of 23,311 (13.2%)** | Observed finding |
| 📉 Forecast error (RMSE), XGBoost vs Prophet | **−22.7% on 10 products** (not like-for-like, see below) | Observed finding |
| 🏪 Revenue in the dataset | **€27.30M across 10 stores** | Observed finding |

---

## The Scenario — Patel Mart B.V. (fictional)

**Patel Mart B.V.** is a fictional Utrecht-based regional FMCG distributor supplying 10 retail locations across the Netherlands with €27.30M in annual revenue. The portfolio spans 3,000+ active SKUs across four categories — Voeding, Huishouden, Hobby & Vrije Tijd, and Persoonlijke Verzorging — serving retail partners across Utrecht, Zuid-Holland, Noord-Holland, and six other Dutch provinces.

In this scenario, Patel Mart manages inventory decisions manually — relying on spreadsheets, buyer intuition, and an assumed blanket 14-day safety stock rule applied uniformly across all SKUs and locations. The likely result: stockouts on volatile, high-velocity Voeding SKUs, and excess safety stock on stable, slow-moving categories.

**DemandIQ NL** replaces intuition with demand-driven safety stock and a weekly priority list — and estimates what the blanket rule costs in tied-up stock.

---

## The Business Problem

Two costly problems ran in parallel every single day at Patel Mart: 

- **Stockouts** — a SKU runs out. The shelf is empty. The customer walks to a competitor. Revenue is lost permanently and supplier relationships are damaged.
- **Overstock** — too much inventory sits in the warehouse. Working capital is tied up. Products approaching expiry get discounted or written off entirely.

Both problems shared one root cause: **no reliable way to know which SKUs, in which stores, were about to fail — before they fail.**

A demand planner managing 3,000+ SKUs across 10 store locations cannot manually monitor every combination every day. They need a system that surfaces the right signal at the right time:

> *"These are the SKU × Store combinations you need to act on this week — here is the risk level, here is why, and here is what the data recommends."*

**Against the assumed 14-day blanket rule, variability-based safety stock holds an estimated €2.37M less stock — about €593K a year in holding cost at a 25% rate (Estimated opportunity, not a realised saving).**

---

## What This Project Delivers

| Output | Business Value |
|---|---|
| Star schema data warehouse (37.2M fact rows) | Single source of truth for all demand and inventory decisions |
| XGBoost demand forecasting model | 22.7% lower forecast error — fewer emergency orders, better supplier planning |
| Stockout priority score | 3,071 high-priority SKU × Store combinations out of 23,311 — a ranking, not a stockout probability |
| Business value estimate | €2.37M excess inventory · €593K a year holding cost (Estimated opportunity) |
| 5-page Power BI executive dashboard | €27.30M revenue portfolio monitored live across 10 Dutch stores |

---

## Dashboard
 
> 🔴 **[View the Live Dashboard →](https://app.powerbi.com/view?r=eyJrIjoiMmIyY2MxYjUtZjhkYS00MTcxLWIzYzMtM2Q0N2E4Mzk2YjRkIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)**

---

### Home
*Navigation hub with project summary and KPI overview*

---

### Executive Summary
![Executive Summary](screenshots/screenshot_executive_summary.png) 
*€27.30M total revenue, 9M units, 740 SKUs across 10 stores. Revenue trend shows clear mid-year and Q4 seasonality aligned with Dutch retail calendar.*

---

### Stockout Risk
![Stockout Risk](screenshots/screenshot_stockout_risk.png)
*13.17% of SKU × Store locations are in the high-priority tier. Voeding (Food) leads at 15.64% risk rate. SKU × Store detail table with conditional formatting enables immediate demand planner action.*

---

### Inventory Health
![Inventory Health](screenshots/screenshot_inventory_health.png)
*Avg safety stock 5.47 units, reorder point 17.54 units, avg daily demand 2.43 units. Zuid-Holland carries the highest concentration of HIGH-risk scores. €593K a year estimated vs an assumed 14-day blanket rule.*

---

### Regional Performance
![Regional Performance](screenshots/screenshot_regional_performance.png)
*Utrecht leads at €21.8M revenue — 80% of total portfolio. Regional revenue trend (2020–2025) shows diverging trajectories across Dutch provinces — critical input for store-level safety stock sizing.*

---

### Forecast vs Actual
![Forecast vs Actual](screenshots/screenshot_forecast_vs_actual.png)
*XGBoost predicted vs actual demand by SKU. Avg actual: 31.91 units, avg predicted: 29.46 units, avg absolute error: 7.44 units. See the forecasting caveat below: the comparison with Prophet was not like-for-like.*

---

## Project Architecture

```
M5 Kaggle Dataset (Dutch FMCG adaptation — Patel Mart B.V.)
            │
            ▼
┌───────────────────────────┐
│      Staging Layer        │  Raw CSV → PostgreSQL
│         Phase 2           │  stg_calendar | stg_prices | stg_sales
│                           │  58.3M rows ingested via chunked streaming
└────────────┬──────────────┘
             │
             ▼
┌───────────────────────────┐
│      Warehouse Layer      │  Star schema transformation
│         Phase 3           │  dim_date | dim_product | dim_store
│                           │  dim_price | fact_sales → 37.2M rows
└────────────┬──────────────┘
             │
             ▼
┌───────────────────────────┐
│           EDA             │  Business-driven demand analysis
│         Phase 4           │  ABC classification, Dutch seasonality,
│                           │  category profiling, zero-sales detection
└────────────┬──────────────┘
             │
             ▼
┌───────────────────────────┐
│       Forecasting         │  Prophet vs XGBoost benchmarking
│         Phase 5           │  10 Class A SKUs, CA_3 Utrecht
│                           │  XGBoost −22.7% RMSE (not like-for-like)
└────────────┬──────────────┘
             │
             ▼
┌───────────────────────────┐
│     Inventory Engine      │  Statistical safety stock (Z × σ × √L)
│         Phase 6           │  Composite priority score 0–100
│                           │  23,311 rows at SKU × Store grain
└────────────┬──────────────┘
             │
             ▼
┌───────────────────────────┐
│   Business Value Layer    │  €2.37M excess inventory (estimated)
│   05_business_value.sql   │  €593K a year holding cost (estimated)
│                           │  Assumed 14-day rule vs statistical model
└────────────┬──────────────┘
             │
             ▼
┌───────────────────────────┐
│    Power BI Dashboard     │  5-page executive dashboard
│         Phase 7           │  Connected via PostgreSQL analytical views
│                           │  Live data — no flat file exports
└───────────────────────────┘
```

---

## Dataset

**Source:** [M5 Forecasting Competition](https://www.kaggle.com/competitions/m5-forecasting-accuracy) — a real-world retail demand benchmark used across academic research and industry supply chain modelling.

**Dutch FMCG Adaptation (Patel Mart B.V. context):**

The original US Walmart dataset was transformed to reflect a Dutch FMCG distributor operating from Utrecht:

- Product categories mapped to Dutch equivalents: `Voeding`, `Huishouden`, `Hobby & Vrije Tijd`, `Persoonlijke Verzorging`
- Store locations mapped to Dutch provinces and cities: Utrecht, Zuid-Holland, Noord-Holland, Drenthe, Groningen, Zeeland, Gelderland, Overijssel, Noord-Brabant, Friesland
- Dates aligned to the Dutch retail calendar with public holidays applied: Koningsdag, Bevrijdingsdag, Sinterklaas, Kerst
- Business context set as a current operational scenario at Patel Mart

These are scenario labels: regional and holiday patterns come from US stores and are not evidence about Dutch demand.

This localisation was deliberate: the goal was to build something meaningful to a Dutch hiring manager or supply chain stakeholder, not just execute a tutorial on a borrowed dataset.

---

## Key Findings

### Demand Structure
- **Voeding (Food)** has the highest share of high-priority combinations at **15.64%** — the top inventory priority for demand planners
- **997 Class A SKUs** drive 80% of total revenue — Pareto principle confirmed in the sales data
- **Holiday-flagged days show 6.4% lower demand** on average — note the flags are Dutch holiday labels applied to US sales data
- **Utrecht** is the highest-revenue region at **€21.8M** — the anchor location for the forecasting pilot

### Forecasting Results (Phase 5)

XGBoost benchmarked against Prophet on 10 Class A smooth-demand SKUs from store CA_3 ("Utrecht"), last 28 days held out:

| Metric | Result |
|---|---|
| SKUs where XGBoost outperformed Prophet | **10 out of 10** |
| Average RMSE improvement over Prophet | **22.7%** |
| Average MAPE improvement over Prophet | **21.3%** |
| Best individual gain (MAPE) | FOODS_3_389: 33.6% → 9.9% |
| Largest absolute improvement (MAPE) | FOODS_3_681: 124.3% → 42.8% |

**Caveat — not a like-for-like comparison.** XGBoost used recent actual demand (lags and rolling averages up to the previous day) inside the 28-day test window, while Prophet forecast all 28 days from the cut-off. XGBoost therefore had information Prophet did not, so this result does not yet justify switching models. Next step: both models forecasting 28 days ahead from the same cut-off, across more products and stores, against a seasonal naive baseline.

### Inventory Risk Engine (Phase 6)

| Metric | Value |
|---|---|
| Total SKU × Store combinations assessed | 23,311 |
| High-priority tier (score > 50) | **3,071 (13.2%)** |
| Tier thresholds | LOW ≤ 25 · MEDIUM 25–50 · HIGH > 50 (recalibrated from a first pass at 40 / 70; see the recalibration cell in `05_inventory_engine.ipynb`) |
| Score weights | 50% demand variability (CV) · 35% ABC class · 15% assumed lead time — a judgement call, not fitted |
| Portfolio showing some risk level (≥ LOW) | **657 SKUs across 87% of locations** |
| Safety stock formula | Z × σ × √L — Z = 1.65 (95% service level) |
| Reorder point formula | d̄ × L + Safety Stock |
| Avg safety stock across portfolio | **5.47 units** |
| Avg reorder point across portfolio | **17.54 units** |

> The score ranks where volatile, important, long-lead-time products sit. The source has no stock-on-hand data, so it is **not a measured stockout probability**.

### Business Value Quantification

| Metric | Value |
|---|---|
| Manual safety stock rule | Flat 14-day buffer — uniform across all SKUs |
| Optimised safety stock | Z × σ × √L — calibrated per SKU demand variability |
| Total excess inventory (Estimated opportunity) | **€2.37M** |
| Annual holding cost saving (@ 25% rate, Estimated opportunity) | **€593K** |
| SKU × Store combinations assessed | 23,311 |

> **Assumptions:** the 14-day blanket rule is assumed (it is not in the data); lead times are assumed by department (3, 5 or 7 days); 95% service level; 25% holding cost rate (a common rule of thumb); source prices in US dollars treated as euros. **Not included:** implementation costs, stockout costs if service drops, order quantity and shelf-life constraints. A pilot on Class A food in one region would test the estimate.

---

## What I Learned

### The hardest engineering problem: 58 million rows, one machine

The M5 sales dataset arrives as a wide-format CSV — 30,490 rows, each with 1,913 day-columns. PostgreSQL has a hard column limit of 1,600. The naive approach fails immediately.

The solution required rethinking the problem entirely: stream the file in chunks, melt each chunk from wide to long format in memory, and write to PostgreSQL incrementally. This turned a 30,490-row wide file into 58.3M tidy rows — one row per item, store, and date — without ever loading the full dataset into memory at once.

Two lessons: database constraints are not obstacles — they are signals that the data model needs to change. And production-grade pipelines are defined by what happens when the naive approach fails, not by what works on clean sample data.

### Why Prophet failed — and what that means for model selection

Prophet is a well-regarded model. On Dutch FMCG smooth demand data, it lost to XGBoost on all 10 SKUs. The reason is specific: Prophet's additive decomposition assumes stable, repeating seasonal cycles. FMCG demand at SKU level is shaped by price promotions, localised events, and store-level effects that do not repeat cleanly. XGBoost, given lagged demand features and calendar variables, captures these interactions without imposing structure the data does not support.

The lesson: model selection is a data question, not a preference. Run the benchmark. Let the numbers decide.

### Risk scores are only as good as their calibration

The first version of the stockout priority score flagged 6 HIGH combinations from 23,311 with a HIGH threshold of 70. That number was clearly wrong. The threshold was set by intuition rather than by looking at the actual score distribution. Investigating the distribution, recalibrating the tiers to 25 / 50, and validating against store volume rankings changed the output from 6 to 3,071. Both versions are visible in `05_inventory_engine.ipynb`; the 25 / 50 tiers are the ones written to `fact_inventory`.

The lesson: every model output needs a sanity check against something real. If a result looks too clean, it is almost certainly wrong.

### Business value must be calculated, not assumed

The inventory engine was complete at Phase 6 — risk scores were accurate, safety stock formulas were correct. But "accurate" is not the same as "impactful." The business value calculation (Phase 7 SQL) was the step that turned the model into a business case: an estimated €2.37M in excess inventory and €593K a year in holding cost, under stated assumptions. Without that number, the project tells a technical story. With it, it tells a business story. That distinction matters enormously in a Dutch corporate environment.

---

## Repository Structure

```
demandiq-nl/
│
├── README.md
│
├── DemandIQ_NL_Report.pdf                  # Project report
├── DemandIQ_NL_Blueprint.pdf               # Architecture and data dictionary
│
├── sql/
│   ├── 01_star_schema.sql                  # Schema design + table definitions
│   ├── 02_staging_layer.sql                # Staging table DDL
│   ├── 03_warehouse_layer.sql              # Dimension table DDL
│   ├── 04_warehouse_facts.sql              # Fact table DDL
│   ├── 05_business_value_calculation.sql   # €2.37M excess inventory | €593K (estimated)
│   └── 07_powerbi_views.sql                # Analytical views for Power BI
│
├── notebooks/
│   ├── 01_data_loading_and_staging.ipynb   # Staging ETL pipeline
│   ├── 02_warehouse_transformation.ipynb   # Star schema loading
│   ├── 03_eda.ipynb                        # Demand analysis + ABC classification
│   ├── 04_forecasting.ipynb                # Prophet vs XGBoost benchmarking
│   └── 05_inventory_engine.ipynb           # Safety stock + priority score
│
└── screenshots/                            # Dashboard page screenshots
```

Not yet published: the Power BI file (.pbix). The dashboard can be viewed via the live link above. The M5 data is not included; download it from Kaggle (see setup).

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Database | PostgreSQL 15 | Staging, warehouse, analytical views |
| Data Engineering | Python, pandas, psycopg2, SQLAlchemy | ETL pipeline, chunked loading |
| Forecasting | XGBoost 3.2.0, Prophet 1.3.0 | Demand prediction, model benchmarking |
| Dashboard | Power BI Desktop + Npgsql | Executive reporting layer |
| Environment | Jupyter Notebook | Interactive development |

---

## How to Run Locally

### Prerequisites
- PostgreSQL 15+
- Python 3.9+
- Jupyter Notebook
- Power BI Desktop (Windows)

### Setup

```bash
# 1. Clone the repo
git clone https://github.com/HP85-NL/demandiq-nl.git
cd demandiq-nl

# 2. Install Python dependencies
pip install pandas numpy sqlalchemy psycopg2-binary prophet xgboost jupyter tqdm

# 3. Download the M5 dataset from Kaggle
# https://www.kaggle.com/competitions/m5-forecasting-accuracy
# Place the three CSV files in: data/raw/

# 4. Create PostgreSQL database
createdb demandiq_nl

# 5. Run SQL schema files in order
psql -d demandiq_nl -f sql/01_star_schema.sql
psql -d demandiq_nl -f sql/02_staging_layer.sql
psql -d demandiq_nl -f sql/03_warehouse_layer.sql
psql -d demandiq_nl -f sql/04_warehouse_facts.sql
psql -d demandiq_nl -f sql/07_powerbi_views.sql

# 6. Run notebooks in order 01 → 05
jupyter notebook
```

**Power BI:** the .pbix is not yet in the repository. To rebuild, connect Power BI Desktop to your local `demandiq_nl` database and load the views from `07_powerbi_views.sql`.

---

## About

I am a data analyst with hands-on experience across the full analytics stack — SQL, Python, data modelling, machine learning, and BI reporting. As a portfolio project, DemandIQ NL is the system I built to replace manual inventory decisions with data-driven intelligence. My engineering background and MBA in data analytics support me in data and business. 

Most data projects stop at the analysis. This one does not. The pipeline goes from raw CSV ingestion through a production-grade star schema, into a benchmarked forecasting model, into a risk engine that produces actionable output at SKU × Store grain, and finally into a dashboard that a supply chain manager can open on Monday morning and know exactly where to focus. The business value layer closes the loop — translating model output into an estimated €2.37M of excess inventory and €593K a year in holding cost.

The Dutch FMCG market, especially the supply chain and logistics domain is where I want to apply this thinking at scale. Companies like Unilever, Albert Heijn, and Jumbo operate at a level where better demand forecasting and smarter inventory decisions translate directly into revenue recovery, reduced waste, and stronger supplier relationships. That is the impact I want to work on.

If you are hiring for a role where data engineering, analytical thinking, and business context need to sit in the same person — I would like to talk.

📧 harshil.patel150@gmail.com
💼 [LinkedIn](https://www.linkedin.com/in/harshil-patel-188b2274/)

---

*Dataset: M5 Forecasting Competition (Kaggle). Transformed and adapted for Dutch FMCG market context. Company name and business scenario are illustrative.*
