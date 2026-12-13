# Screenshots
Developed an end-to-end Sales Analytics solution using Microsoft Fabric, starting with raw sales data ingestion from an HTTP source (RawSalesCSV) through a Data Pipeline (pl_ingest_sell). Implemented a three-layer Medallion Architecture (Bronze, Silver, and Gold) in Fabric Lakehouse, using PySpark notebooks for data cleaning, transformation, and enrichment.

Transformed the processed data into a Star Schema data model consisting of one Fact Table and four Dimension Tables in Fabric Data Warehouse. Used T-SQL for data transformation and connected Power BI using DirectLake mode to develop an interactive Sales Analytics Dashboard with KPI cards for Total Revenue, Total Orders, and Average Order Value, along with regional revenue maps, monthly sales trends, and product category analysis.

Implemented Row-Level Security (RLS) to restrict Regional Managers' access to their respective regional data. This project demonstrates practical experience in data engineering, data modelling, automated pipelines, and business intelligence.

Tech Stack: Microsoft Fabric, Lakehouse, Data Warehouse, Data Pipelines, PySpark, T-SQL, Power BI, DirectLake, DAX, RLS, and Delta Lake.
