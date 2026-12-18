---
type: concept
title: Data Modeling, Formats, and Governance Fundamentals
created: 2026-12-18
updated: 2026-12-18
sources: ["[[data-engineering-fundamentals]]"]
tags: [data-modeling, etl, data-formats, data-lineage, schema-evolution, data-quality, sampling]
status: stable
---

# Data Modeling, Formats, and Governance Fundamentals

Core data engineering pipelines move data from heterogeneous sources through ETL processes into structured analytical models while maintaining lineage, schema compatibility, and data quality (see [[data-engineering-fundamentals]]).

## Data Types and Properties (4Vs)

- **Types of Data**: Structured, Semi-structured, and Unstructured (see [[data-engineering-fundamentals]]).
- **Properties of Data (4Vs)**: Volume, Velocity, Variety, and Veracity (see [[data-engineering-fundamentals]]).

## Storage Paradigms and ETL Pipelines

- **Storage Architectures**: Data Warehouse, Data Lake, and Data Lakehouse (see [[data-engineering-fundamentals]], [[lakehouse-architecture]]).
- **ETL Pipeline**: Extract, Transform, and Load (see [[data-engineering-fundamentals]]).
- **Data Sources**: JDBC, ODBC, raw logs, APIs, and streams (see [[data-engineering-fundamentals]]).
- **Data Formats**: CSV, JSON, [[apache-parquet-format|Parquet]], and Avro (see [[data-engineering-fundamentals]]).

## Data Modeling

Analytical schemas organize data into **Fact** and **Dimension (Dim)** tables connected by **primary and foreign keys**, typically following either a **Star** or **Snowflake** schema (see [[data-engineering-fundamentals]]).

## Governance: Lineage, Schema Evolution, and Quality

- **Data Lineage**: Tracks table-to-job-to-table dependencies across pipeline stages—for example, raw tables (`inventory`, `store_sales`, `date_dim`, `item`, `warehouse`) feeding curated fact/dimension jobs and downstream aggregation jobs (`simple`, `tpcds_q1`, `tpcds_q2`) (see [[data-engineering-fundamentals]]).
- **Schema Evolution**: The ability to adapt and change a dataset's schema over time without disrupting existing processes or systems (see [[data-engineering-fundamentals]]). It allows adding, removing, or modifying columns as business requirements change while maintaining backward compatibility with older records—for example, adding a nullable field with `"default": null` in an Avro schema (see [[data-engineering-fundamentals]], [[iceberg-metadata-architecture]]).
- **Data Validation and Profiling**: Evaluates datasets along four dimensions: **Completeness**, **Consistency**, **Accuracy**, and **Integrity** (see [[data-engineering-fundamentals]]).
- **Data Sampling Techniques**: Random sampling, Stratified sampling, and Systematic sampling (see [[data-engineering-fundamentals]]).

## Related

- [[data-engineering-fundamentals]]
- [[lakehouse-architecture]]
- [[apache-parquet-format]]
- [[iceberg-metadata-architecture]]
- [[database-performance-optimization]]
- [[data-skew]]
