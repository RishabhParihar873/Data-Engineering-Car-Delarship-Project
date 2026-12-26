# End-to-End Car Dealership Data Engineering Pipeline (Azure & Databricks)

## 📌 Project Overview
An end-to-end, metadata-driven data engineering pipeline built on Microsoft Azure to ingest, transform, and model car dealership sales data. The solution automates incremental data ingestion using watermark tracking and processes raw data through a Medallion Architecture (Bronze, Silver, Gold) into a query-ready Star Schema in Unity Catalog.

---

## 🏗️ Architecture
![Pipeline Architecture](images/architecture_diagram.png.jpg)

---

## 🛠️ Tech Stack
* **Orchestration & Ingestion:** Azure Data Factory (ADF)
* **Metadata & Watermark Tracking:** Azure SQL Database (Stored Procedures & Lookup Activities)
* **Data Lake Storage:** Azure Data Lake Storage Gen2 (ADLS Gen2)
* **Data Processing & Transformation:** Azure Databricks (PySpark, Spark SQL, Delta Lake)
* **Governance & Workflow Automation:** Unity Catalog & Databricks Workflows

---

## 🔄 Pipeline Workflow & Data Modeling
1. **Incremental Ingestion (ADF + Azure SQL):**
   * Uses a watermark control table in Azure SQL Database (`last_load` vs. `current_load`) to dynamically fetch only newly arrived records from the source into ADLS Gen2 (**Bronze** layer), followed by a Stored Procedure (`watermarkUpdate`) to update the high-watermark timestamp.
   * ![ADF Pipeline](images/adf_monitor_success.png.png)
2. **Data Cleansing & Enrichment (Silver Layer):**
   * PySpark notebooks in Databricks standardize schemas, handle null values, deduplicate records, and write cleaned Delta tables to the **Silver** container.
3. **Dimensional Modeling (Gold Layer - Star Schema):**
   * Built surrogate keys and modeled the business data into a **Star Schema** managed via **Unity Catalog**:
     * **Fact Table:** `fact_sales` (`Revenue`, `Units_sold`, foreign keys)
     * **Dimension Tables:** `dim_branch`, `dim_dealer`, `dim_model`, `dim_date`
   * ![Gold Star Schema](images/databricks_gold_tables.png.jpg)
4. **End-to-End Workflow Orchestration:**
   * Chained and automated the Silver and Gold transformation notebooks into a multi-task **Databricks Workflow** for reliable execution.
   * ![Databricks Workflow](images/databricks_workflow.png.jpg)

---

## 📂 Repository Structure
```text
├── adf_pipelines/          # Exported Azure Data Factory pipeline JSON definitions
├── databricks_notebooks/   # PySpark & SQL notebooks (Bronze, Silver, Gold layers)
├── sql_scripts/            # Azure SQL DDL scripts & watermark stored procedures
├── images/                 # Architecture diagram and pipeline execution screenshots
└── README.md               # Project documentation
```

---

## 🚀 Key Engineering Highlights
* **Incremental Processing:** Avoided costly full-table reloads by implementing dynamic watermark lookups and stored procedure updates in ADF.
* **ACID Transactions & Governance:** Leveraged Delta Lake and Unity Catalog for schema enforcement, table lineage, and centralized access control.
* **Automated Orchestration:** Scheduled and chained notebook dependencies end-to-end using Databricks Workflows.
