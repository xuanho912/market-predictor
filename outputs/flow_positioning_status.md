# Flow / Positioning Proxy Status

Generated at: `2026-12-17T03:13:29.117732+00:00`
Latest date: `2026-12-16`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `50.29`
- overall_flow_conflict_score: `44.17`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 51.62 | 44.17 | 73.17 | 55.96 | 0.1492 | 1.0601 | 1.0572 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 49.47 | 44.17 | 72.46 | 55.96 | -0.2573 | 1.0263 | 0.8876 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 52.13 | 44.17 | 73.34 | 55.96 | 0.2569 | 1.0046 | 1.0843 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 47.95 | 44.17 | 71.97 | 55.96 | -0.6383 | 0.6846 | 0.7495 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
