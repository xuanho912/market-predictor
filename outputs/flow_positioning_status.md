# Flow / Positioning Proxy Status

Generated at: `2026-12-31T01:59:31.164471+00:00`
Latest date: `2026-12-30`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `39.04`
- overall_flow_conflict_score: `35.16`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 40.46 | 35.16 | 53.06 | 50.36 | -0.9726 | 0.8483 | 0.6282 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 39.85 | 35.16 | 52.86 | 50.36 | -1.473 | 0.7886 | 0.5719 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 35.45 | 35.16 | 51.41 | 50.36 | -1.162 | 0.9193 | 0.6158 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 40.4 | 35.16 | 53.04 | 50.36 | -0.9465 | 0.9349 | 0.6223 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
