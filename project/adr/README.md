# Architecture decisions and open choices

ADR-001–004 are learner-approved design decisions, not implementation evidence. Reviewed at `e99b78511fa23bc80b0b0960b23799b5bb77799348dd14c13b023423289eb840` against master v1.1 and Chapter 01 requirements.

| Open choice | Resolution chapter |
|---|---|
| Registry API and persistence contracts | 02–03 |
| MQTT topic/QoS/session, presence and reconnect policy; AWS quotas, region and costs | 04, 09, 16 |
| Detailed diagnostic state matrix, expiry defaults/maxima, cancellation and timeout policy | 06, 09 |
| Event fan-out and exact S3 notification topology | 07, 10 |
| Worker lease duration, fencing and retry limits | 10–11 |
| Engineer identity provider, tenant model and authorization implementation | 12 |
| Deployment topology and budget | 14 |
| Telemetry rate, payload, retention, partitioning, rule windows/cooldown and automated workflow limits | 17–18 |
| Timestream for InfluxDB availability, suitability and pricing | 18; approved scope amendment if unsuitable |

No deferred choice waives a mandatory gate. No cloud provisioning without explicit spending approval.
