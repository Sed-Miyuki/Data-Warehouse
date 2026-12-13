# Data Warehouse Data Model

## Overview

The data warehouse organizes processed CRM and ERP data into structured relational tables across the Silver and Gold layers.

The Silver layer contains cleaned and integrated source data, while the Gold layer provides analytical structures for customer, product and sales analysis.

The data model documentation covers the tables, their attributes, their purpose and the relationships used for analytical queries.

## 1. Silver Layer – Cleaned and Integrated Data

The Silver layer contains standardized datasets derived from the original CRM and ERP sources.

It maintains source-specific tables after applying data cleansing, validation and integration logic.

### Database Structure

The Silver layer contains the following tables:

| Table | Source | Description |
|---|---|---|
| `crm_cust_info` | CRM | Customer identifiers, names, marital status and gender |
| `crm_prd_info` | CRM | Product identifiers, names, product lines, costs and availability dates |
| `crm_sales_details` | CRM | Sales transactions, order references, customer/product references, quantities and prices |
| `erp_cust_az12` | ERP | Customer demographic information, including birthdate and gender |
| `erp_loc_a101` | ERP | Customer location and country information |
| `erp_px_cat_g1v2` | ERP | Product category information and maintenance flags |

### Silver Layer Data Model

The following diagram illustrates the Silver-layer tables and their relationships.

![Silver Layer Data Model](assets/data_model_silver.png)

[Editable Silver Data Model](assets/data_model_silver.drawio)

### Transformations

The Silver layer applies the following transformations:

- Removes duplicate records using SQL window functions.
- Handles missing and null values.
- Standardizes categorical values such as gender and marital status.
- Converts and validates date fields.
- Cleans product and customer identifiers.
- Integrates related CRM and ERP records.

The resulting tables provide consistent source-aligned data for the Gold layer.

## 2. Gold Layer – Analytical Data Model

The Gold layer represents the final business-oriented data model.

It organizes the processed information into customer and product dimensions and a sales fact view.

The model follows a **Star Schema** design, where sales records are associated with customer and product attributes through their corresponding keys.

### Gold Layer Data Model

![Gold Layer Data Model](assets/data_model_gold.png)

[Editable Gold Data Model](assets/data_model_gold.drawio)

### Analytical Views

#### 1. dimension_customers

**Purpose:** Provides a consolidated customer dimension enriched with demographic and geographic attributes.

Key information includes:

- Customer surrogate key.
- Customer identifier.
- Customer names.
- Marital status.
- Gender.
- Birthdate.
- Country of residence.

The customer information is derived from the CRM and ERP customer-related datasets.

#### 2. dimension_products

**Purpose:** Provides a consolidated product dimension containing product details and categorization information.

Key information includes:

- Product surrogate key.
- Product identifier.
- Product name.
- Product category.
- Product cost.
- Product line.
- Maintenance status.

The product dimension combines relevant CRM and ERP product information.

#### 3. facts_sales_details

**Purpose:** Represents sales transaction information and connects sales records with customer and product dimensions.

Key information includes:

- Sales order number.
- Customer key.
- Product key.
- Order date.
- Shipping date.
- Quantity.
- Price.
- Sales amount.

The fact view provides the transaction-level information required for analytical queries.

## 3. Data Quality and Integrity

Data quality checks are maintained separately for the Silver and Gold layers.

### Silver Layer

The checks focus on:

- Duplicate customer and product records.
- Null values in important attributes.
- Invalid dates.
- Inconsistent categorical values.
- Incorrect or missing product information.

### Gold Layer

The checks focus on:

- Uniqueness of dimension keys.
- Missing dimension attributes.
- Fact-to-dimension key consistency.
- Sales amount validation.
- Integrity of analytical records.

These checks help identify inconsistencies before using the data for reporting and analysis.

## 4. Data Flow Between Layers

The overall data flow is:

**CRM and ERP CSV files → Bronze → Silver → Gold**

- Bronze stores the original source data.
- Silver contains cleaned and integrated source-level tables.
- Gold provides consolidated analytical dimensions and sales information.

The separation of these layers makes the transformation process easier to understand, validate and maintain.

## 5. Implementation Notes

- MySQL is used as the database system.
- Bronze, Silver and Gold are maintained as separate databases.
- SQL DDL scripts define the data structures.
- Stored procedures and SQL loading scripts implement the transformations.
- The Gold layer provides customer and product dimensions and a sales fact view.
- The warehouse is executed locally using MySQL.

