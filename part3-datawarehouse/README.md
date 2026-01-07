\# Part 3: Data Warehouse and Star Schema Design



This folder contains the analytical data warehouse implementation for FlexiMart. The warehouse is designed using a star schema to support reporting, trend analysis, and business intelligence use cases.



The design separates transactional facts from descriptive dimensions to enable efficient aggregation and historical analysis.



---



\## Key Components



\- \*\*star\_schema\_design.md\*\*  

&nbsp; Conceptual explanation of the star schema design, including fact and dimension tables, design decisions, and sample data flow.



\- \*\*warehouse\_schema.sql\*\*  

&nbsp; SQL script that creates the data warehouse schema, including dimension tables and the fact\_sales table with foreign key constraints.



\- \*\*warehouse\_data.sql\*\*  

&nbsp; SQL script used to populate dimension tables and the fact table with cleaned and validated data.



\- \*\*analytics\_queries.sql\*\*  

&nbsp; Analytical SQL queries used to generate sales insights such as monthly revenue, category performance, and customer trends.



---



This part demonstrates dimensional modeling, surrogate key usage, and analytical query design.



