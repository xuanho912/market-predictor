# Flow / Positioning Proxy Status

Generated at: `2026-12-01T17:27:43.683733+00:00`
Latest date: `2026-12-01`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `40.04`
- overall_flow_conflict_score: `34.54`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 40.04 | 34.54 | 53.17 | 48.11 | -1.4863 | 0.2558 | 0.2599 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 40.04 | 34.54 | 53.17 | 48.11 | -1.2754 | 0.3784 | 0.3806 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 40.04 | 34.54 | 53.17 | 48.11 | -1.4827 | 0.4231 | 0.398 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 40.04 | 34.54 | 53.17 | 48.11 | -1.3697 | 0.2995 | 0.2508 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
