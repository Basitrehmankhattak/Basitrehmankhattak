# Basit ur Rehman
**Data Engineering & Analytics Intern (Stage de fin d'études, Feb–May 2027) | Python · SQL · dbt · Airflow · Power BI · AWS | M2 Sorbonne Paris Nord | Ex-EPITA**  
Paris, France (Île-de-France) | [Portfolio](https://basitrehmankhattak.github.io/BasiturRehmanPortfolio/) | [LinkedIn](https://www.linkedin.com/in/basitr-khattak/) | basitrehman97@gmail.com

> *À la recherche d'un stage de fin d'études de 4 à 6 mois (début entre février et mai 2027) en Data Engineering, Analytics Engineering ou Data Analysis, partout en France (convention de stage fournie par l'Université Sorbonne Paris Nord).*

## About Me

I am a Master's student in Paris pursuing an **M2 in Intelligent Systems & Computer Vision (SIVO)** at **Université Sorbonne Paris Nord**, after **3 semesters of the MSc Data Science & Analytics** at **EPITA Paris**.

My M2 combines data engineering, deep learning and networking, so I can build data platforms and understand the ML and infrastructure around them.

Before my Master's, I spent **3+ years working with operational data and cloud platforms** at **u-blox** and **NGT Sol**. I built Python and REST API scripts to extract and clean data from 50+ Jira instances, created Grafana and CloudWatch dashboards for SLA tracking, and produced monthly KPI reports for enterprise clients. Today I apply that production mindset to **Data & Analytics Engineering**: **ETL/ELT pipelines**, **dimensional data models** and **data quality checks** that are tested, observable and easy to operate.

- **Target:** a **4–6 month End-of-Studies Internship (*stage de fin d'études*) starting between February and May 2027** (*convention de stage* provided) in **Data Engineering**, **Analytics Engineering** or **Data Analysis**, anywhere in France (open to relocation).
- **Languages:** English (Fluent / C1) · French (Intermediate / B1) · Urdu / Hindi (Native).

## Featured Projects

### 1. Media Blind Spots: which humanitarian crises does the world ignore?
[Live site](https://basitrehmankhattak.github.io/media-blind-spots/) · [Code](https://github.com/Basitrehmankhattak/media-blind-spots)

Automated ELT pipeline comparing global news attention (GDELT, ~100k events/day) with UN OCHA crisis severity data (HDX HAPI, 940k records) to detect under-reported crises, published as a public website refreshed by Airflow.

- Ingested data with Python (paginated API, retries, idempotent downloads, backfills) and loaded it into Snowflake with internal stages and COPY INTO (JSON in VARIANT, lineage columns).
- Modelled RAW / STAGE / MART layers in dbt with 19 data tests; de-duplicated multi-level UN data to avoid double counting.
- Orchestrated daily and weekly Airflow 3 DAGs (download → load → dbt build → publish) with retries; secured Snowflake access with a key-pair service user.
- Finding: Sudan has ~12% of measured crisis severity but only ~1% of news coverage.

Tech: Python, Snowflake, dbt Core, Apache Airflow, Plotly, GitHub Pages.


### 3. [Automated Weather ELT & Observability Pipeline](https://github.com/Basitrehmankhattak/weather_data_project)
Containerized end-to-end **ELT pipeline** ingesting live meteorological REST API data into `PostgreSQL`, transforming staging layers into analytics-ready marts with **`dbt` Core**, orchestrated via **Apache Airflow**, and monitored in **Grafana**.
- Built modular `dbt` staging and mart models with automated schema and data quality tests (`unique`, `not_null`), 12/12 passing.
- Orchestrated containerized tasks using Airflow's `DockerOperator` and built live `Grafana` dashboards tracking ingestion latency, row throughput and pipeline health.
- **Tech:** Python, PostgreSQL, dbt Core, Apache Airflow, Grafana, Docker Compose.

### 3. [AWS Healthcare Big Data & MLOps Platform](https://github.com/Basitrehmankhattak/Aws-Healthcare-Bigdata-platform)
Event-driven **Medallion (`Bronze` / `Silver` / `Gold`) data lake** processing IoT telemetry and clinical batch records inside a private AWS VPC, with automated anomaly detection and cloud monitoring.
- **Tech:** AWS S3, Step Functions, Glue ETL, Athena, SageMaker, CloudWatch.

### 4. [Semantic News Recommendation Platform](https://github.com/Basitrehmankhattak/news-recommendation-platform)
Multi-stage recommendation pipeline on the Microsoft MIND dataset featuring `FAISS` vector retrieval, `LightGBM` ranking, and diversity re-ranking via Maximal Marginal Relevance (MMR).
- **Tech:** Python, FastAPI, FAISS, LightGBM, PostgreSQL, Docker.

### 5. [HealthVision: End-to-End MLOps Platform](https://github.com/Basitrehmankhattak/healthvision-diabetes-mlops)
End-to-end clinical ML pipeline featuring scheduled `Apache Airflow` ingestion, schema validation, `FastAPI` REST inference, interactive `Streamlit` UI, and live `Grafana` monitoring.
- **Tech:** Apache Airflow, FastAPI, Streamlit, PostgreSQL, Grafana, Docker.

## Technical Skills

| Category | Tools & Technologies |
| :--- | :--- |
| **Core Data Stack** | Python (`pandas`, `requests`, `psycopg2`, `SQLAlchemy`) · SQL (`PostgreSQL`, `MySQL` — CTEs, Window Functions, Query Optimization) · `dbt` Core (Dimensional Modeling, Schema Tests) · Apache Airflow (`DockerOperator`, `PythonOperator`) · ETL / ELT Pipelines ·Snowflake (stages, COPY INTO, VARIANT, key-pair auth) . Docker & Docker Compose · Git · Linux & Bash |
| **BI & Observability** | Power BI · Grafana · AWS CloudWatch · Excel · Jira / Confluence (`JQL`, REST APIs) |
| **Cloud Platforms** | **Microsoft Azure** (Certified Administrator; `Entra ID / Azure AD`, VMs, RBAC) · **AWS** (`S3`, `EC2`, `ECS`, `Glue ETL`, `Athena`, `Step Functions`, `Lambda`, `SageMaker`, `CloudWatch`, `IAM`) |
| **ML & Working Knowledge** | MongoDB · FastAPI · Streamlit · MLflow · PyTorch · Scikit-Learn · LightGBM · FAISS · GitHub Actions / GitLab CI (`CI/CD`) |
| **Infrastructure & Governance** | Linux (`Ubuntu`, `CentOS`, `RHEL`, `Debian`) · Windows Server (`AD DS`, `DNS`, `DHCP`, `GPO`) · `VMware ESXi` · `Hyper-V` · `Veeam` Backup & Recovery · `Okta` SSO · `ServiceNow` · ITIL / CAB |

## Experience

### Data & Platform Operations Analyst — u-blox
*u-blox (Swiss HQ), Lahore, Pakistan — Global Team · May 2022 – Sep 2024*
- **Data Extraction & Automation:** Built `Python`, `Postman` and `Jira`/`Confluence` REST API scripts (`JQL`) to extract, clean and structure operational data across **50+ Jira instances**, including CSV bulk imports/exports and schema mappings for R&D team onboarding.
- **Dashboards & Reporting:** Built `Jira`, **Grafana** and **AWS CloudWatch** dashboards for ticket velocity, SLA and service-health tracking, saving **~15 hours/month** of manual reporting and helping cut the global backlog by **~80%** (1,000+ to <200 open tickets) with a **4.9/5 user satisfaction rating**.
- **Cloud Platform Operations:** Administered hybrid **Microsoft Azure** and **AWS** environments (`Entra ID`, VMs, RBAC, `EC2`, `ECS`, `S3`, `IAM`) with least-privilege access governance for global R&D teams, and worked with senior engineers on the Jira cloud migration audit.
- **Change Management & Disaster Recovery:** Led CAB change management for zero-downtime cloud migrations and took part in full-site disaster recovery after a ransomware incident (`~200 machines` on-site within a `1,500-device` global recovery).

### Data & Reporting Analyst — Next Generation Technology Solutions (NGT Sol)
*Lahore, Pakistan · On-site · Sep 2021 – May 2022*
- **SLA & KPI Reporting:** Extracted, cleaned and analysed multi-client incident, resolution-time and uptime exports from `ServiceNow` using Excel and SQL to deliver monthly SLA reports and KPI dashboards.
- **Data Consolidation:** Consolidated multi-client operational data into standardised KPI reports, improving data quality and reporting reliability.

## Education & Certifications
- **M2 Intelligent Systems & Computer Vision (SIVO)** — Université Sorbonne Paris Nord, Institut Galilée *(2026 – 2027)*
- **M1 MSc Data Science & Analytics** — EPITA Paris *(3 semesters, 90 ECTS, 14.69/20 GPA, Top 20% | 2024 – 2026)*
- **B.S. in Computer Engineering** — COMSATS University Islamabad, Lahore Campus
- **Certifications:** Microsoft Certified: Azure Administrator Associate · DataCamp Associate Data Engineer in SQL · Microsoft Certified: Azure Fundamentals · Microsoft Certified: Azure AI Fundamentals
