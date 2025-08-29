Project Title:

Sales Data Transformation with dbt on Snowflake

Short Objective:

Transform raw sales data into actionable business insights using dbt, Snowflake, and Python. Implement a simple data pipeline, from ingesting raw data to transforming it into clean, analytical tables.

High-Level Summary:

Ingest raw sales data in CSV format and load it into Snowflake using dbt.

Apply business logic to clean, enrich, and aggregate the data.

Implement modular dbt models for transformations, including both SQL and Python-based models.

Set up automated CI for dbt with GitHub Actions, including dependencies, seeding, and tests.

Ensure tests are written for data integrity and schema validation.

Minimum Requirements:

Tools: dbt, Python, Snowflake

Snowflake Edition: Developer or Standard edition with the ability to create databases and warehouses.

dbt Version: 1.0+ (compatible with Snowflake)

Deliverables (what must be committed to Git):

A clean, structured repository with:

dbt project: Models, seeds, tests, sources, and macros

CI configuration: GitHub Actions file for dbt tasks

Data sample: CSV files for the raw sales data

Tests: Schema tests and data validation tests

README.md: Documentation with setup instructions, project goals, and usage instructions

Profiles.yml: Configuration to connect dbt to Snowflake
