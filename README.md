\# FlexiMart Data Architecture Project



\*\*Student Name:\*\* Shehin Salim  

\*\*Student ID:\*\* bitsom\_ba\_25071770  

\*\*Email:\*\* shehinsalim997@gmail.com  

\*\*Date:\*\* 08-01-2026



\## Project Overview



This project implements an end-to-end data architecture for FlexiMart, an e-commerce company. The solution covers data ingestion from raw CSV files, data cleaning and transformation, relational database design, NoSQL analysis using MongoDB, and a dimensional data warehouse with analytical reporting.



\## Repository Structure



├── part1-database-etl/
│ ├── etl_pipeline.py
│ ├── schema_documentation.md
│ ├── business_queries.sql
│ └── data_quality_report.txt
│
├── part2-nosql/
│ ├── nosql_analysis.md
│ ├── mongodb_operations.js
│ └── products_catalog.json
│
├── part3-datawarehouse/
│ ├── star_schema_design.md
│ ├── warehouse_schema.sql
│ ├── warehouse_data.sql
│ └── analytics_queries.sql
│
└── README.md


\## Technologies Used



\- Python 3.1.4 (pandas, mysql-connector-python)

\- MySQL WorkBench 8.0 CE

\- MongoDB 8.2.3

\- MongoDB Shell (mongosh)



\## Setup Instructions



\### MySQL Setup



```sql

CREATE DATABASE fleximart;

CREATE DATABASE fleximart\_dw;

# Run ETL pipeline
python part1-database-etl/etl_pipeline.py


# Run data warehouse schema and data
mysql -u root -p fleximart_dw < part3-datawarehouse/warehouse_schema.sql
mysql -u root -p fleximart_dw < part3-datawarehouse/warehouse_data.sql
mysql -u root -p fleximart_dw < part3-datawarehouse/analytics_queries.sql

MongoDB SetUp

# Start MongoDB server
mongod

# Execute MongoDB operations
cd part2-nosql
mongosh mongodb_operations.js


# Execute MongoDB operations
cd part2-nosql
mongosh mongodb_operations.js



Key Learnings

This project helped me understand the complete data engineering lifecycle, from raw data ingestion to analytics-ready data models. I gained hands-on experience in ETL development, relational and NoSQL database design, and star schema modeling for analytical workloads.



Challenges Faced

Handling inconsistent and missing values in raw CSV data required careful transformation logic using pandas.

Configuring MongoDB on Windows required setting up the correct data directory and shell environment.
