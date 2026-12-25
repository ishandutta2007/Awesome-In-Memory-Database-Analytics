# Awesome-In-Memory-Database-Analytics

# Top In-Memory Database & Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Hybrid Transactional/Analytical Processing (HTAP), Vectorized In-Memory OLAP, Distributed Memory Grids & Sub-Millisecond Real-Time Queries*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / enterprise database suites** and **open-source projects** for **In-Memory Database & Analytics**. These platforms keep operational and analytical datasets in system RAM or high-bandwidth GPU memory—combining ACID transactional speed with SIMD vectorized columnar scans, Apache Arrow zero-copy buffers, and distributed in-memory compute grids to run real-time analytics directly on live data without ETL delays.

**Examples** include SAP HANA, Redis Enterprise, SingleStore, Oracle TimesTen, GridGain, Aerospike, Volt Active Data, Couchbase, ClickHouse Cloud, and Apache Ignite (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for in-memory columnar & vectorized analytics (`ClickHouse`, `StarRocks`, `Apache Doris`, `DuckDB`, `Apache Druid`, `Apache Pinot`), distributed in-memory data & compute grids (`Apache Ignite`, `Hazelcast`, `Apache Geode`, `Tarantool`), high-throughput RAM key-value & query engines (`Valkey`, `Dragonfly`, `Garnet`, `Aerospike CE`), and native Arrow/GPU analytical accelerators (`Apache DataFusion`, `Polars`, `HeavyDB`) — ideal for database architects, real-time analytics engineers, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[SAP HANA Cloud](https://sap.com)**  
  Enterprise in-memory, column-oriented relational database management system uniting high-speed OLTP transactions, real-time OLAP analytics, spatial, and graph engines in RAM.

- **[Redis Enterprise & Redis Cloud](https://redis.io)**  
  In-memory database platform offering sub-millisecond key-value operations, real-time secondary indexing, analytical aggregations, JSON querying, and vector search in RAM.

- **[SingleStore (SingleStore Helios)](https://singlestore.com)**  
  Distributed in-memory rowstore and disk-backed columnstore HTAP database executing sub-millisecond transactions and real-time analytical SQL queries with LLVM JIT compilation.

- **[Oracle TimesTen In-Memory Database](https://oracle.com)**  
  Memory-optimized relational database delivering microsecond SQL response times for mission-critical capital markets, telecom, and real-time operational analytics.

- **[GridGain Cloud (Enterprise Apache Ignite)](https://gridgain.com)**  
  Managed memory-centric distributed database and compute platform built on Apache Ignite providing distributed ACID SQL transactions, colocated analytics, and persistent memory tiers.

- **[Aerospike Cloud](https://aerospike.com)**  
  Managed real-time NoSQL and analytical database utilizing a Hybrid Memory Architecture (RAM primary/secondary indexes + NVMe flash) for predictable sub-millisecond latency at scale.

- **[Volt Active Data (VoltDB)](https://voltactivedata.com)**  
  Enterprise in-memory, ACID-compliant NewSQL database built on shared-nothing partitions for real-time streaming decisions, materialized view aggregations, and fraud prevention.

- **[Couchbase Capella (Memory-First NoSQL & Analytics)](https://couchbase.com)**  
  Cloud-native memory-first distributed JSON document database combining sub-millisecond key-value caching with an isolated MPP SQL++ real-time analytics engine.

- **[ClickHouse Cloud](https://clickhouse.com)**  
  Serverless cloud edition of the open-source ClickHouse columnar OLAP database powered by SIMD vectorized execution, sparse primary indexes, and tiered RAM/NVMe caching.

- **[Oracle MySQL HeatWave](https://oracle.com)**  
  In-memory, massively parallel query accelerator integrated into MySQL Cloud Service delivering real-time OLAP analytics and machine learning directly on transactional data.

## Open-Source GitHub Projects

- **[Apache Ignite (`apache/ignite-3`)](https://github.com)**  
  Apache-2.0 distributed memory-centric database and compute grid supporting distributed ACID SQL transactions, key-value APIs, colocated analytics, and persistent memory tiers.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  
  Apache-2.0 ultra-fast open-source column-oriented OLAP database utilizing SIMD vectorization, runtime JIT compilation, and uncompressed/LZ4 RAM caches for real-time SQL analytics.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com)**  
  Apache-2.0 next-generation sub-second MPP analytical database featuring a native C++ SIMD vectorized engine, real-time updates, materialized views, and in-memory/NVMe caching.

- **[Apache Doris (`apache/doris`)](https://github.com)**  
  Apache-2.0 high-concurrency MPP real-time analytical database engineered with a vectorized execution engine, pipeline execution model, and inverted indexes for sub-second BI.

- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  
  MIT-licensed high-performance in-process analytical SQL database executing vectorized columnar queries directly in application RAM (`:memory:`) over Parquet, Arrow, and Iceberg.

- **[Valkey (`valkey-io/valkey`)](https://github.com)**  
  BSD-3-Clause Linux Foundation open-source in-memory key-value and data-structure store featuring multi-threaded I/O, clustering, Lua/Wasm scripting, and RDB/AOF persistence.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com)**  
  BSL-1.1 modern multi-threaded, shared-nothing in-memory datastore written in C++ drop-in compatible with Redis and Memcached APIs delivering 25x higher throughput and lower RAM usage.

- **[Hazelcast Platform (`hazelcast/hazelcast`)](https://github.com)**  
  Apache-2.0 distributed in-memory data grid (IMDG) and Jet stream-processing engine combining low-latency RAM key-value storage with distributed SQL and real-time aggregations.

- **[Apache Druid (`apache/druid`)](https://github.com)**  
  Apache-2.0 real-time analytics database designed for sub-second slice-and-dice queries on streaming event data using memory-mapped columnar segments and bitmap indexes.

- **[Apache Pinot (`apache/pinot`)](https://github.com)**  
  Apache-2.0 real-time distributed OLAP datastore created at LinkedIn delivering ultra-low-latency user-facing analytics with star-tree pre-aggregated indexes and memory-mapped segments.

- **[Tarantool (`tarantool/tarantool`)](https://github.com)**  
  BSD-2-Clause open-source in-memory computing platform combining a high-speed transactional NoSQL/SQL engine with an embedded Lua/C application server and WAL durability.

- **[Garnet (`microsoft/garnet`)](https://github.com)**  
  MIT-licensed high-performance remote cache-store from Microsoft Research built on Tsavorite supporting Redis RESP protocol, multi-threaded lock-free execution, and tiered RAM/SSD storage.

- **[Aerospike Community Edition (`aerospike/aerospike-server`)](https://github.com)**  
  AGPL-3.0 high-throughput distributed database combining in-memory primary/secondary indexes with flash-optimized storage for predictable sub-millisecond operational analytics.

- **[Apache Geode (`apache/geode`)](https://github.com)**  
  Apache-2.0 low-latency, high-concurrency distributed in-memory data management platform featuring continuous querying, WAN replication, and OQL object querying.

- **[Apache DataFusion (`apache/datafusion`)](https://github.com)**  
  Apache-2.0 extensible, ultra-fast vectorized query execution framework written in Rust on Apache Arrow in-memory columnar buffers.

- **[Memgraph (`memgraph/memgraph`)](https://github.com)**  
  BSL-1.1 / open-source high-performance in-memory C++ property graph database compatible with Cypher and Neo4j drivers for real-time streaming graph analytics.

- **[HeavyDB (`heavyai/heavydb`)](https://github.com)**  
  Apache-2.0 open-source GPU- and CPU-accelerated in-memory SQL analytics engine compiling SQL via LLVM for interactive geospatial and billion-row exploration.

### Additional Strong Open-Source Options

- **[Polars (`pola-rs/polars`)](https://github.com)** for an MIT-licensed multi-threaded Rust DataFrame and SQL engine leveraging Apache Arrow in-memory arrays and SIMD vectorization.
- **[QuestDB (`questdb/questdb`)](https://github.com)** for an Apache-2.0 high-throughput time-series SQL database utilizing SIMD instructions, memory-mapped storage, and zero-GC ingestion.
- **[Cube (`cube-js/cube`)](https://github.com)** for an Apache-2.0 semantic layer and in-memory pre-aggregation accelerator caching rolled-up analytical tables for sub-second BI queries.
- **[KeyDB (`Snapchat/KeyDB`)](https://github.com)** for a BSD-3-Clause multithreaded fork of Redis featuring Active-Active replication and FLASH storage tiering.
- **[Alluxio (`Alluxio/alluxio`)](https://github.com)** for an Apache-2.0 distributed in-memory/NVMe data orchestration cache sitting between S3/GCS data lakes and analytical compute engines.
