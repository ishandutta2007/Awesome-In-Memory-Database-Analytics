![Awesome In-Memory Database & Analytics Banner](assets/banner.svg)

<p align="left">
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-In-Memory-Database-Analytics/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-In-Memory-Database-Analytics?style=social" alt="GitHub_Stars"/></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome-In-Memory-Database-Analytics

## 🚀 Top In-Memory Database & Analytics Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Hybrid Transactional/Analytical Processing (HTAP), Vectorized In-Memory OLAP, Distributed Memory Grids & Sub-Millisecond Real-Time Queries*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms / enterprise database suites** and **open-source projects** for **In-Memory Database & Analytics**. These platforms keep operational and analytical datasets in system RAM or high-bandwidth GPU memory—combining ACID transactional speed with SIMD vectorized columnar scans, Apache Arrow zero-copy buffers, and distributed in-memory compute grids to run real-time analytics directly on live data without ETL delays.



**Examples** include SAP HANA, Redis Enterprise, SingleStore, Oracle TimesTen, GridGain, Aerospike, Volt Active Data, Couchbase, ClickHouse Cloud, and Apache Ignite (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for in-memory columnar & vectorized analytics (`ClickHouse`, `StarRocks`, `Apache Doris`, `DuckDB`, `Apache Druid`, `Apache Pinot`), distributed in-memory data & compute grids (`Apache Ignite`, `Hazelcast`, `Apache Geode`, `Tarantool`), high-throughput RAM key-value & query engines (`Valkey`, `Dragonfly`, `Garnet`, `Aerospike CE`), and native Arrow/GPU analytical accelerators (`Apache DataFusion`, `Polars`, `HeavyDB`) — ideal for database architects, real-time analytics engineers, and open-source builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global in-memory database market is estimated at **$8.05B–$8.65B in 2026** (up from ~$7.1B–$7.6B in 2025, growing at ~13%–15% CAGR), driven by real-time analytics, cloud-native microservices, and AI/ML workloads. The sector is **moderately concentrated** at the enterprise layer—where giants like Oracle and SAP command dominant market share—while remaining **highly fragmented** across open-source, caching, and specialized real-time OLAP engines.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle MySQL HeatWave](https://oracle.com)** | In-memory, massively parallel query accelerator integrated into MySQL Cloud Service delivering real-time OLAP analytics and machine learning directly on transactional data. | ~$0.70/ECPU-hr (MySQL DB); HeatWave nodes from ~$1.00+/hr | **Always Free:** 1 standalone MySQL HeatWave DB system (50 GB DB storage, 50 GB backup); plus **$300** OCI credits for **30 days**. | ~$365B+ Market Cap / $67.36B FY26 Revenue (Oracle) |
| **[Oracle TimesTen In-Memory Database](https://oracle.com)** | Memory-optimized relational database delivering microsecond SQL response times for mission-critical capital markets, telecom, and real-time operational analytics. | Per-Processor / OCPU enterprise licensing (BYOL or OCI) | **Always Free (TimesTen XE):** 16 GB max DB size (`PermSize`), up to 4 scaleout elements (16 GB each); **$300** OCI credits for **30 days**. | ~$365B+ Market Cap / $67.36B FY26 Revenue (Oracle) |
| **[SAP HANA Cloud](https://sap.com)** | Enterprise in-memory, column-oriented relational database management system uniting high-speed OLTP transactions, real-time OLAP analytics, spatial, and graph engines in RAM. | ~€0.75/Capacity Unit per month (SAP BTP consumption) | **SAP BTP Free Tier (`hana-free`):** Forever free (1 vCPU, 16 GB RAM, 80 GB storage, 1 instance, auto-stops nightly); or **30-day** Basic Trial. | ~$220B+ Market Cap / $45.7B TTM Revenue (SAP) |
| **[ClickHouse Cloud](https://clickhouse.com)** | Serverless cloud edition of the open-source ClickHouse columnar OLAP database powered by SIMD vectorized execution, sparse primary indexes, and tiered RAM/NVMe caching. | Basic tier from ~$60–$70/mo (part-time) or ~$0.22–$0.39+/compute-unit-hr; Scale from ~$499+/mo | **30-day free trial** with **$300** in free credits (no forever-free tier). | $25B Valuation / $250M+ ARR |
| **[Redis Enterprise & Redis Cloud](https://redis.io)** | In-memory database platform offering sub-millisecond key-value operations, real-time secondary indexing, analytical aggregations, JSON querying, and vector search in RAM. | Essentials tier starts at **$5/month** (~$0.007/hr) | **Always Free:** 30 MB memory, 100 ops/sec, 30 concurrent connections, 5 GB/mo network bandwidth. | $2.0B Valuation / $300M+ ARR |
| **[Couchbase Capella](https://couchbase.com)** | Cloud-native memory-first distributed JSON document database combining sub-millisecond key-value caching with an isolated MPP SQL++ real-time analytics engine. | Basic plan starts at **~$0.15/hr per node** (Developer Pro ~$0.35/hr) | **Always Free:** 1-node cluster with **8–10 GB** storage (auto-pauses after inactivity). | ~$1.2B–$1.35B Enterprise Value / ~$252M–$260M ARR |
| **[Aerospike Cloud](https://aerospike.com)** | Managed real-time NoSQL and analytical database utilizing a Hybrid Memory Architecture (RAM primary/secondary indexes + NVMe flash) for predictable sub-millisecond latency at scale. | Custom sizing quote (compute + cloud management + network); Community Edition self-managed is free up to 8 nodes / 2.5 TB | **60-day** multi-node free trial (custom-sized for evaluation). | ~$500M–$1B Est. Valuation / ~$43M–$58M Est. Revenue |
| **[SingleStore (SingleStore Helios)](https://singlestore.com)** | Distributed in-memory rowstore and disk-backed columnstore HTAP database executing sub-millisecond transactions and real-time analytical SQL queries with LLVM JIT compilation. | On-demand S-00 cluster (2 vCPU, 16 GB RAM) starts at **$0.99/hr** + ~$0.023/GB-mo storage | **Always Free (Shared Edition):** 1 GB compressed (~4 GB total) storage; plus **$500** in free trial credits for Standard Edition. | ~$500M Buyout Valuation / ~$123M Est. ARR |
| **[GridGain Cloud (Enterprise Apache Ignite)](https://gridgain.com)** | Managed memory-centric distributed database and compute platform built on Apache Ignite providing distributed ACID SQL transactions, colocated analytics, and persistent memory tiers. | Managed Nebula Small cluster starts at **$1.98/hr** (4 CPU, 30.5 GB RAM); Attached nodes from **$0.11/hr** | **30-day** free trial for cloud-native tools / Control Center (14 days free enterprise support on AWS Marketplace). | ~$10M–$20M Est. Annual Revenue |
| **[Volt Active Data (VoltDB)](https://voltactivedata.com)** | Enterprise in-memory, ACID-compliant NewSQL database built on shared-nothing partitions for real-time streaming decisions, materialized view aggregations, and fraud prevention. | Pro tier starts at **$6,000/year** (up to 3 nodes); AWS Marketplace Enterprise PAYG from **~$2.85/hr** | Evaluation / PoC trial licenses available upon request (no permanent free tier). | ~$3M–$8M Est. Annual Revenue |



## 🛠️ Open-Source GitHub Projects

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Apache-2.0 ultra-fast open-source column-oriented OLAP database utilizing SIMD vectorization, runtime JIT compilation, and uncompressed/LZ4 RAM caches for real-time SQL analytics.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  MIT-licensed high-performance in-process analytical SQL database executing vectorized columnar queries directly in application RAM (`:memory:`) over Parquet, Arrow, and Iceberg.

- **[Polars (`pola-rs/polars`)](https://github.com/pola-rs/polars)** [![GitHub_Stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers)  
  MIT-licensed multi-threaded Rust DataFrame and SQL engine leveraging Apache Arrow in-memory arrays and SIMD vectorization.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com/dragonflydb/dragonfly)** [![GitHub_Stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers)  
  BSL-1.1 modern multi-threaded, shared-nothing in-memory datastore written in C++ drop-in compatible with Redis and Memcached APIs delivering 25x higher throughput and lower RAM usage.

- **[Valkey (`valkey-io/valkey`)](https://github.com/valkey-io/valkey)** [![GitHub_Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  BSD-3-Clause Linux Foundation open-source in-memory key-value and data-structure store featuring multi-threaded I/O, clustering, Lua/Wasm scripting, and RDB/AOF persistence.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub_Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Apache-2.0 semantic layer and in-memory pre-aggregation accelerator caching rolled-up analytical tables for sub-second BI queries.

- **[QuestDB (`questdb/questdb`)](https://github.com/questdb/questdb)** [![GitHub_Stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  Apache-2.0 high-throughput time-series SQL database utilizing SIMD instructions, memory-mapped storage, and zero-GC ingestion.

- **[Apache Arrow (`apache/arrow`)](https://github.com/apache/arrow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/arrow?style=social&color=white)](https://github.com/apache/arrow/stargazers)  
  Apache-2.0 cross-language development platform for in-memory columnar data, enabling zero-copy reads and high-speed analytical pipelines.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  Apache-2.0 high-concurrency MPP real-time analytical database engineered with a vectorized execution engine, pipeline execution model, and inverted indexes for sub-second BI.

- **[Apache Druid (`apache/druid`)](https://github.com/apache/druid)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/druid?style=social&color=white)](https://github.com/apache/druid/stargazers)  
  Apache-2.0 real-time analytics database designed for sub-second slice-and-dice queries on streaming event data using memory-mapped columnar segments and bitmap indexes.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Apache-2.0 distributed in-memory SQL query engine designed to query large datasets across heterogeneous data sources at interactive speeds.

- **[KeyDB (`Snapchat/KeyDB`)](https://github.com/Snapchat/KeyDB)** [![GitHub_Stars](https://img.shields.io/github/stars/Snapchat/KeyDB?style=social&color=white)](https://github.com/Snapchat/KeyDB/stargazers)  
  BSD-3-Clause multithreaded fork of Redis featuring Active-Active replication and FLASH storage tiering.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Apache-2.0 next-generation sub-second MPP analytical database featuring a native C++ SIMD vectorized engine, real-time updates, materialized views, and in-memory/NVMe caching.

- **[Garnet (`microsoft/garnet`)](https://github.com/microsoft/garnet)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/garnet?style=social&color=white)](https://github.com/microsoft/garnet/stargazers)  
  MIT-licensed high-performance remote cache-store from Microsoft Research built on Tsavorite supporting Redis RESP protocol, multi-threaded lock-free execution, and tiered RAM/SSD storage.

- **[Apache DataFusion (`apache/datafusion`)](https://github.com/apache/datafusion)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/datafusion?style=social&color=white)](https://github.com/apache/datafusion/stargazers)  
  Apache-2.0 extensible, ultra-fast vectorized query execution framework written in Rust on Apache Arrow in-memory columnar buffers.

- **[Alluxio (`Alluxio/alluxio`)](https://github.com/Alluxio/alluxio)** [![GitHub_Stars](https://img.shields.io/github/stars/Alluxio/alluxio?style=social&color=white)](https://github.com/Alluxio/alluxio/stargazers)  
  Apache-2.0 distributed in-memory/NVMe data orchestration cache sitting between S3/GCS data lakes and analytical compute engines.

- **[Hazelcast Platform (`hazelcast/hazelcast`)](https://github.com/hazelcast/hazelcast)** [![GitHub_Stars](https://img.shields.io/github/stars/hazelcast/hazelcast?style=social&color=white)](https://github.com/hazelcast/hazelcast/stargazers)  
  Apache-2.0 distributed in-memory data grid (IMDG) and Jet stream-processing engine combining low-latency RAM key-value storage with distributed SQL and real-time aggregations.

- **[Apache Pinot (`apache/pinot`)](https://github.com/apache/pinot)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers)  
  Apache-2.0 real-time distributed OLAP datastore created at LinkedIn delivering ultra-low-latency user-facing analytics with star-tree pre-aggregated indexes and memory-mapped segments.

- **[Memgraph (`memgraph/memgraph`)](https://github.com/memgraph/memgraph)** [![GitHub_Stars](https://img.shields.io/github/stars/memgraph/memgraph?style=social&color=white)](https://github.com/memgraph/memgraph/stargazers)  
  BSL-1.1 / open-source high-performance in-memory C++ property graph database compatible with Cypher and Neo4j drivers for real-time streaming graph analytics.

- **[Tarantool (`tarantool/tarantool`)](https://github.com/tarantool/tarantool)** [![GitHub_Stars](https://img.shields.io/github/stars/tarantool/tarantool?style=social&color=white)](https://github.com/tarantool/tarantool/stargazers)  
  BSD-2-Clause open-source in-memory computing platform combining a high-speed transactional NoSQL/SQL engine with an embedded Lua/C application server and WAL durability.

- **[HeavyDB (`heavyai/heavydb`)](https://github.com/heavyai/heavydb)** [![GitHub_Stars](https://img.shields.io/github/stars/heavyai/heavydb?style=social&color=white)](https://github.com/heavyai/heavydb/stargazers)  
  Apache-2.0 open-source GPU- and CPU-accelerated in-memory SQL analytics engine compiling SQL via LLVM for interactive geospatial and billion-row exploration.

- **[Apache Geode (`apache/geode`)](https://github.com/apache/geode)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/geode?style=social&color=white)](https://github.com/apache/geode/stargazers)  
  Apache-2.0 low-latency, high-concurrency distributed in-memory data management platform featuring continuous querying, WAN replication, and OQL object querying.

- **[Aerospike Community Edition (`aerospike/aerospike-server`)](https://github.com/aerospike/aerospike-server)** [![GitHub_Stars](https://img.shields.io/github/stars/aerospike/aerospike-server?style=social&color=white)](https://github.com/aerospike/aerospike-server/stargazers)  
  AGPL-3.0 high-throughput distributed database combining in-memory primary/secondary indexes with flash-optimized storage for predictable sub-millisecond operational analytics.

- **[Apache Ignite (`apache/ignite-3`)](https://github.com/apache/ignite-3)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ignite-3?style=social&color=white)](https://github.com/apache/ignite-3/stargazers)  
  Apache-2.0 distributed memory-centric database and compute grid supporting distributed ACID SQL transactions, key-value APIs, colocated analytics, and persistent memory tiers.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-In-Memory-Database-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-In-Memory-Database-Analytics&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-In-Memory-Database-Analytics**! 🙏  
If you found this list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new projects or updates
- 📢 **Sharing** it with your team and community
- ☕ **[Buying me a coffee / Sponsoring on GitHub](https://github.com/sponsors/ishandutta2007)**
