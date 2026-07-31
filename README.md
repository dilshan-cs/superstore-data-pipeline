# ETL Pipeline & Data Warehouse — Superstore Sales Analytics

An end-to-end data engineering project that takes raw retail transaction data, engineers it into a dimensional data warehouse, and surfaces business insights through an interactive Power BI dashboard.

Built to demonstrate a full analytics stack: **Python ETL → PostgreSQL star schema → SQL OLAP analysis → Power BI visualization**, containerized with Docker for reproducible setup.

---

## Project Overview

The pipeline ingests the Superstore retail dataset and:

- Extracts raw transaction data from CSV
- Cleans and transforms it (deduplication, surrogate key generation)
- Models it as a **star schema** (4 dimension tables + 1 fact table)
- Loads it into a PostgreSQL data warehouse running in Docker
- Supports OLAP-style analytical SQL (rollups, grouping sets, window functions)
- Feeds a 3-page Power BI dashboard for business-facing reporting

---

## Tech Stack

| Layer | Tools |
|---|---|
| Extraction & Transformation | Python, Pandas |
| Data Warehouse | PostgreSQL (star schema) |
| Orchestration / Environment | Docker, Docker Compose |
| Database Connectivity | psycopg2 |
| Analytics (OLAP) | SQL (ROLLUP, GROUPING SETS, window functions) |
| Visualization / BI | Power BI |

---

## Data Warehouse Design

The warehouse follows a classic **star schema**, with `FACT SALES` at the center and four supporting dimensions. Note that `FACT SALES` references `DIM TIME` twice (`Order_Date_Key` and `Ship_Date_Key`) — a role-playing dimension pattern that enables both order-date and ship-date analysis (e.g. shipping delay) from a single time dimension.

```
                DIM CUSTOMER
                     │
DIM PRODUCT ── FACT SALES ── DIM LOCATION
                     │
                DIM TIME
          (Order_Date_Key, Ship_Date_Key)
```

**Dimensions:** `DIM CUSTOMER`, `DIM PRODUCT`, `DIM LOCATION`, `DIM TIME`
**Fact table:** `FACT SALES` — grain is one row per order line item, with measures: Sales, Quantity, Discount, Profit

Full DDL: [sql/schema.sql](sql/schema.sql)

---

## Project Structure

```
ETL-pipeline-super-Store
│
├── app/
│   ├── src/
│   │   ├── extract.py
│   │   ├── transform.py
│   │   ├── load.py
│   │   ├── database.py
│   │   ├── config.py
│   │   └── etl.py
│   │
│   ├── Dockerfile
│   └── requirements.txt
│
├── data/
│   ├── raw/
│   │   └── Sample - Superstore.csv
│   └── processed/
│       └── (cleaned dimension & fact CSVs)
│
├── sql/
│   ├── schema.sql
│   ├── OLAP.sql
│   └── materialized_view.sql
│
├── screenshots/
│   ├── Executive Overview.png
│   ├── Profitability Analysis.png
│   └── Customer Insights.png
│
├── super_store_visual.pbix
└── docker-compose.yml
```

---

## Running the Project

### Requirements
- Docker Desktop
- Docker Compose

### Step 1 — Open a terminal in the project folder

```bash
cd ETL-pipeline-super-Store
```

### Step 2 — Build and start the containers

```bash
docker compose up --build
```

This will:
- Build the ETL Docker image
- Create the PostgreSQL container
- Start the ETL container
- Execute the ETL pipeline
- Load all transformed data into PostgreSQL

### Step 3 — Wait for completion

```
========== ETL Pipeline Finished ==========
```

---

## Access PostgreSQL

```bash
docker exec -it postgres_container psql -U postgres -d super_store_db
```

**List all tables**
```sql
\dt
```

**Preview a table**
```sql
SELECT * FROM "DIM PRODUCT" LIMIT 5;
SELECT * FROM "DIM CUSTOMER" LIMIT 5;
SELECT * FROM "DIM LOCATION" LIMIT 5;
SELECT * FROM "DIM TIME" LIMIT 5;
SELECT * FROM "FACT SALES" LIMIT 5;
```

**Row counts**
```sql
SELECT COUNT(*) FROM "DIM PRODUCT";
SELECT COUNT(*) FROM "DIM CUSTOMER";
SELECT COUNT(*) FROM "DIM LOCATION";
SELECT COUNT(*) FROM "DIM TIME";
SELECT COUNT(*) FROM "FACT SALES";
```

**Describe a table**
```sql
\d "DIM PRODUCT"
\d "FACT SALES"
```

**Exit**
```sql
\q
```

---

## OLAP Analysis

[sql/OLAP.sql](sql/OLAP.sql) contains analytical queries built directly on the warehouse, covering:

- **ROLLUP with GROUPING()** — regional/category subtotal & grand-total reporting
- **GROUPING SETS** — flexible multi-level aggregation
- **LAG() / LEAD()** — month-over-month sales comparison
- **Running totals** — cumulative sales over time via window functions
- **DENSE_RANK()** — top-N products ranked within each category
- **Multi-dimensional filtering** — combined region × category × year slicing

These queries were used to validate the insights later visualized in Power BI — the dashboard numbers and the SQL numbers agree, which was a deliberate cross-check while building this project.

---

## Power BI Dashboard

The warehouse feeds a 3-page Power BI report (`super_store_visual.pbix`) designed to answer distinct business questions at each level: company performance, profitability drivers, and customer behavior.

### Page 1 — Executive Overview

![Executive Overview](screenshots/Executive%20Overview.png)

A top-level snapshot for a business stakeholder: **$2.30M** total sales, **$286.40K** total profit, a **12.47%** profit margin, across **5K orders** and **38K units**. The sales & profit trend line, regional sales map, and category breakdown give a first-glance read on where revenue comes from and how it's trending over time.

### Page 2 — Profitability Analysis

![Profitability Analysis](screenshots/Profitability%20Analysis.png)

Digs into *why* margin sits where it does. The Discount vs. Profit scatter plot shows profit compressing toward zero (and going negative) as discount increases — a classic finding in this dataset and a direct, quantified answer to "is discounting hurting us?" The Sub-Category profit ranking flags Copiers and Phones as the strongest profit contributors, while the decomposition tree lets you drill Region → Category to see exactly where profit is concentrated (West and East regions leading here).

### Page 3 — Customer Insights

![Customer Insights](screenshots/Customer%20Insights.png)

Shifts the lens to customers: top individual customers by sales and profit, the sales split across Consumer/Corporate/Home Office segments (Consumer leads at 50.6% of sales), and a segment-level summary table with customer counts and average order value — useful for spotting that Home Office, despite having the fewest customers, carries the highest average order value of the three segments.

### Data model

The Power BI semantic model mirrors the PostgreSQL star schema exactly — same tables, same relationships, same inactive `Ship_Date_Key` link — so measures like `Total Sales`, `Profit Margin %`, `Running Total Sales`, and `Sales Rank in Category` are defined once in DAX and reused across all three pages, the same way the OLAP SQL queries are reused across the warehouse.

---

## ETL Workflow

```
Extract
    ↓
Read Superstore CSV

    ↓
Transform
- Data cleaning
- Remove duplicates
- Create surrogate keys
- Build dimension tables
- Build fact table

    ↓
Load
Insert all tables into PostgreSQL

    ↓
Analyze
OLAP SQL queries + Power BI dashboard
```

---

## Skills Demonstrated

- Dimensional modeling (star schema design, surrogate keys, role-playing dimensions)
- Python-based ETL development (Pandas, modular extract/transform/load architecture)
- Containerized, reproducible data infrastructure (Docker, Docker Compose)
- Advanced SQL for analytics (window functions, ROLLUP, GROUPING SETS)
- Business intelligence dashboard design (Power BI, DAX measures, cross-page consistency)
- End-to-end ownership from raw data to stakeholder-ready visualization
