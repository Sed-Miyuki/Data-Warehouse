# SQL Data Warehouse using Medallion Architecture

## Overview

A SQL-based data warehouse designed to consolidate and transform raw CRM and ERP data into structured, analytics-ready datasets.

The project implements a layered data processing architecture using **MySQL**, organizing data into Bronze, Silver, and Gold layers. It focuses on SQL-based ETL workflows, data cleansing, integration, dimensional modelling, and data quality validation.

## Key Features

- **Data Ingestion:** Loading raw CRM and ERP datasets from CSV files into staging tables.
- **ETL Development:** Implementing SQL-based data extraction, transformation, and loading workflows.
- **Data Cleansing:** Handling duplicates, null values, inconsistent formats, and invalid records.
- **Dimensional Modelling:** Designing customer and product dimensions alongside a sales fact view.
- **Data Quality:** Implementing validation checks for uniqueness, data consistency, and referential integrity.
- **Medallion Architecture:** Organizing data processing into Bronze, Silver, and Gold layers.

## Architecture

The warehouse follows the Medallion Architecture, separating data processing into three logical layers:

1. **Bronze Layer – Raw Data Ingestion:** Loads CRM and ERP datasets from CSV files into raw staging tables, preserving source data with minimal transformations.
2. **Silver Layer – Data Cleansing and Transformation:** Cleans, standardizes, and integrates source datasets using SQL transformations.
3. **Gold Layer – Analytical Data Models:** Organizes processed data into customer and product dimensions and a sales fact view for analytical queries.

### Overall Data Architecture

The following diagram illustrates the data flow from source systems through the three warehouse layers.

![Data Warehouse Architecture](assets/data_architecture.png)

[View Editable Architecture Diagram](assets/data_architechture.drawio)

### Data Models

The Silver and Gold layers contain the following relational structures.

**Silver Layer**

Contains cleaned and integrated CRM and ERP datasets, maintaining source-aligned tables for customers, products, and sales transactions.

![Silver Layer Data Model](assets/data_model_silver.png)

[View Editable Silver Data Model](assets/data_model_silver.drawio)

**Gold Layer**

Contains the analytical data model organized around customer and product dimensions and a sales fact view, following a Star Schema approach.

![Gold Layer Data Model](assets/data_model_gold.png)

[View Editable Gold Data Model](assets/data_model_gold.drawio)

For detailed explanations of the architecture, transformations, tables, and relationships, refer to:

- [Architecture Documentation](architechture.md)
- [Data Model Documentation](data_model.md)

## Technology Stack

| Category | Technologies |
|---|---|
| Database | MySQL |
| Query Language | SQL |
| Development Environment | Visual Studio Code |
| Data Sources | CRM and ERP CSV datasets |
| Techniques | ETL, Stored Procedures, Window Functions, Data Cleaning, Dimensional Modelling, Data Quality Checks |

## Key Implementation Details

- Structured the warehouse into three separate MySQL databases representing the Bronze, Silver, and Gold layers.
- Created database and table definitions using SQL DDL scripts.
- Developed SQL scripts and stored procedures for data loading and transformation.
- Used joins, window functions, conditional expressions, and aggregations for data cleansing and integration.
- Designed analytical models using fact and dimension structures.
- Implemented independent data quality checks for Silver and Gold layers.
- Documented the overall architecture, data flow, and relationships between analytical objects.

## Project Structure

```text
data_warehouse_project/
├── architechture.md
├── data_model.md
├── assets/
│   ├── data_architechture.drawio
│   ├── data_architecture.png
│   ├── data_model_gold.drawio
│   ├── data_model_gold.png
│   ├── data_model_silver.drawio
│   └── data_model_silver.png
├── checks/
│   ├── gold_quality_check.sql
│   └── silver_quality_check.sql
├── datasets/
│   ├── source_crm/
│   │   ├── cust_info.csv
│   │   ├── prd_info.csv
│   │   └── sales_details.csv
│   └── source_erp/
│       ├── cust_az12.csv
│       ├── loc_a101.csv
│       └── px_cat_g1v2.csv
├── LICENSE
├── readme.md
└── src/
    ├── ddl_database.sql
    ├── layer_bronze/
    │   ├── ddl_bronze_layer.sql
    │   ├── load_crm_bronze.sql
    │   └── load_erp_bronze.sql
    ├── layer_silver/
    │   ├── ddl_silver_layer.sql
    │   ├── load_crm_silver.sql
    │   └── load_erp_silver.sql
    └── layer_gold/
        └── ddl_gold_layer.sql
```

## Data Quality Checks

Dedicated SQL scripts validate the integrity and consistency of processed data.

**Silver Layer:**
- Duplicate record detection.
- Null and missing-value checks.
- Data standardization validation.
- Invalid date and value detection.

**Gold Layer:**
- Duplicate dimension key checks.
- Fact-to-dimension referential integrity.
- Sales amount validation.
- Data consistency checks across analytical models.

## Execution

The project was developed and executed locally using MySQL, with SQL scripts managed through Visual Studio Code.

The execution workflow is:

1. Create the warehouse databases using `ddl_database.sql`.
2. Create the Bronze-layer tables using the corresponding DDL script.
3. Load the CRM and ERP source datasets into the Bronze layer.
4. Create the Silver-layer tables and execute the transformation scripts.
5. Create the Gold-layer analytical models.
6. Execute the Silver and Gold data quality checks.

CSV ingestion is performed separately from the transformation stored procedures.

## Limitations

- The implementation runs locally using MySQL and does not currently use a managed cloud data warehouse.
- Separate databases are used to maintain logical separation between the Bronze, Silver, and Gold layers.
- CSV ingestion is performed manually using MySQL loading commands.
- The current implementation primarily follows full-load processing and does not include automated incremental loading or Change Data Capture (CDC).
- Pipeline scheduling and orchestration through tools such as Apache Airflow are not implemented.

## Data Sources and Acknowledgements

The CRM and ERP datasets are sourced from [Data With Baraa](https://www.datawithbaraa.com/).

The project is an adapted implementation based on the educational SQL Data Warehouse project by [Data With Baraa](https://github.com/DataWithBaraa/sql-data-warehouse-project), with MySQL-specific implementation and project modifications.