# Flow / Positioning Proxy Status

Generated at: `2026-12-11T16:29:15.672983+00:00`
Latest date: `2026-12-11`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `36.14`
- overall_flow_conflict_score: `67.86`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 36.14 | 67.86 | 55.97 | 88.68 | -1.4031 | 0.3976 | 0.3288 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 36.14 | 67.86 | 55.97 | 88.68 | -1.3467 | 0.4738 | 0.3952 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 36.14 | 67.86 | 55.97 | 88.68 | -1.5679 | 0.4248 | 0.3937 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 36.14 | 67.86 | 55.97 | 88.68 | -1.6404 | 0.3874 | 0.3266 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
