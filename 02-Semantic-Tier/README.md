# Tier 2: Semantic Layer & Analytics Engineering Platform

Welcome to the **Tier 2 (Semantic)** repository. This repository encompasses the core analytics engineering workflows, data modeling standards, and the supporting cloud infrastructure required to run a scalable, enterprise-grade analytical platform.

This platform leverages modern data stack tools to transform raw ingested data into structured, high-performance, and business-ready semantic models, ensuring data quality, governance, and seamless accessibility for downstream BI and data science workloads.

---

## 🏗️ Architecture Overview

The Tier 2 platform is architected around a robust, scalable, and fully automated cloud infrastructure:

* **Data Warehouse:** Snowflake (Multi-cluster, separated compute and storage).
* **Transformation & Modeling:** `dbt-core` (Data Build Tool) utilizing modular SQL modeling.
* **Orchestration:** Apache Airflow (Scheduling, dependency management, and monitoring).
* **Infrastructure as Code (IaC):** Terraform (Managing AWS and Snowflake resources).
* **Containerization & Deployment:** AWS ECS (Fargate) for serverless execution of dbt/Airflow workers, with container images hosted in AWS ECR.
* **CI/CD:** Automated testing, linting, and deployment pipelines to ensure zero-downtime production releases.

---

## 🛠️ Technology Stack & Tech Stack Matrix

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Data Warehouse** | Snowflake | Centralized analytical data platform with isolated compute environments. |
| **Transformation** | `dbt-core` (v1.7+) | Compiles and executes modular SQL for data transformations and tests. |
| **Language** | SQL (Snowflake Dialect) | Advanced analytical queries, window functions, and UDFs. |
| **Orchestration** | Apache Airflow | Triggers, schedules, and monitors end-to-end data transformation pipelines. |
| **IaC** | Terraform (v1.5+) | Codifies AWS infrastructure (ECS, ECR, VPC) and Snowflake objects (Roles, DBs, Warehouses). |
| **Compute / Runtime** | AWS ECS (Fargate) | Serverless container execution for Airflow tasks and dbt execution steps. |
| **Registry** | AWS ECR | Securely hosts Docker images for dbt and Airflow environments. |
| **CI/CD** | GitHub Actions / GitLab CI | Validates code quality (SQLFluff), runs dbt slim CI, and deploys infrastructure. |
