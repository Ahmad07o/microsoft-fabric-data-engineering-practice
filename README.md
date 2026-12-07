# Microsoft Fabric – Data Engineering Practice

This repository documents my hands-on learning journey with **Microsoft Fabric**, focusing on data ingestion, transformation, storage, and pipeline orchestration.

The objective of this project is to gain practical experience in building data engineering workflows using Microsoft Fabric and Azure services.

## Tech Stack

- Microsoft Fabric
- Microsoft Fabric Data Factory
- Data Pipelines
- Dataflow Gen2
- OneLake
- Lakehouse
- Azure Data Lake Storage (ADLS)
- Delta Lake
- Apache Parquet
- Git & GitHub

## Project Overview

I have implemented three individual data engineering workflows and created a parent pipeline to orchestrate all three.

### 1. GitHub to Microsoft Fabric Lakehouse

**Objective:** Ingest files from GitHub into a Microsoft Fabric Lakehouse.

**Activities implemented:**
- Lookup Activity
- ForEach Activity
- Copy Data Activity

**Key learnings:**
- Retrieving file information using Lookup Activity.
- Iterating through multiple files using ForEach.
- Automating data ingestion using Copy Activity.
- Configuring source and destination connections.

**Screenshots:**

![GitHub Ingestion Pipeline](01-GitHub-to-Lakehouse/pipeline-overview.png)

### 2. Azure Data Lake Storage to Microsoft Fabric Lakehouse

**Objective:** Practise ingesting data from Azure Data Lake Storage into Microsoft Fabric.

**Key learnings:**
- Connecting Azure storage with Microsoft Fabric.
- Understanding cloud storage integration.
- Configuring data source and Lakehouse destination.
- Understanding the data ingestion process from ADLS.

**Screenshots:**

![ADLS Ingestion Pipeline](02-ADLS-to-Lakehouse/pipeline-overview.png)

### 3. Data Transformation Using Dataflow Gen2

**Objective:** Transform source files and load the processed data into Microsoft Fabric Lakehouse tables.

**Key learnings:**
- Working with Power Query in Dataflow Gen2.
- Performing data cleaning and transformations.
- Loading transformed data into Lakehouse tables.
- Understanding Delta Lake and Parquet storage formats.

**Screenshots:**

![Dataflow Gen2 Overview](03-Dataflow-Gen2-Transformations/dataflow-overview.png)

### 4. Parent Pipeline Orchestration

**Objective:** Orchestrate the three individual pipelines through one parent pipeline.

**Key learnings:**
- Understanding pipeline dependencies.
- Executing multiple workflows through a parent pipeline.
- Centralizing pipeline orchestration.
- Understanding how independent data engineering processes work together.

**Screenshots:**

![Parent Pipeline](04-Parent-Pipeline-Orchestration/parent-pipeline.png)

## Architecture

The project consists of the following workflows:

```text
GitHub Files
     |
     v
GitHub Ingestion Pipeline
     |
     v
Microsoft Fabric Lakehouse


Azure Data Lake Storage
     |
     v
ADLS Ingestion Pipeline
     |
     v
Microsoft Fabric Lakehouse


Source Files
     |
     v
Dataflow Gen2
     |
     v
Data Transformation
     |
     v
Lakehouse Delta Tables


All Three Pipelines
     |
     v
Parent Pipeline
     |
     v
Workflow Orchestration
```

## Microsoft Fabric Concepts Studied

- OneLake and Lakehouse architecture
- Data Factory and Data Pipelines
- Data Ingestion and Transformation
- Dataflow Gen2
- Delta Lake and Parquet
- Data Lineage
- Pipeline Orchestration
- Lakehouse Tables and Files

## Learning Outcome

Through this project, I gained hands-on exposure to:

- Building data ingestion pipelines.
- Integrating GitHub and Azure Data Lake Storage as data sources.
- Transforming data using Dataflow Gen2.
- Loading data into Lakehouse tables.
- Understanding Delta Lake storage.
- Orchestrating multiple pipelines using a parent pipeline.

## Project Status

**Ongoing Learning Project**

I will continue expanding this repository as I learn and implement more Microsoft Fabric and Data Engineering concepts.

