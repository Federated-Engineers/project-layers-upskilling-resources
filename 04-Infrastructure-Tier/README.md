# Tier 4: Cloud-Native Infrastructure, Deployment & Observability Platform

Welcome to the **Tier 4 (Infrastructure & Deployment)** repository. This tier represents the foundational engineering layer of our modern data platform. It shifts data operations into a fully containerized, cloud-native paradigm by leveraging **Kubernetes** to host operational data components, automating deployments via Infrastructure as Code (IaC), and implementing enterprise-grade monitoring, logging, and alerting frameworks.

This architecture ensures that ingestion (ELT), orchestration, and storage platforms remain resilient, auto-scalable, and self-healing.

---

## 🏗️ Architecture Overview

The Tier 4 platform is built from the ground up to support container-orchestrated data applications with high availability and deep visibility:

* **Container Orchestration:** Kubernetes (EKS/GKE/Self-managed) serving as the computing spine for all core data services.
* **Package Management:** Helm for modular, version-controlled deployment configurations of cluster applications.
* **Infrastructure as Code (IaC):** Terraform for provisioning cloud resources, networking structures, IAM configurations, and baseline Kubernetes clusters.
* **Ingestion & Data Movement (ELT):** Airbyte deployed natively within the cluster to handle automated data extraction and loading into the destination Data Warehouse.
* **Workflow Orchestration:** Apache Airflow utilizing the `KubernetesExecutor` or `KubernetesPodOperator` to launch isolated worker pods dynamically per task.
* **Platform Observability:** Prometheus for time-series metric collection and Grafana for rich, centralized operational dashboards and alerting.

---

## 🛠️ Technology Stack & Tech Stack Matrix

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Orchestration spine** | Kubernetes (K8s) | Orchestrates container lifecycles, resource allocations, and self-healing policies. |
| **Deployment Engine** | Helm | Manages, packages, and configures complex Kubernetes applications (Charts). |
| **Infrastructure (IaC)**| Terraform | Standardizes infrastructure provisioning (VPC, EKS, Node Groups, IAM Roles). |
| **Ingestion Engine** | Airbyte | Drives data ingestion via pre-built and custom connectors using an ELT design pattern. |
| **Workflow Management** | Apache Airflow | Schedules pipelines and runs isolated data tasks as ephemeral Kubernetes pods. |
| **Metrics Collector** | Prometheus | Scrapes and stores operational time-series metrics from applications and cluster nodes. |
| **Visualization Layer** | Grafana | Centralizes data platform infrastructure performance and query execution visibility. |
| **Containerization** | Docker | Containers application source code, custom plugins, and pipeline binaries. |
| **Storage Destination** | Data Warehouse | Scalable enterprise data lakehouse/warehouse acting as the landing target for ELT. |
