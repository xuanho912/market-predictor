# Flow / Positioning Proxy Status

Generated at: `2026-12-08T23:36:15.853439+00:00`
Latest date: `2026-12-08`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `38.03`
- overall_flow_conflict_score: `50.48`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 37.39 | 50.48 | 53.19 | 75.78 | -0.8888 | 0.7998 | 0.572 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 37.58 | 50.48 | 53.25 | 75.78 | -0.9136 | 0.7353 | 0.5889 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 39.73 | 50.48 | 53.95 | 75.78 | -0.55 | 1.0042 | 0.7853 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 37.42 | 50.48 | 53.19 | 75.78 | -1.0547 | 0.8888 | 0.5743 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
