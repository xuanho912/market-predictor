# Flow / Positioning Proxy Status

Generated at: `2026-12-15T20:23:09.663227+00:00`
Latest date: `2026-12-15`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `38.45`
- overall_flow_conflict_score: `52.31`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 39.12 | 52.31 | 58.14 | 65.87 | -0.5102 | 0.8844 | 0.7648 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 37.07 | 52.31 | 57.47 | 65.87 | -0.9791 | 0.6965 | 0.5774 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 38.63 | 52.31 | 57.98 | 65.87 | -0.8017 | 0.6946 | 0.7196 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 38.97 | 52.31 | 58.09 | 65.87 | -0.64 | 0.7669 | 0.7505 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
