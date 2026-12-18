# Types of Data
- Structured
- Unstructured
- Semi-structured
# Properties of Data (4Vs)
- Volume
- Velocity
- Variety
- Veracity
# Data Warehouse vs. Data Lake (Data Lakehouse)
- Data Warehouse
- Data Lake
- Data Lakehouse
# ETL Pipeline
- Extract
- Transform
- Load
# Data Sources
- JDBC
- ODBC
- Raw logs
- API's
- Streams
# Data Formats
- CSV
- JSON
- Parquet
- Avro
# Data Modeling
- Star vs. Snowflake schema
	- Fact
	- Dim
	- Primary / foreign keyss
# Data Lineage
![[Pasted image 20261218104022.png]]
# Schema Evolution
![[Pasted image 20261218104358.png]]
# Database Performance Optimization
- Indexing
	- Avoid full table scans!
	- Enforce data uniqueness and integrity
- Partitioning
	- Reduce amount of data scanned
	- Helps with data lifecycle management
	- Enables parallel processing
- Compression
	- Speed up data transfer, reduce storage & disk reads
	- GZIP, LZOP, BZIP2, ZSTD (Redshift examples)
		- Various tradeoffs between compression & speed
	- Columnar compression
# Data Sampling Techniques
- Random Sampling
- Stratified Sampling
- Systemic Sampling
# Data Skew Mechanisms
- Unequal distribution or imbalance data across various nodes or partitions in distributed computing systems
- Causes:
	- Non-uniform distribution of data
	- Inadequate partitioning strategy
	- Temporal skew
- Addressing Data Skew:
	1. Adaptive Partitioning
	2. Salting
	3. Repartitioning
	4. Sampling
	5. Custom Partitioning
# Data Validation and Profilling
- Completeness
- Consistency
- Accuracy
- Integrity