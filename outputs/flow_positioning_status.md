# Flow / Positioning Proxy Status

Generated at: `2026-12-29T04:38:54.609313+00:00`
Latest date: `2026-12-28`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `71.77`
- overall_flow_conflict_score: `24.67`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 72.53 | 24.67 | 100.0 | 42.53 | -0.7698 | 0.7435 | 0.7303 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 71.68 | 24.67 | 100.0 | 42.53 | -1.3926 | 0.7204 | 0.6358 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 71.06 | 24.67 | 100.0 | 42.53 | -1.4358 | 0.6387 | 0.5581 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 71.8 | 24.67 | 100.0 | 42.53 | -0.9023 | 0.7265 | 0.6488 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
