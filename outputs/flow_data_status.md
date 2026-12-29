# Flow / Positioning Proxy Status

Generated at: `2026-12-29T20:01:33.067495+00:00`
Latest date: `2026-12-29`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `60.08`
- overall_flow_conflict_score: `23.03`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 62.52 | 23.03 | 81.86 | 39.7 | -1.5529 | 0.5213 | 0.386 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 57.64 | 23.03 | 80.26 | 39.7 | -2.0541 | 0.5057 | 0.3668 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 57.64 | 23.03 | 80.26 | 39.7 | -1.7679 | 0.5704 | 0.3821 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 62.52 | 23.03 | 81.86 | 39.7 | -1.5573 | 0.5158 | 0.3433 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
