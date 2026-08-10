# Project-Tiers-Upskilling-Resources

# Federated Tier Upskilling Pointer

Welcome to **The Runway**—the official bridging environment for **Federated Engineers**. 

This repository is designed for your `Runway Week`, which takes place towards the end of your current project tier. Before you transition to the next `Tier`, you are given a full week of dedicated, hands-on autonomy to run experiments, break things in sandbox environments, and master the foundational tools of the upcoming `Tier` before you touch the project for that specific `Tier`.

---

## Why The Runway Exists

Moving from `tier` to `tier` means shifting your engineering mindset from a basic one to a more complex one. 
* *Locally executing scripts is not the same as managing warehouse state.*
* *Running single-threaded operations is not the same as managing distributed Spark executors.*

Instead of throwing you directly into a complex project, we give you a time-boxed **"Spike Sprint"** to build muscle memory, run local sandboxes, and gain confidence. **No passive YouTube tutorials here. We learn by breaking and building.**

---

```Text
+-------------------------------------------------------------------------------------------------+
|                                    FEDERATED ENGINEERS MATRIX                                   |
+------------------+------------------+------------------+------------------+---------------------+
| 🟢 STARTER       | 🔵 SEMANTIC      | 🟡 DISTRIBUTED    | 🟠 INFRASTRUCTURE| 🔴 VELOCITY         |
| (Core ETL)       | (Analytics Eng.) | (Big Data)       | (DevOps/GitOps)  | (Streaming)         |
+------------------+------------------+------------------+------------------+---------------------+
| • Python         | • dbt-core       | • Apache Spark   | • Terraform      | • Apache Kafka      |
| • Airflow        | • Snowflake      | • PySpark        | • Docker         | • KRaft             |
| • AWS S3/Athena  | • SQL Modeling   | • Parquet        | • Kubernetes     | • Strimzi           |
| • PostgreSQL     | • Terraform      | • AWS EMR        | • Prometheus     | • Kubernetes        |
| • AWS Glue/APIs  | • AWS ECS/ECR    | • Iceberg/Trino  | • Grafana/Airbyte| • Kafka Connect/CDC |
+------------------+------------------+------------------+------------------+---------------------+
| Phase 1: Ingest  | Phase 2: Model   | Phase 3: Scale   | Phase 4: Automate| Phase 5: Stream     |
+------------------+------------------+------------------+------------------+---------------------+
```

## The 5-Tier Journey & Bridging Milestones

| Current Tier | Target Tier | Bridge Milestone (What you do this week) | Key Technologies |
| :--- | :--- | :--- | :--- |
| 👋 **Just Joining** | 🟢 **Starter** <br>*(Core Data Pipelines)* | Master the fundamentals of raw data ingestion and pipeline orchestration. Learn how to extract, transport, and load data across cloud storage, APIs, and relational databases. | `Python`, `Apache Airflow`, `AWS S3`, `Athena`, `PostgreSQL`, `AWS Glue`, `SFTP`, `APIs`, `Google Sheets`, `AWS Lambda` |
| 🟢 **Starter** <br>*(Basic ETL)* | 🔵 **Semantic** <br>*(Analytics Eng.)* | Learn dbt project structure, compile SQL models, CI/CD, AWS ECS and configure Snowflake Infrastructures as a Code. | `dbt-core`, `Snowflake`, `SQL`, `Modeling`, `CI/CD`, `AWS ECS`, `AWS ECR`,  `Terraform`, `Airflow` | `Networking` |
| 🔵 **Semantic** <br>*(Analytics Eng.)* | 🟡 **Distributed** <br>*(Big Data)* | Master PySpark local sessions, JVM resource allocation, and distributed vs. single-node processing. | `Apache Spark`, `PySpark`, `Parquet`, `AWS EMR`, `Networking`, `CI/CD`, `Airflow`, `Iceberg`, `Trino`  |
| 🟡 **Distributed** <br>*(Big Data)* | 🟠 **Infrastructure** <br>*(DevOps/GitOps)* | Build infrastructure-as-code blueprints, containerize local services, and explore K8s based deployments. | `Terraform`, `Docker`, `Kubernetes`, `Prometheus`, `Grafana`, `Airflow`, `Airbyte`, `Data Warehousing`, `ELT` |
| 🟠 **Infrastructure** <br>*(DevOps/GitOps)*| 🔴 **Velocity** <br>*(Streaming)* | Run local multi-broker clusters, write basic producers/consumers, and understand offset management. | `Apache Kafka`, `KRaft`, `Strimzi`, `Kubernetes`, `Kafka Connects`, `CDC` |
