# Flow / Positioning Proxy Status

Generated at: `2026-12-19T01:51:58.366283+00:00`
Latest date: `2026-12-18`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `76.82`
- overall_flow_conflict_score: `22.45`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 78.24 | 22.45 | 100.0 | 35.84 | 0.5478 | 1.1791 | 1.2534 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 76.17 | 22.45 | 100.0 | 35.84 | 0.1812 | 1.2272 | 1.0888 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 76.55 | 22.45 | 100.0 | 35.84 | 0.2965 | 1.011 | 1.1106 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 76.32 | 22.45 | 100.0 | 35.84 | 0.2787 | 1.0026 | 1.0881 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
