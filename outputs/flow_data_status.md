# Flow / Positioning Proxy Status

Generated at: `2026-12-15T23:51:20.253941+00:00`
Latest date: `2026-12-15`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `42.19`
- overall_flow_conflict_score: `53.32`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 45.44 | 53.32 | 60.49 | 67.34 | 0.528 | 1.4212 | 1.2289 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 39.1 | 53.32 | 58.41 | 67.34 | -0.6107 | 0.8986 | 0.745 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 41.39 | 53.32 | 59.16 | 67.34 | -0.1389 | 0.9206 | 0.9538 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 42.84 | 53.32 | 59.64 | 67.34 | 0.167 | 1.0793 | 1.0562 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
