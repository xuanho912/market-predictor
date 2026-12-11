# Flow / Positioning Proxy Status

Generated at: `2026-12-11T20:07:56.365507+00:00`
Latest date: `2026-12-11`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `37.12`
- overall_flow_conflict_score: `67.82`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 37.25 | 67.82 | 55.38 | 89.18 | -0.625 | 0.8759 | 0.7251 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 36.8 | 67.82 | 55.23 | 89.18 | -0.7472 | 0.8179 | 0.6841 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 38.41 | 67.82 | 55.76 | 89.18 | -0.4783 | 0.8958 | 0.8309 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 36.04 | 67.82 | 54.98 | 89.18 | -1.0107 | 0.7288 | 0.6148 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
