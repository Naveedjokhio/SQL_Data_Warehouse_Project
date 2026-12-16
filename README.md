# SQL Data Warehouse – End-to-End Data Engineering Project

## Project Overview

This project focuses on designing and implementing a modern SQL-based Data Warehouse using SQL Server. It integrates data from multiple source systems (CRM and ERP), transforms raw data into clean and structured datasets, and prepares business-ready data for analytical reporting.

The solution follows a Medallion Architecture (Bronze, Silver, and Gold) to organize data processing, improve data quality, and support analytical workloads.

## Objectives

- Build an end-to-end Data Warehouse using SQL Server.
- Integrate data from multiple source systems.
- Implement ETL processes using SQL.
- Apply data cleaning, standardization, and transformation techniques.
- Design dimensional models using Fact and Dimension tables.
- Implement a Star Schema for analytical queries.
- Maintain project documentation and version control.

## Data Architecture
<img width="1544" height="822" alt="Data Warehouse Project Arch" src="https://github.com/user-attachments/assets/5c01329f-6e93-4725-8a5e-bd79593d63b5" />



The project follows a three-layer Medallion Architecture:

### 1. Bronze Layer – Raw Data

- Ingest raw data from CRM and ERP source systems.
- Preserve source data without applying business transformations.
- Store raw records in structured SQL Server tables.
- Implement SQL-based loading procedures.

### 2. Silver Layer – Cleaned and Transformed Data

- Handle NULL values and duplicate records.
- Standardize data formats and naming conventions.
- Resolve data quality issues.
- Apply data cleansing and transformation rules.
- Integrate related CRM and ERP datasets.

### 3. Gold Layer – Business-Ready Data

- Build analytical Fact and Dimension tables.
- Implement dimensional data modeling.
- Develop a Star Schema.
- Prepare structured datasets for reporting and business intelligence.

## Technology Stack

| Technology | Purpose |
|---|---|
| SQL Server | Data Warehouse |
| SQL | ETL, transformations and queries |
| SSMS | Database development and management |
| Git & GitHub | Version control |
| Draw.io | Architecture and data modeling diagrams |

## Data Sources

The project uses two source systems:

**CRM (Customer Relationship Management)**
- Customer information
- Product information
- Sales details

**ERP (Enterprise Resource Planning)**
- Customer information
- Location information
- Product category information

## Data Modeling

The Gold layer follows a Star Schema consisting of:

**Dimension Tables**
- `dim_customers`
- `dim_products`

**Fact Table**
- `fact_sales`

The dimensional model supports analytical queries across customers, products, and sales transactions.

## Key Implementations

- Database and schema creation.
- DDL development for Bronze, Silver, and Gold layers.
- SQL-based ETL pipelines.
- Stored procedures for data loading.
- Data cleaning and standardization.
- CRM and ERP data integration.
- Fact and Dimension table development.
- Star Schema implementation.
- Data quality validation.
- Data flow and architecture documentation.

## Project Structure

```text
sql-data-warehouse/
│
├── datasets/
│   ├── source_crm/
│   └── source_erp/
│
├── docs/
│   ├── data_architecture.png
│   ├── data_model.png
│   ├── data_flow.png
│   └── data_catalog.md
│
├── scripts/
│   ├── init_database.sql
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
├── tests/
│   ├── quality_checks_silver.sql
│   └── quality_checks_gold.sql
│
└── README.md
```

## Expected Outcomes

- A centralized analytical Data Warehouse.
- Integrated CRM and ERP datasets.
- Improved data quality and consistency.
- Structured dimensional data models.
- Business-ready datasets for analytical reporting.

## Author

**Naveed Jokhio**

Data Engineer | SQL | Python | AWS | Snowflake | Microsoft Fabric

[LinkedIn](https://www.linkedin.com/in/naveed-jokhio/) | [GitHub](https://github.com/Naveedjokhio)

---

*This project is developed as a hands-on Data Engineering implementation to strengthen practical understanding of SQL-based Data Warehousing, ETL development, and dimensional data modeling.*
