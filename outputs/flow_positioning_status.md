# Flow / Positioning Proxy Status

Generated at: `2026-12-08T14:55:48.910723+00:00`
Latest date: `2026-12-08`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `39.5`
- overall_flow_conflict_score: `49.06`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 39.5 | 49.06 | 54.63 | 75.23 | -1.8018 | 0.0818 | 0.0585 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 39.5 | 49.06 | 54.63 | 75.23 | -1.866 | 0.1137 | 0.091 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 39.5 | 49.06 | 54.63 | 75.23 | -2.0973 | 0.1266 | 0.0989 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 39.5 | 49.06 | 54.63 | 75.23 | -2.0473 | 0.1501 | 0.097 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
