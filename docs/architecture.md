
# System Architecture

## Full Pipeline

1. Producer: Generates temperature, humidity, pressure sensors with 10% anomalies.
2. Kafka Cluster: 3 brokers, 3 partitions, replication factor 3.
3. Spark Structured Streaming:
   - Parses JSON
   - Cleans outliers
   - Detects anomalies
   - 5-minute window aggregation
   - 2-minute watermark
4. Data Lake:
   - Raw: original JSON
   - Curated: cleaned Parquet
   - Consumption: aggregated Parquet
5. Analytics: Spark SQL queries + partition pruning test.
6. Flask API: Exposes data to external applications.

## Data Flow

Sensor events → Kafka → Spark → Raw → Curated → Consumption → API / Analytics
