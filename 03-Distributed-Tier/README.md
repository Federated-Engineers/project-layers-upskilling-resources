# Tier 3: Distributed Processing & Query Engine Platform

Welcome to the **Tier 3 (Distributed)** repository. This tier is dedicated to large-scale big data processing, distributed compute architectures, and high-performance interactive query engines operating over a modern open data lakehouse. 

This platform shifts away from traditional data warehousing constraints to handle petabyte-scale datasets by leveraging decoupled storage and compute, open table formats, and optimized distributed computing frameworks.

---

## 🏗️ Architecture Overview

The Tier 3 platform is designed to process massive parallel workloads, manage unstructured/semi-structured datasets, and serve fast analytics directly over an object store:

* **Storage & Table Format:** Apache Iceberg metadata layer deployed on top of AWS S3, utilizing Apache Parquet as the underlying columnar storage format.
* **Distributed Compute:** Apache Spark and PySpark for heavy ETL, batch transformations, and machine learning feature engineering.
* **Compute Infrastructure:** AWS EMR (Elastic MapReduce) providing managed, auto-scaling Hadoop/Spark clusters.
* **Ad-hoc Query Engine:** Trino (formerly PrestoSQL) serving as the massively parallel processing (MPP) engine for ultra-fast, federated SQL queries over the data lake.
* **Orchestration:** Apache Airflow managing end-to-end distributed job dependencies, data lake maintenance tasks, and EMR step executions.
* **Network Infrastructure:** Isolated AWS VPC environments with strict subnetting, security groups, and private VPC Endpoints to secure data transit between S3, EMR, and Trino.

---

## 🛠️ Technology Stack & Tech Stack Matrix

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Distributed Engine** | Apache Spark / PySpark | Executes distributed data processing, complex aggregations, and large-scale ETL. |
| **Query Engine** | Trino | High-performance, distributed SQL query engine for interactive ad-hoc analysis. |
| **Table Format** | Apache Iceberg | Open high-performance table format providing ACID transactions, time travel, and schema evolution. |
| **Storage Format** | Apache Parquet | Columnar, highly compressed, and split-friendly file format optimized for big data. |
| **Platform / Runtime** | AWS EMR | Managed cluster platform for scaling Spark, Hive, and Presto/Trino instances. |
| **Orchestration** | Apache Airflow | Schedules workflows, spins up transient EMR clusters, and monitors job pipelines. |
| **Infrastructure & Networking** | AWS VPC, IAM, SG | Secures distributed nodes, manages IAM roles for EMR, and routes internal cluster traffic. |
| **CI/CD** | GitHub Actions / GitLab CI | Packages PySpark applications, runs unit tests (PyTest), and deploys code to S3/EMR. |
