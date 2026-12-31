# Flow / Positioning Proxy Status

Generated at: `2026-12-31T19:53:32.617742+00:00`
Latest date: `2026-12-31`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `35.62`
- overall_flow_conflict_score: `38.07`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 35.04 | 38.07 | 52.58 | 53.26 | -1.1955 | 0.7759 | 0.5565 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 35.32 | 38.07 | 52.67 | 53.26 | -1.296 | 0.9291 | 0.5919 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 37.08 | 38.07 | 53.25 | 53.26 | -0.7526 | 1.1974 | 0.7518 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 35.04 | 38.07 | 52.58 | 53.26 | -1.3373 | 0.6854 | 0.442 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
