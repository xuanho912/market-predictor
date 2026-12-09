# Flow / Positioning Proxy Status

Generated at: `2026-12-09T17:23:27.715571+00:00`
Latest date: `2026-12-09`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `37.51`
- overall_flow_conflict_score: `41.34`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 37.51 | 41.34 | 53.48 | 60.6 | -1.4863 | 0.3425 | 0.2383 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 37.51 | 41.34 | 53.48 | 60.6 | -1.4906 | 0.3909 | 0.2945 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 37.51 | 41.34 | 53.48 | 60.6 | -1.6528 | 0.4148 | 0.3251 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 37.51 | 41.34 | 53.48 | 60.6 | -1.6056 | 0.4584 | 0.294 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
