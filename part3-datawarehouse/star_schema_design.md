# Star Schema Design – FlexiMart Data Warehouse

## Section 1: Schema Overview

The FlexiMart Data Warehouse follows a star schema architecture designed to support analytical reporting and historical sales analysis. The schema separates transactional measures from descriptive dimensions, enabling efficient aggregations, drill-downs, and roll-up analysis.

The design is optimized for read-heavy analytical workloads and ensures referential integrity while preserving all valid sales data, even when source system values are missing.

---

## FACT TABLE: fact_sales

**Grain:**  
One row represents one product sold per transaction date (transaction line-item level).

**Business Process:**  
Customer sales transactions.

### Measures
- quantity_sold – Number of units sold
- unit_price – Price per unit at the time of sale
- discount_amount – Discount applied to the transaction
- total_amount – Final sales value after discount

### Foreign Keys
- date_key → dim_date
- product_key → dim_product
- customer_key → dim_customer

The fact table contains only numeric and transactional data to ensure fast aggregation and minimal redundancy.

---

## DIMENSION TABLE: dim_date

**Purpose:**  
Enables time-based analysis such as daily, monthly, quarterly, and yearly reporting.

**Type:**  
Conformed dimension.

### Attributes
- date_key (PK) – Surrogate key in YYYYMMDD format
- full_date
- day_of_week
- day_of_month
- month
- month_name
- quarter
- year
- is_weekend

This dimension supports chronological ordering and flexible time hierarchies.

---

## DIMENSION TABLE: dim_product

**Purpose:**  
Stores descriptive attributes related to products.

### Attributes
- product_key (PK) – Surrogate key
- product_id – Business identifier from source system
- product_name
- category
- subcategory
- unit_price

Separating product attributes into a dimension enables category-based analysis without duplicating product information in the fact table.

---

## DIMENSION TABLE: dim_customer

**Purpose:**  
Stores customer demographic and segmentation information.

### Attributes
- customer_key (PK) – Surrogate key
- customer_id – Business identifier from source system
- customer_name
- city
- state
- customer_segment

A default “Unknown Customer” record is maintained to handle missing or invalid customer references while preserving all sales transactions.

---

## Section 2: Design Decisions

The star schema is designed at the lowest level of granularity to provide maximum analytical flexibility. This allows detailed analysis by product, customer, and date while still supporting roll-up reporting at monthly, quarterly, and yearly levels.

Surrogate keys are used instead of natural keys to improve query performance, isolate the warehouse from changes in source systems, and ensure consistent historical tracking.

To prevent data loss, default “Unknown” dimension records are used when source data contains missing customer or product identifiers. This approach maintains referential integrity while ensuring all sales data is retained for analysis.

---

## Section 3: Sample Data Flow

### Source Transaction (Operational Data)

Transaction ID: T004  
Customer ID: NULL  
Product ID: P002  
Quantity: 1  
Unit Price: 3499  
Transaction Date: 2024-01-18  

### Data Warehouse Representation

**fact_sales**
date_key : 20240118
product_key : 3
customer_key : 1
quantity_sold : 1
unit_price : 3499
discount_amount : 0
total_amount : 3499


**dim_customer (Default Record)**
customer_key : 1
customer_id : 'UNKNOWN'
customer_name : 'Unknown Customer'
city : 'Unknown'
state : 'Unknown'
customer_segment : 'Unknown'


This design ensures that all valid sales transactions are captured in the data warehouse even when source system data is incomplete.
