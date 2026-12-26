# Flow / Positioning Proxy Status

Generated at: `2026-12-26T02:42:43.069940+00:00`
Latest date: `2026-12-24`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `74.55`
- overall_flow_conflict_score: `23.75`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 74.55 | 23.75 | 100.0 | 40.95 | -1.3415 | 0.4592 | 0.5138 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 74.55 | 23.75 | 100.0 | 40.95 | -2.3674 | 0.389 | 0.3889 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 74.55 | 23.75 | 100.0 | 40.95 | -2.1568 | 0.3455 | 0.347 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 74.55 | 23.75 | 100.0 | 40.95 | -1.3079 | 0.4834 | 0.4818 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
