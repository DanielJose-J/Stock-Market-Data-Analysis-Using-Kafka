# 📈 Real-Time Stock Market Data Engineering with Apache Kafka & AWS

## Project Overview
This project demonstrates an **end-to-end real-time data engineering pipeline** for simulating, capturing, and analyzing **stock market data**. Using **Apache Kafka** for streaming and **AWS services** for storage and analytics, the project shows how to build scalable, cloud-based data pipelines for real-time applications.

---

## Architecture
1. **EC2 Instance** – Hosts Kafka and Zookeeper.
2. **Kafka Server** – Handles topics, producers, and consumers for real-time streaming.
3. **S3 Buckets** – Store raw and processed streaming data.
4. **Glue Crawler & Data Catalog** – Automatically discover schema and manage metadata.
5. **Amazon Athena** – Query and analyze streaming data.

---

## Technologies Used
- **Programming Language:** Python  
- **Streaming Platform:** Apache Kafka  
- **Cloud Platform:** AWS  
  - EC2  
  - S3 (Simple Storage Service)  
  - Glue Crawler & Glue Data Catalog  
  - Athena  
- **AWS CLI** – For managing data transfer between local environment and AWS.

---

## Features
- Real-time stock market data simulation with Python  
- Kafka producers and consumers for streaming data  
- Cloud-based storage in AWS S3  
- Schema discovery and metadata management with AWS Glue  
- Serverless analytics using Amazon Athena  

---

## Getting Started

### Prerequisites
- Python 3.x  
- Apache Kafka & Zookeeper installed on EC2  
- AWS account with access to S3, Glue, and Athena  
- AWS CLI configured with credentials

### Steps
1. Launch an **EC2 instance** and install **Kafka & Zookeeper**.  
2. Configure Kafka server with public IP and create topics.  
3. Develop **Python producers and consumers** to simulate and stream stock market data.  
4. Ingest data into **AWS S3** and manage transfers using **AWS CLI**.  
5. Set up **AWS Glue Crawler** and **Glue Data Catalog** for schema discovery and metadata management.  
6. Query ingested data with **Amazon Athena** and store results in an output S3 bucket.

---

## Learning Outcomes
- Hands-on experience with **real-time data pipelines**  
- Building **cloud-native data lake architectures**  
- Performing **serverless analytics** on streaming data  
- Integrating **Kafka with AWS services**  

---

## Author
**Jose Daniel Gumpula**  

---
