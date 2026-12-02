# Flow / Positioning Proxy Status

Generated at: `2026-12-02T10:57:05.510442+00:00`
Latest date: `2026-12-01`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `45.43`
- overall_flow_conflict_score: `26.71`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 44.95 | 26.71 | 55.82 | 41.49 | -0.7386 | 0.6446 | 0.655 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 46.6 | 26.71 | 56.36 | 41.49 | -0.4261 | 0.8001 | 0.8054 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 46.19 | 26.71 | 56.22 | 41.49 | -0.6126 | 0.8163 | 0.768 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 43.98 | 26.71 | 55.5 | 41.49 | -0.8893 | 0.6348 | 0.5316 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
