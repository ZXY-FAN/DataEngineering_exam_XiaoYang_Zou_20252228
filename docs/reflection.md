
# Reflection Questions

## 1. Pipeline crashes after raw but before curated

Impact: Data is present in raw zone but missing in curated and consumption.
This causes inconsistency and incomplete analytics.

Solution: Use separate checkpoints for each sink and idempotent writes.
Spark can recover from the checkpoint and reprocess only missing data.

## 2. Scaling to 50,000 messages per second

First bottleneck: Kafka topic partition count (only 3).
Each partition can handle roughly 10k–20k messages/s.

Fix: Increase partitions to 6–9.
Also optimize producer batching and increase Kafka resources.

## 3. Kafka vs Parquet data lake

Kafka: Good for real-time, high throughput, short-term history.
Parquet: Good for cost-efficient storage, fast analytics, long-term history.

Use Kafka for real-time ingestion.
Use Parquet for batch analytics and archiving.

## 4. Sensor broken for 2 hours

The architecture detects constant anomalies.
We can add a “sensor_fault” flag and isolate those data by partitioning or filtering.
Data is kept but excluded from normal reports.

## 5. Adding a new CO2 sensor

Files to modify:

1. producer.py – add CO2 range and unit
2. spark_pipeline.py – add validation and anomaly rule
3. app.py – add CO2 to valid sensor list
   No major architecture changes needed.
