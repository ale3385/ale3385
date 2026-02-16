# Alejandro Ramos

**Senior Data Engineer** | M.S. Statistics | Miami, FL

Building scalable data platforms and analytics infrastructure for healthcare and fintech.

Founder of **[DAR Analytics](https://daranalytics.io)** — a data engineering consultancy focused on designing modern data architectures, implementing robust ELT pipelines, and enabling data-driven decision making for organizations in regulated industries.

---

## What I Do

I design and build end-to-end data platforms with a focus on reliability, scalability, and cost efficiency. My work spans the full data lifecycle — from ingestion and transformation to modeling and observability.

**Core areas:**
- **Data Modeling & Transformation** — Dimensional modeling, slowly changing dimensions, and modular SQL transformations with dbt on Snowflake
- **Pipeline Orchestration** — Production Airflow DAGs with complex dependency management, SLA monitoring, and retry strategies (Astronomer)
- **Cloud Data Infrastructure** — AWS-native architectures using S3, EMR Serverless (PySpark), and Snowflake as the central warehouse
- **Data Quality** — Schema enforcement, freshness checks, and automated testing integrated into the transformation layer

---

## Tech Stack

### Data Warehouse & Transformation
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)

### Orchestration & Compute
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![Astronomer](https://img.shields.io/badge/Astronomer-1E1E50?style=flat&logoColor=white)
![EMR Serverless](https://img.shields.io/badge/EMR_Serverless-FF9900?style=flat&logo=amazonaws&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)

### Cloud & Infrastructure
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![S3](https://img.shields.io/badge/S3-569A31?style=flat&logo=amazons3&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)

### Languages & Tools
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

---

## Architecture Patterns I Work With

```
Sources (APIs, S3, SFTP, Databases)
        │
        ▼
┌─────────────────────────────┐
│   Airflow (Astronomer)      │  Orchestration layer
│   ├── Ingestion DAGs        │  API pulls, S3 discovery, SFTP sync
│   ├── EMR Serverless Jobs   │  Heavy transformations (PySpark)
│   └── dbt Orchestration     │  Model runs, tests, snapshots
└─────────────────────────────┘
        │
        ▼
┌─────────────────────────────┐
│   Snowflake                 │  Central data warehouse
│   ├── RAW / Landing         │  COPY INTO from S3, Snowpipe
│   ├── STAGING               │  dbt staging models (cleaning, typing)
│   ├── DATA MART             │  Business-layer dimensional models
│   └── HYBRID                │  Cross-domain joined datasets
└─────────────────────────────┘
        │
        ▼
   BI / Analytics / Reverse ETL
```

---

## Industry Experience

**Healthcare**
- Claims data pipelines, clinical data integration, HIPAA-compliant architectures
- Master Data Management (MDM) for patient and provider entities
- Analytics platforms supporting population health and operational reporting

**Fintech**
- Transaction processing and fraud detection data models
- Real-time and batch pipelines for marketplace and auction platforms
- Competitor intelligence and pricing analytics at scale (EMR Serverless)

---

## Featured Projects

[![dbt-snowflake-healthcare](https://img.shields.io/badge/dbt--snowflake--healthcare-FF694B?style=for-the-badge&logo=dbt&logoColor=white)](https://github.com/ale3385/dbt-snowflake-healthcare)
Production-grade dbt project for healthcare claims analytics on Snowflake. Dimensional modeling, incremental processing, data quality testing, SCD Type 2 snapshots.

[![airflow-data-pipelines](https://img.shields.io/badge/airflow--data--pipelines-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)](https://github.com/ale3385/airflow-data-pipelines)
Production-ready Airflow DAGs for healthcare data engineering. EMR Serverless batch processing, S3-to-Snowflake ingestion, dbt orchestration, API data pulls.

[![terraform-snowflake-infra](https://img.shields.io/badge/terraform--snowflake--infra-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://github.com/ale3385/terraform-snowflake-infra)
Infrastructure as Code for Snowflake. Modular Terraform managing warehouses, databases, RBAC roles, grants, and S3 storage integrations across environments.

[![spark-kafka-lakehouse](https://img.shields.io/badge/spark--kafka--lakehouse-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)](https://github.com/ale3385/spark-kafka-lakehouse)
Data lakehouse with Medallion architecture (Bronze/Silver/Gold). Spark Structured Streaming + Kafka for fintech transactions, Delta Lake, batch and real-time pipelines.

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alejandro-d-ramos/)
[![DAR Analytics](https://img.shields.io/badge/DAR_Analytics-1E1E50?style=flat&logoColor=white)](https://daranalytics.io)
[![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=flat&logo=twitter&logoColor=white)](https://twitter.com/ale3385)
