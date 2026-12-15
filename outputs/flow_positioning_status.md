# Flow / Positioning Proxy Status

Generated at: `2026-12-15T16:19:07.174981+00:00`
Latest date: `2026-12-15`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `38.89`
- overall_flow_conflict_score: `49.62`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 38.89 | 49.62 | 60.96 | 62.59 | -1.5105 | 0.3213 | 0.2773 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 38.89 | 49.62 | 60.96 | 62.59 | -1.5936 | 0.3271 | 0.2705 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 38.89 | 49.62 | 60.96 | 62.59 | -1.8065 | 0.3044 | 0.3151 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 38.89 | 49.62 | 60.96 | 62.59 | -1.736 | 0.2889 | 0.2828 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
