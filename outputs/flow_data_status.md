# Flow / Positioning Proxy Status

Generated at: `2026-12-02T17:02:44.195690+00:00`
Latest date: `2026-12-02`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `52.61`
- overall_flow_conflict_score: `39.3`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 52.61 | 39.3 | 63.76 | 61.18 | -1.6363 | 0.2209 | 0.1939 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 52.61 | 39.3 | 63.76 | 61.18 | -1.5136 | 0.3047 | 0.2727 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 52.61 | 39.3 | 63.76 | 61.18 | -1.8114 | 0.2943 | 0.26 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 52.61 | 39.3 | 63.76 | 61.18 | -1.3939 | 0.2828 | 0.2134 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
