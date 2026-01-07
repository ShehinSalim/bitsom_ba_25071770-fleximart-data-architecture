\# Part 1: Relational Database ETL and Data Quality



This folder contains the implementation of the relational database ETL pipeline for FlexiMart. The objective of this part is to extract raw CSV data, clean and transform it, and load it into a normalized relational database schema.



The ETL process also performs data quality checks such as duplicate detection, missing value handling, and date standardization.



---



\## Key Components



\- \*\*etl\_pipeline.py\*\*  

&nbsp; Python ETL script that extracts raw data, applies transformations, performs data quality checks, and loads the data into MySQL.



\- \*\*schema\_documentation.md\*\*  

&nbsp; Detailed documentation of the relational database schema, including entity descriptions, relationships, and normalization justification (3NF).



\- \*\*business\_queries.sql\*\*  

&nbsp; SQL queries used to answer business questions based on the relational database.



\- \*\*data\_quality\_report.txt\*\*  

&nbsp; Auto-generated report produced by the ETL pipeline summarizing detected data quality issues and resolutions.



\- \*\*requirements.txt\*\*  

&nbsp; Python dependencies required to run the ETL pipeline.



---



This part demonstrates core data engineering skills including ETL design, data validation, and relational modeling.



