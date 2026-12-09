# Flow / Positioning Proxy Status

Generated at: `2026-12-09T06:05:19.483123+00:00`
Latest date: `2026-12-08`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `38.12`
- overall_flow_conflict_score: `50.48`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 37.48 | 50.48 | 53.21 | 75.78 | -0.8738 | 0.8105 | 0.5796 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 37.64 | 50.48 | 53.27 | 75.78 | -0.9007 | 0.7429 | 0.595 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 39.78 | 50.48 | 53.97 | 75.78 | -0.5385 | 1.0098 | 0.7897 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 37.58 | 50.48 | 53.25 | 75.78 | -1.0206 | 0.9111 | 0.5887 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
