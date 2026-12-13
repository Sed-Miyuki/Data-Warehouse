# Data Warehouse Architecture

## Overview

The data warehouse consolidates raw CRM and ERP datasets into structured, analytics-ready data using a layered architecture based on the Medallion Architecture pattern.

The implementation uses **MySQL** for database management, with SQL scripts developed and executed locally through **Visual Studio Code**.

The architecture separates data processing into three logical layers:

- **Bronze:** Raw data ingestion.
- **Silver:** Data cleansing and integration.
- **Gold:** Analytical data modelling.

## Architecture Diagram

The following diagram illustrates the overall architecture, including the source datasets, database layers and flow of data through the warehouse.

![Data Warehouse Architecture](assets/data_architecture.png)

[Editable Architecture Diagram](assets/data_architechture.drawio)

## Data Processing Architecture

### 1. Source Systems

The warehouse uses two source systems:

**CRM (Customer Relationship Management)**
- `cust_info.csv` – Customer information.
- `prd_info.csv` – Product information.
- `sales_details.csv` – Sales transaction details.

**ERP (Enterprise Resource Planning)**
- `cust_az12.csv` – Customer demographic information.
- `loc_a101.csv` – Customer location information.
- `px_cat_g1v2.csv` – Product category and maintenance information.

These CSV files serve as the initial data sources for the warehouse.

### 2. Bronze Layer – Raw Data Ingestion

The Bronze layer stores raw data from the CRM and ERP source systems.

**Implementation:**
- Separate staging tables are defined for CRM and ERP datasets.
- Source CSV files are loaded into their corresponding raw tables.
- Data is preserved with minimal transformations to retain the original source information.
- Separate SQL loading scripts are maintained for CRM and ERP ingestion.

**Scripts:**
- `ddl_bronze_layer.sql`
- `load_crm_bronze.sql`
- `load_erp_bronze.sql`

### 3. Silver Layer – Data Cleansing and Integration

The Silver layer transforms raw source data into cleaned and standardized relational tables.

**Transformations include:**
- Handling duplicate records.
- Identifying and handling null values.
- Standardizing inconsistent values and formats.
- Converting data types.
- Validating dates and numerical fields.
- Integrating related CRM and ERP datasets.

The processed data is stored in structured tables that serve as the foundation for analytical modelling.

**Scripts:**
- `ddl_silver_layer.sql`
- `load_crm_silver.sql`
- `load_erp_silver.sql`

### 4. Gold Layer – Analytical Data Modelling

The Gold layer contains the final analytical data structures.

It organizes the processed data into customer and product dimensions and a sales fact view.

**Analytical objects:**
- `dimension_customers`
- `dimension_products`
- `facts_sales_details`

The model follows a Star Schema approach, allowing sales information to be analysed alongside customer and product attributes.

**Script:**
- `ddl_gold_layer.sql`

### 5. Data Quality Validation

Dedicated SQL scripts are used to check the integrity and consistency of the transformed data.

**Silver Layer Checks:**
- Duplicate record detection.
- Null and missing-value checks.
- Invalid date and value detection.
- Data standardization validation.

**Gold Layer Checks:**
- Duplicate dimension key detection.
- Referential integrity checks.
- Sales amount validation.
- Data consistency across analytical models.

**Validation scripts:**
- `silver_quality_check.sql`
- `gold_quality_check.sql`

## Database Organization

The Bronze, Silver and Gold layers are maintained in separate MySQL databases to provide logical isolation between processing stages.

Database definitions and table structures are maintained through SQL DDL scripts.

## Execution Environment

The project is developed and executed locally using MySQL, with Visual Studio Code used to manage and execute SQL scripts.

The processing flow is:

1. Initialize the warehouse databases.
2. Create Bronze-layer tables.
3. Load the CRM and ERP source datasets.
4. Create Silver-layer tables and execute transformation scripts.
5. Create Gold-layer analytical structures.
6. Execute data quality validation scripts.

CSV ingestion is performed separately from the transformation stored procedures.

## Implementation Limitations

- The warehouse runs locally and does not currently use a managed cloud data platform.
- Separate MySQL databases are used for the three processing layers.
- CSV ingestion is performed manually using MySQL loading commands.
- The implementation primarily follows full-load processing and does not include automated incremental loading or CDC.
- Pipeline scheduling and orchestration through tools such as Apache Airflow are not implemented.

## Dataset Attribution

The CRM and ERP datasets are sourced from [Data With Baraa](https://www.datawithbaraa.com/).

The project is an adapted implementation based on the educational SQL Data Warehouse project by [Data With Baraa](https://github.com/DataWithBaraa/sql-data-warehouse-project).