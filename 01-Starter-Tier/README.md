# Tier 1: Starter -  Pipelines, Ingestion, Storage & Extraction

### Welcome to **Tier 1**. 

The primary focus of this tier is to bridge the gap between local script writing and production-grade **ELT (Extract, Load, Transform)** paradigms. You will transition away from treating data as static local files and start treating it as an institutional asset flowing through structured infrastructure.

Before you touch massive clusters like EKS or real-time event streams like Kafka, you must master the mechanics of moving data reliably from `point A` to `point B`, managing permissions, and standardizing data formats.

---

## Tier Objectives

By the end of this tier, you are expected to be fully proficient in the following architectural and operational competencies:

### 1. Programmatic Ingestion & Storage Architecture
*   **Decoupled Storage:** Understand why production applications separate compute from storage, and how to use cloud object storage as a landing zone / data lake.
*   **Object Storage Mechanics:** Master bucket policies, structural prefixing (folder design for high-throughput partitioning), and object metadata.
*   **Data Serialization Formats:** Learn the performance, cost, and compression trade-offs between row-oriented formats (`CSV`, `JSON`) and columnar-oriented formats (`Parquet`).

### 2. Connectors & Automated Ingestion
*   **ELT vs. ETL Pipelines:** Articulate the architectural advantages of loading raw data directly into cloud storage/warehouses before transforming it.
*   **Change Data Capture (CDC) & Batch Ingestion:** Configure managed open-source connectors to pull delta loads from relational databases, APIs, and unstructured spreadsheets.
*   **Schema Evolution:** Learn how pipelines handle breaking changes when upstream data sources add, drop, or rename columns.

### 3. Production Environment & Collaboration Readiness
*   **Git & GitOps Workflows:** Move away from isolated individual branches. Learn to work out of a shared organization repository, handle merge conflicts, write comprehensive PR descriptions, and follow branch protection rules.
*   **Identity & Access Management (IAM):** Implement the principle of least privilege. You will learn to configure API keys, access tokens, and IAM roles without hardcoding credentials into pipelines.

---

## 🛠️ The Core Technology Stack

In this tier, you will interact with the following core tools daily. Refer to their individual `.md` files in this directory for deep-dives, architectural rationales, and local setups:

*   **[Python](./python.md):** Our primary language for custom extraction logic, API pagination, and data manipulation scripts.
*   **[Apache Airflow](./apache-airflow.md):** The programmatic workflow orchestrator used to build, schedule, and monitor our data engineering pipelines (DAGs).
*   **[AWS S3 (Simple Storage Service)](./aws-s3.md):** The backbone of our Data Lake. Used for landing raw extractions and storing structured data lake layers.
*   **[AWS Glue](./aws-glue.md):** Used for automated schema discovery (Glue Crawlers) and maintaining our central data catalog metastore.
*   **[AWS Athena](./aws-athena.md):** An interactive serverless query service used to analyze data directly in Amazon S3 using standard SQL.
*   **[PostgreSQL](./postgresql.md):** Our relational database simulation representing typical transactional production applications (OLTP).
*   **[APIs / SFTP / Google Sheets](./sources.md):** The standard business and third-party sources you will write pipelines to ingest data from regularly.
