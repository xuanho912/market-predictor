# Flow / Positioning Proxy Status

Generated at: `2026-12-15T15:04:27.920591+00:00`
Latest date: `2026-12-15`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `36.83`
- overall_flow_conflict_score: `49.37`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 36.83 | 49.37 | 57.22 | 63.01 | -1.806 | 0.1287 | 0.1111 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 36.83 | 49.37 | 57.22 | 63.01 | -1.877 | 0.1348 | 0.1115 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 36.83 | 49.37 | 57.22 | 63.01 | -2.1945 | 0.119 | 0.1232 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 36.83 | 49.37 | 57.22 | 63.01 | -2.0311 | 0.1343 | 0.1314 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
