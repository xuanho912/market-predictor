# Flow / Positioning Proxy Status

Generated at: `2026-12-24T01:51:29.915202+00:00`
Latest date: `2026-12-23`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `72.92`
- overall_flow_conflict_score: `21.92`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 73.53 | 21.92 | 100.0 | 37.79 | -0.7748 | 0.5787 | 0.7323 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 73.64 | 21.92 | 100.0 | 37.79 | -0.9182 | 0.7294 | 0.7442 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 72.49 | 21.92 | 100.0 | 37.79 | -1.5125 | 0.5463 | 0.6165 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 72.04 | 21.92 | 100.0 | 37.79 | -1.2472 | 0.4811 | 0.5407 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
