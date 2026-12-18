# Flow / Positioning Proxy Status

Generated at: `2026-12-18T00:59:35.967170+00:00`
Latest date: `2026-12-17`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `66.72`
- overall_flow_conflict_score: `30.78`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 69.8 | 30.78 | 92.73 | 42.14 | 0.4858 | 1.1526 | 1.2252 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 67.1 | 30.78 | 91.85 | 42.14 | 0.0919 | 1.1832 | 1.0498 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 67.81 | 30.78 | 92.08 | 42.14 | 0.2343 | 0.9914 | 1.089 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 62.18 | 30.78 | 90.24 | 42.14 | 0.1441 | 0.9555 | 1.037 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
