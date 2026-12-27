---
type: problem
title: Data Skew in Distributed Computing
created: 2026-12-18
updated: 2026-12-18
sources: ["[[data-engineering-fundamentals]]"]
tags: [data-skew, partitioning, distributed-computing, spark, performance, salting]
status: stable
---

# Data Skew in Distributed Computing

**Data skew** is the unequal distribution or imbalance of data across nodes or partitions in a distributed computing system, causing uneven task workloads and straggler bottlenecks (see [[data-engineering-fundamentals]], [[debugging-slow-spark-jobs]]).

## Causes

- **Non-uniform distribution of data**: Certain keys or values appear far more frequently than others (see [[data-engineering-fundamentals]]).
- **Inadequate partitioning strategy**: Choosing a partition key or scheme that concentrates records into a few partitions (see [[data-engineering-fundamentals]], [[spark-partitioning-and-shuffle]]).
- **Temporal skew**: Time-based bursts or uneven arrival rates across time windows (see [[data-engineering-fundamentals]]).

## Mitigation Techniques

Five primary strategies address data skew in distributed pipelines (see [[data-engineering-fundamentals]]):

1. **Adaptive Partitioning**: Dynamically adjusting partition boundaries or sizes at runtime (e.g., via [[adaptive-query-execution|Adaptive Query Execution]]) (see [[data-engineering-fundamentals]], [[adaptive-query-execution]]).
2. **Salting**: Appending a random or deterministic prefix/suffix ("salt") to skewed keys to spread hot keys across multiple partitions (see [[data-engineering-fundamentals]]).
3. **Repartitioning**: Redistributing records across a different number or set of partitions (see [[data-engineering-fundamentals]], [[spark-partitioning-and-shuffle]]).
4. **Sampling**: Inspecting a subset of data to detect skewed keys and inform partitioning boundaries (see [[data-engineering-fundamentals]]).
5. **Custom Partitioning**: Implementing domain-specific partitioners tailored to known key distributions (see [[data-engineering-fundamentals]]).

## Related

- [[data-engineering-fundamentals]]
- [[spark-partitioning-and-shuffle]]
- [[adaptive-query-execution]]
- [[debugging-slow-spark-jobs]]
- [[database-performance-optimization]]
