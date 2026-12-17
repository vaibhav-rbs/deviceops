# Capacity baseline — 01-AC02
All numbers are planning estimates, not measurements or cost quotes. Decimal units (1 MB = 1,000,000 bytes), 86,400 seconds/day, 30-day month, 365-day year. Baseline 5,000 devices; stretch 20,000.

## Connectivity
| Metric | 5,000 | 20,000 |
|---|---:|---:|
| Heartbeats at 30 s interval, per second | 166.67 | 666.67 |
| Heartbeats/day | 14.4 million | 57.6 million |
| Hypothetical raw history at 200 B/event, GB/day | 2.88 | 11.52 |
| Hypothetical 30-day raw history, GB | 86.4 | 345.6 |
| Reconnects/s if all retry uniformly in 60 s | 83.33 | 333.33 |
| Reconnects/s if all retry uniformly in 5 s | 1,000 | 4,000 |
Formula: devices / interval; daily events = rate × 86,400. Raw history excludes indexes, protocol overhead, replication and WAL; not a storage requirement. Retain observed transitions rather than every heartbeat. Presence may be unknown after observation loss. TLS/authentication and connection churn require measurement. Proposed capped exponential backoff with jitter, then degraded randomized 4–6 minute retries (mean 300 s: 16.67/66.67 attempts/s); timings illustrative, permanent auth errors handled separately.

## Diagnostics and artifacts
100 engineer requests/day = 0.001157/s average; bursts dominate. Assume one successful artifact per request, no compression, retries or version overhead; 90-day retention illustrative.
| Artifact size | Daily | 30 days | 90 days |
|---|---:|---:|---:|
| 1 MB | 0.1 GB | 3 GB | 9 GB |
| 50 MB | 5 GB | 150 GB | 450 GB |
| 100 MB | 10 GB | 300 GB | 900 GB |
At 10 Mbps/device = 1.25 MB/s, 50 MB takes 40 s, 100 MB 80 s ignoring overhead. 20 concurrent uploads require 200 Mbps aggregate device throughput; proxying through backend would also require comparable outbound throughput. Direct S3 avoids that backend byte path.
Illustrative worker sensitivity: 100 simultaneous artifacts × 30 s validation / 300 s drain target = 10 concurrent workers at ideal utilization. 30 s is not measured validation time; benchmark actual format, download and checksum cost before sizing. Average arrival is not peak; queue lag, retries, S3 and DB limits matter.

## Telemetry and automated workflow sensitivity
Proposed planning scenario (not approved operational policy): one event/device/5 s containing three measurements, 300 B encoded event, 24 h Kinesis retention, 30 days historical retention. At 5,000 devices: 1,000 events/s, 3,000 measurements/s, 0.3 MB/s, 86.4M events/day, 25.92 GB/day raw, 2.592B events/30 days and 777.6 GB raw. At 20,000: 4,000 events/s, 12,000 measurements/s, 1.2 MB/s, 345.6M events/day, 103.68 GB/day, 10.368B events/30 days and 3,110.4 GB raw. Retained stream raw volume at 24 h equals one day; storage engine compression/indexes and replication unknown. Measurement count is not necessarily row count. Independent consumers add read throughput; partition by device identity candidate, test hot keys, replay lag and quotas in 17.
Illustrative condition sensitivity: 1% of 5,000 devices qualify once/day = 50 candidate requests/day; 10% = 500/day. Combined with 100 engineer requests gives 150 or 600/day before authorization, dedup and active-job rejection. If all accepted and each yields 50 MB, 90-day artifact volume becomes 675 GB or 2,700 GB. Not a forecast; rule windows, cooldown, rate limits and retention to be chosen in 17/18. Test burst of simultaneous qualifying devices, not just averages.

## Validation plan
P95 <300 ms business API and 99.9% availability are targets only. Measure API latency under documented concurrency, MQTT reconnect/queue pressure, worker duration and drain, Kinesis lag/partition throughput and time-series query/ingestion. Validate AWS quotas, regional availability and pricing before approved provisioning. No cost estimate or performance achievement claimed.
