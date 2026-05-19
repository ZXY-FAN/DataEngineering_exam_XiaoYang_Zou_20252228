
# Kafka Fault Tolerance Test

## Before stopping a broker

Topic: sensor-events
Partitions: 3
Replication factor: 3
Leaders: kafka1, kafka2, kafka3
ISR: all 3 replicas in sync

Command:
docker exec kafka1 kafka-topics --bootstrap-server kafka1:29092 --describe --topic sensor-events

## Test: stop kafka2

docker stop kafka2

## After stopping kafka2

- Leader for partition 1 is automatically reassigned to kafka1.
- ISR now contains 2 replicas (still meets min.insync.replicas=2).
- Cluster continues working, no downtime.
- Producers and consumers are not affected.

## Conclusion

The 3-broker Kafka cluster is fault-tolerant. Losing one broker does not stop the system.
