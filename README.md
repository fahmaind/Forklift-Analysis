# Forklift Dealer CRM & Quotation Pipeline Analysis (SQL)

A SQL case study built from 3+ years (2023–2026) of real B2B sales CRM data for a
heavy-equipment (forklift) distributor, covering lead intake, quotation activity,
and closed deals. The goal: turn a messy, manually-maintained spreadsheet CRM into
a queryable dataset and use SQL to answer questions a sales/marketing team would
actually ask — where demand is coming from, what converts, and where the pipeline
leaks.

> **Privacy note:** This is my own business data. All contact names, company
> names, phone numbers, and emails have been removed or replaced with synthetic
> IDs (`Company 001`, `Contact 001`, …) before this repo was created. The original
> source workbook is **not** included. See [`scripts/01_clean_and_anonymize.py`](scripts/01_clean_and_anonymize.py)
> for exactly how that was done.

---

## 1. Business context

The source data is a CRM spreadsheet used to track inbound sales inquiries for
industrial forklifts (diesel and electric), spanning:
- A **2023–2024** cohort (238 leads) — simple 2-stage tracking (`Deal` vs `Next Time`)
- A **2026** cohort (102 leads) — a more detailed pipeline (`Quotation Sent`,
  `Negotiation`, `Deal`, `Lost`, etc.), plus Rent-vs-Buy and a first-touch timestamp
- A **product catalog** (296 SKUs) listing every forklift model, its fuel type,
  and rated capacity — used to enrich and validate what was actually quoted

## 2. What I did

1. **Combined** two structurally different CRM exports into one unified `leads`
   table (see [`sql/00_schema.sql`](sql/00_schema.sql))
2. **Anonymized** every personally identifiable field with deterministic
   pseudonyms, so repeat-customer analysis still works without exposing real names
3. **Normalized** ~30 inconsistent free-text status values (`"Quotationn Sent"`,
   `"sent to group 08/06"`, `"FU"`, …) into 8 clean funnel stages
4. **Parsed** the free-text "unit offered" field into structured model codes,
   capacity (tons), and fuel type, using Hangcha's model-naming convention
   (verified against the product catalog — see query 4c)
5. **Loaded** everything into SQLite and wrote 7 SQL scripts to answer real
   sales/marketing questions
6. **Visualized** the key results (charts in `/images`)

## 3. Tools
`SQL (SQLite)` · `Python (pandas)` for cleaning/ETL · `matplotlib` for charts

## 4. Repo structure
```
├── data/
│   ├── leads_clean.csv            # unified, anonymized leads table
│   ├── product_catalog_clean.csv  # cleaned forklift model catalog
│   └── hangcha_crm.db             # SQLite database (both tables loaded)
├── sql/
│   ├── 00_schema.sql
│   ├── 01_lead_funnel.sql
│   ├── 02_monthly_trend.sql
│   ├── 03_location_performance.sql
│   ├── 04_product_demand.sql
│   ├── 05_rent_vs_buy.sql
│   ├── 06_repeat_customers.sql
│   └── 07_engagement_duration.sql
├── scripts/
│   ├── 01_clean_and_anonymize.py  # raw xlsx -> clean, anonymized CSVs
│   └── 02_run_queries.py          # runs all .sql files and prints results
└── images/                        # chart exports referenced below
```

---

## 5. Key findings

### 5.1 Funnel overview
343 leads all-time, 30% currently sit as closed-won `Deal`, and **43% are stuck
in "Nurture / Follow Up"** — the single biggest stage in the pipeline.

![Funnel distribution](images/funnel_distribution.png)

| Cohort | Total Leads | Deals Won | Win Rate |
|---|---|---|---|
| 2023–2024 | 238 | 92 | 38.7% |
| 2026 (in progress) | 102 | 11 | 10.8% |

The 2026 win rate looks much lower, but that's expected — it's an **open,
still-running pipeline** (many leads are still in Negotiation/Quotation Sent),
not a failure vs. the prior period. A fairer comparison needs to wait until the
2026 cohort fully closes out.

**Data-quality finding:** the 2023–2024 CRM never recorded a "Lost" status at
all — only `Deal` or `Next Time`. That means historically there's no visibility
into *why* deals were lost, only that they didn't close. This is a concrete
process gap worth fixing going forward (see recommendations).

### 5.2 Monthly trend (2026)
![Monthly trend](images/monthly_trend_2026.png)

Lead volume has stayed fairly flat (13–18/month), but **recorded deals dropped
to zero in May and June** — consistent with the "still in pipeline" explanation
above (leads are aging through Negotiation/Quotation Sent rather than actually
being lost).

### 5.3 Market / location performance
![Location performance](images/location_performance.png)

- **Jakarta and Surabaya are the two biggest markets** (55 and 33 leads), but
  Surabaya converts nearly 2x better (48.5% vs 29.1% win rate)
- **Morowali** (mining-industrial region) has the best combination of decent
  volume (14 leads) and the highest win rate (64.3%) of any high-volume city
- **Sidoarjo** has a tiny sample (4 leads) but a 75% win rate — worth watching
  as it scales
- **Bandung and Makassar** generated real volume (7 and 6 leads) but converted
  **zero** deals — worth a closer look at what's going wrong there (pricing?
  competitor presence? wrong product fit?)

### 5.4 Product demand
- Among leads where the requested model could be parsed, **electric forklifts
  dominate demand** (77 requests) over diesel (16 requests) — and diesel
  converted **zero** deals in this dataset; every closed deal with an
  identifiable model was electric
- The **CPD family** (electric counterbalance) is the single most requested
  model line (43 requests), averaging ~3T capacity
- Query `04c` demonstrates joining the anonymized lead table back to the
  official product catalog to confirm exact spec (voltage, battery Ah) for
  every closed deal — useful for after-sales / warranty teams too
- Note: ~73% of leads have no parseable model in the free-text "unit offer"
  field (blank, or a format the parser doesn't recognize) — another CRM
  data-entry gap worth tightening up

### 5.5 Rent vs Buy
90 of 102 tracked 2026 leads were "Buy" inquiries vs. just 5 "Rent" — buying is
the dominant intent for this customer base, so rental-focused marketing spend
would likely be inefficient right now.

### 5.6 Repeat customers
A small number of anonymized companies (`Company 213`, `Company 198`, …) each
account for 8 separate quotation requests with a **100% win rate** — these are
clearly the most valuable accounts to protect and account-manage closely.

### 5.7 Data-quality: follow-up cadence
Query 7 checks whether the "Latest Date" field is ever updated after the
initial inquiry is logged. **72–93% of leads across every stage show no
recorded update after the first log entry** — meaning the CRM is being used to
capture new inquiries but isn't consistently tracking follow-up activity. This
likely understates how much sales effort is actually happening, and is a good
target for process improvement (e.g. requiring a status/date update on every
touch).

---

## 6. Marketing & sales strategy takeaways

1. **Double down on Surabaya, Morowali, and Balikpapan** — these markets
   convert well above average; incremental marketing spend there should have
   better ROI than pushing harder into flat-converting Jakarta
2. **Investigate the Bandung/Makassar drop-off** — decent lead volume with
   zero conversions suggests a fixable gap (pricing, product fit, or follow-up
   speed) rather than a demand problem
3. **Lead with electric models in marketing materials** — demand and win rate
   both strongly favor electric over diesel; diesel content/ads may be
   under-indexed for what customers actually want
4. **Build a lightweight account-management motion for repeat buyers** —
   a handful of companies drive an outsized, high-win-rate share of the
   pipeline and deserve proactive relationship management, not just reactive
   quoting
5. **Fix two CRM process gaps**: (a) start capturing a "Lost" reason so future
   cohorts are comparable to 2026, and (b) require an actual "Latest Date"
   update on every follow-up touch so pipeline age/health can be measured
   accurately
6. **Prioritize follow-up on the "Nurture / Follow Up" bucket** — it's the
   single largest stage (43% of all leads); even a modest lift in
   follow-up-to-quotation conversion there would be the highest-leverage place
   to focus outbound effort

---

## 7. How to reproduce
```bash
# 1. Clean & anonymize (requires the private source .xlsx, not included)
python scripts/01_clean_and_anonymize.py

# 2. Load the clean CSVs into a SQLite database
python scripts/02_load_to_sqlite.py

# 3. Run all analysis queries and print results
python scripts/03_run_queries.py
```
