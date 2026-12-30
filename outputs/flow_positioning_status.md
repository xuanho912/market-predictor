# Flow / Positioning Proxy Status

Generated at: `2026-12-30T19:35:39.311619+00:00`
Latest date: `2026-12-30`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `35.03`
- overall_flow_conflict_score: `37.29`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 33.81 | 37.29 | 49.24 | 52.78 | -1.3767 | 0.6567 | 0.4548 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 33.81 | 37.29 | 49.24 | 52.78 | -1.8061 | 0.6272 | 0.4138 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 33.81 | 37.29 | 49.24 | 52.78 | -1.3857 | 0.8521 | 0.5078 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 38.69 | 37.29 | 50.84 | 52.78 | -1.3195 | 0.7227 | 0.437 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
