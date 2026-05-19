
# XICS404 Big Data Exam – AeroSense IoT Platform

## 1. Overview

It covers: data generation → Kafka ingestion → Spark streaming processing → 3-zone data lake → analytics → REST API.

Technologies used:

- Kafka 3-broker KRaft cluster
- Spark Structured Streaming
- 3-layer data lake (raw / curated / consumption)
- Flask REST API
- Docker & Docker Compose

## 2. Architecture

Producer → Kafka → Spark Streaming → Data Lake → Spark SQL → Flask API

## 3. Step-by-Step Run Instructions

1. Start Kafka cluster
   docker compose up -d
2. Install dependencies
   pip install -r requirements.txt
3. Create topic
   docker exec kafka1 kafka-topics --bootstrap-server kafka1:29092 --create --topic sensor-events --partitions 3 --replication-factor 3
4. Run producer
   python src/producer.py --count 300 --rate 10 --source site-A-rack-12
5. Run Spark pipeline
   spark-submit --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.3 src/spark_pipeline.py
6. Run analytics
   python src/analytics.py
7. Start API
   python src/api/app.py
