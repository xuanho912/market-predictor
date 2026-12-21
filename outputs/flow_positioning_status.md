# Flow / Positioning Proxy Status

Generated at: `2026-12-21T21:07:12.609104+00:00`
Latest date: `2026-12-21`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `78.57`
- overall_flow_conflict_score: `21.12`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 77.7 | 21.12 | 100.0 | 36.42 | -1.1161 | 0.4947 | 0.5786 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 78.99 | 21.12 | 100.0 | 36.42 | -0.7726 | 0.7851 | 0.7215 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 79.93 | 21.12 | 100.0 | 36.42 | -0.524 | 0.7438 | 0.8258 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 77.66 | 21.12 | 100.0 | 36.42 | -1.1282 | 0.5204 | 0.5741 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
