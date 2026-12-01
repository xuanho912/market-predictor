# Flow / Positioning Proxy Status

Generated at: `2026-12-01T21:59:14.744313+00:00`
Latest date: `2026-12-01`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `45.12`
- overall_flow_conflict_score: `26.71`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 44.55 | 26.71 | 55.68 | 41.49 | -0.8119 | 0.6087 | 0.6184 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 46.25 | 26.71 | 56.24 | 41.49 | -0.493 | 0.7684 | 0.7735 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 45.72 | 26.71 | 56.07 | 41.49 | -0.7201 | 0.7706 | 0.725 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 43.98 | 26.71 | 55.5 | 41.49 | -0.9743 | 0.5776 | 0.4837 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
