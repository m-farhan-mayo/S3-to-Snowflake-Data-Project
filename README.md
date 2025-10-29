# S3-to-Snowflake-Data-Project


This repository contains the SQL and configuration scripts for a complete data pipeline that extracts data from an AWS S3 bucket, loads it into a Snowflake data warehouse, and transforms it for analysis.

The pipeline is designed to handle raw data in both JSON and Parquet formats. It follows an ELT (Extract, Load,Transform) process:

Extract: Data is assumed to be already present in an S3 bucket.

Load: Snowflake is configured to connect to the S3 bucket. The raw JSON and Parquet data is then loaded into staging tables within Snowflake.

Transform: Once the data is in Snowflake, SQL scripts are run to clean, model, and move the data from staging tables into final, production-ready analytics tables.

File Breakdown (Project Recall)
Here is a description of what each file in the project does:

Creating_Database

Purpose: This is the initial setup script. It likely contains the SQL commands to create the main database, schemas (e.g., RAW, STAGING, PRODUCTION), and the virtual warehouse used for compute.

Connection_S3_To_Snowflake / S3-Snowflake

Purpose: These files contain the core configuration for connecting Snowflake to the S3 bucket. This involves creating key objects like:

Storage Integration: A secure object that allows Snowflake to access S3 without needing explicit credentials.

File Formats: Named objects that define the type of data being loaded (e.styles: my_json_format for JSON, my_parquet_format for Parquet).

External Stage: A named stage that points directly to the S3 bucket and path, using the Storage Integration and File Formats.

JSON_Data_Load

Purpose: This script uses the COPY INTO command to load raw JSON files from the S3 stage. The data is typically loaded into a single VARIANT column in a staging table for later parsing.

Parquet_Data

Purpose: This script also uses the COPY INTO command, but it's specifically for loading the Parquet files. Snowflake can automatically infer the schema from Parquet, so this script loads the data into a staging table with matching columns.

Transformations

Purpose: This is the final and most critical step (the "T" in ELT). After all raw data is loaded, this script runs a series of SQL queries to:

Parse the JSON data from the VARIANT column.

Clean and type-cast data from both JSON and Parquet sources.

Join data from different sources.

Create final, modeled tables (e.g., dimension and fact tables) in the PRODUCTION schema, ready for reporting or BI tools.
