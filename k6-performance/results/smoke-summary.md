# k6 Summary - smoke

Generated at: 2026-04-06T10:06:16.594Z

| Metric | Value |
| --- | --- |
| HTTP requests | 6 |
| Iterations | 2 |
| Checks rate | 100% |
| HTTP failed rate | 0% |
| Latency avg | 442.87 ms |
| Latency p90 | 727.61 ms |
| Latency p95 | 815.28 ms |
| Latency max | 902.95 ms |
| VUs max | 1 |

## Thresholds

- checks :: rate>0.99 => PASS
- http_req_duration :: p(95)<2500 => PASS
- http_req_failed :: rate<0.01 => PASS
