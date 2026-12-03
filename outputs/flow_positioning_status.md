# Flow / Positioning Proxy Status

Generated at: `2026-12-03T15:06:07.917474+00:00`
Latest date: `2026-12-03`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `43.92`
- overall_flow_conflict_score: `33.99`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 43.92 | 33.99 | 57.86 | 49.51 | -1.7225 | 0.1213 | 0.095 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 43.92 | 33.99 | 57.86 | 49.51 | -1.6947 | 0.1558 | 0.1292 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 43.92 | 33.99 | 57.86 | 49.51 | -1.8799 | 0.229 | 0.1819 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 43.92 | 33.99 | 57.86 | 49.51 | -1.4344 | 0.2122 | 0.1386 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
