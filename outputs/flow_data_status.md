# Flow / Positioning Proxy Status

Generated at: `2026-12-25T01:45:18.436961+00:00`
Latest date: `2026-12-24`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `74.93`
- overall_flow_conflict_score: `23.75`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 74.94 | 23.75 | 100.0 | 40.95 | -1.1482 | 0.5088 | 0.6098 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 75.11 | 23.75 | 100.0 | 40.95 | -1.3816 | 0.5993 | 0.6292 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 75.13 | 23.75 | 100.0 | 40.95 | -1.3627 | 0.5832 | 0.6309 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 74.55 | 23.75 | 100.0 | 40.95 | -1.2816 | 0.4917 | 0.5026 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
