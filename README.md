# Coffee Shop Expansion Analysis – Snowflake Medallion Pipeline + SQL Business Intelligence

**Business Objective**  
Recommend the top 3 Indian cities for opening new offline coffee outlets using 1.5 years of sales data (Jan 2023 – Sep 2024).

**Project Highlights**  
- End-to-end Snowflake medallion architecture (Bronze → Silver → Gold)  
- 10 production-grade business KPIs as reusable views  
- Automated recommendation stored procedure  
- Cortex Analyst semantic model for natural-language querying  
- India-specific market size & rent-vs-revenue analysis  

**Tech Stack**  
- Snowflake (Bronze/Silver/Gold layers, Snowsight, Stored Procedures, Cortex Analyst)  
- SQL (aggregations, window functions, CTEs)  
- Medallion Architecture  

**Key Deliverables**  
- Bronze: Raw data landing with audit trail  
- Silver: Data cleaning & standardisation  
- Gold: 10 KPI views + final top-3 city recommendation  
- Automated PL/SQL-style stored procedure  
- Natural-language insights via Cortex Analyst  

---

### Project Directory Structure
```bash
coffee-shop-expansion-snowflake/
├── README.md
├── LICENSE
├── .gitignore
├── architecture/
│   └── medallion_architecture_diagram.png
├── data/                                      # Optional – reference CSVs only
│   ├── city.csv
│   ├── products.csv
│   ├── customers.csv
│   └── sales.csv
├── sql/
│   ├── 01_setup.sql
│   ├── 02_bronze.sql
│   ├── 03_silver.sql
│   ├── 04_gold_kpis.sql
│   ├── 05_procedure.sql
│   └── 06_cortex_analyst_guide.md
├── screenshots/                               # Highly recommended for LinkedIn & interviews
│   ├── 01_bronze_layer.png
│   ├── 02_silver_layer.png
│   ├── 03_gold_kpis.png
│   ├── 04_top_3_cities.png
│   └── 05_cortex_analyst.png
└── docs/
    └── project_walkthrough.md                 # Optional detailed walkthrough
