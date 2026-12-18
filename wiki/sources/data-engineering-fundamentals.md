---
type: source
title: Data Engineering Fundamentals
created: 2026-12-18
updated: 2026-12-18
sources: []
tags: [data-engineering, etl, data-modeling, data-lineage, schema-evolution, data-skew, performance, data-quality]
status: stable
---

# Data Engineering Fundamentals

Personal study notes summarizing core data engineering concepts, from data types and storage architectures to ETL pipelines, modeling, governance, database optimization, and distributed data skew.

- **Original Title**: Data Engineering Fundamentals (sectioned notes)
- **Author**: Personal notes
- **Date**: 2026-12-18
- **Raw Path**: `raw/data engineering fundamentals.md`

## Key Takeaways

- **Data Taxonomy & 4Vs**: Data spans structured, semi-structured, and unstructured forms, characterized by Volume, Velocity, Variety, and Veracity (`raw/data engineering fundamentals.md`).
- **Storage & Pipeline Foundations**: Architectures evolve across Data Warehouse, Data Lake, and Data Lakehouse; ETL pipelines (Extract, Transform, Load) ingest from JDBC, ODBC, raw logs, APIs, and streams into formats like CSV, JSON, Parquet, and Avro, modeled via Star or Snowflake schemas (`raw/data engineering fundamentals.md`).
- **Governance & Compatibility**: Data Lineage maps table-to-job-to-table dependencies across raw, curated, and aggregated layers; Schema Evolution adapts dataset schemas over time (e.g., adding nullable Avro fields with defaults) while maintaining backward compatibility; Data Validation and Profiling checks completeness, consistency, accuracy, and integrity (`raw/data engineering fundamentals.md`).
- **Database Performance Optimization**: Query efficiency and storage cost rely on indexing (avoiding full table scans, enforcing uniqueness), partitioning (reducing scanned data, lifecycle management, parallelism), and compression (GZIP, LZOP, BZIP2, ZSTD, columnar compression) (`raw/data engineering fundamentals.md`).
- **Sampling & Data Skew**: Sampling strategies include random, stratified, and systematic sampling. Data skew—caused by non-uniform data, inadequate partitioning, or temporal skew—can be mitigated using adaptive partitioning, salting, repartitioning, sampling, and custom partitioning (`raw/data engineering fundamentals.md`).

## Notable Quotes & Diagrams

> "Schema Evolution: The ability to adapt and change the schema of a dataset over time without disrupting existing processes or systems." — Embedded slide (`raw/assets/Pasted image 20261218104358.png`), illustrating an Avro `Customer.avro` record adding a nullable `full_name` field (`"default": null`).

- **Data Lineage Diagram** (`raw/assets/Pasted image 20261218104022.png`): Shows end-to-end lineage from raw tables (`inventory`, `store_sales`, `date_dim`, `item`, `warehouse`) through `raw_to_curated_fact` and `raw_to_curated_dimension` jobs into curated tables, and onward through aggregation jobs (`curated_to_aggregated_simple_query`, `curated_to_aggregated_q2`, `curated_to_aggregated_q1`) to final aggregated tables (`simple`, `tpcds_q2`, `tpcds_q1`).

## Pages Created or Updated

- Created: [[data-modeling-and-formats]], [[database-performance-optimization]], [[data-skew]]
- Updated: [[lakehouse-architecture]], [[query-io-optimizations]], [[spark-partitioning-and-shuffle]]

## Related

- [[data-modeling-and-formats]]
- [[database-performance-optimization]]
- [[data-skew]]
- [[lakehouse-architecture]]
- [[query-io-optimizations]]
- [[spark-partitioning-and-shuffle]]
