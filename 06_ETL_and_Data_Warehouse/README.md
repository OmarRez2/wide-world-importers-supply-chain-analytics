# ETL and data warehouse

The SQL design of the warehouse behind our Power BI report. Ahmed Saleh Abdelzaher supplied the warehouse.

| Step | Script | What it does |
|---|---|---|
| 1. Bronze tables | [ddl_bronze_layer](sql/data%20warehouse/Extract/ddl_bronze_layer.sql.reference) | Creates 48 tables that match the source |
| 2. Load | [loading_data_to_bronze](sql/data%20warehouse/Extract/loading_data_to_bronze.sql.reference) | Fills the empty Bronze tables from the WideWorldImporters sample database |
| 3. Silver tables | [ddl_silver_layer](sql/data%20warehouse/Extract/ddl_silver_layer.sql.reference) | Creates 31 tables for analysis, with explicit rules for computed columns |
| 4. Gold views | [gold_layer](sql/data%20warehouse/Load/gold_layer.sql.reference) | Builds 18 views. Power BI imports 11 of them, plus 3 Silver tables |

**Start with the Gold views.** A comment above each one says what one row stands for.

## Why the files end in `.sql.reference`

They record the design and are not meant to be run directly. They expect a database called `SupplyChainWarehouse` to exist already, and a full rebuild from these files has not been tested. The report reads the warehouse that was restored from Ahmed's backup.

## Other files

- [source/OOB](source/OOB/): Python classes that read the tables for the analysis notebooks. They ask for a read-only connection and refuse any database except the planned test database.
- [restore_cleaning_test](sql/restore_cleaning_test.sql.reference): a prepared script for restoring a separate test copy. It was not run in this form.

[How the cleaning was tested](../03_Data_Cleaning/candidate/README.md) · [Read-only profiling SQL](../02_Data_Understanding/sql/read_only/) · [Technical documentation](../docs/TECHNICAL_DOCUMENTATION.md#6-warehouse-and-gold-layer) · [Back to the project](../README.md)
