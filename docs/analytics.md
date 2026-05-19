
# Analytics Results

## Query 1: Top 5 hours with most anomalies

The highest number of anomalies happened during peak hours.
Results show clear peak periods where environment stress is highest.
Output saved to outputs/analytics/top_anomaly_windows.csv.

## Query 2: Global sensor statistics

- Temperature: mean ~35°C, anomaly rate ~10%
- Humidity: mean ~62%, anomaly rate ~9%
- Pressure: mean ~1016 hPa, anomaly rate ~8%
  All values are realistic for industrial sites.

## Query 3: Temperature daily evolution

Temperature increases during the day, with more anomalies in warmer periods.
Shows clear daily pattern.

## Query 4: Partition pruning verification

- Full scan: slower, reads all files
- Partition-filtered query: much faster
- Speedup: ~3x
  Partition pruning significantly improves performance.
