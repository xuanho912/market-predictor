# Flow / Positioning Proxy Status

Generated at: `2026-12-10T08:56:29.558076+00:00`
Latest date: `2026-12-09`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `41.72`
- overall_flow_conflict_score: `39.95`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 40.46 | 39.95 | 54.86 | 56.97 | -0.4157 | 1.1633 | 0.8101 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 40.62 | 39.95 | 54.92 | 56.97 | -0.4169 | 1.0932 | 0.8248 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 43.57 | 39.95 | 55.88 | 56.97 | 0.1549 | 1.36 | 1.0661 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 42.21 | 39.95 | 55.44 | 56.97 | -0.074 | 1.5117 | 0.9695 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
