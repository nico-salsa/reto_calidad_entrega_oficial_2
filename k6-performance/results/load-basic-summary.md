# k6 Summary - load-basic

Generated at: 2026-04-06T10:06:43.981Z

| Metric | Value |
| --- | --- |
| HTTP requests | 22 |
| Iterations | 14 |
| Checks rate | 100% |
| HTTP failed rate | 0% |
| Latency avg | 583.31 ms |
| Latency p90 | 935.51 ms |
| Latency p95 | 1031.33 ms |
| Latency max | 1044.75 ms |
| VUs max | 3 |

## Thresholds

- http_req_failed :: rate<0.01 => PASS
- checks :: rate>0.99 => PASS
- http_req_duration :: p(95)<3000 => PASS
