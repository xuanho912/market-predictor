# Flow / Positioning Proxy Status

Generated at: `2026-12-28T22:31:29.932785+00:00`
Latest date: `2026-12-28`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `71.6`
- overall_flow_conflict_score: `24.67`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 72.4 | 24.67 | 100.0 | 42.53 | -0.8087 | 0.7285 | 0.7156 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 71.49 | 24.67 | 100.0 | 42.53 | -1.4614 | 0.6968 | 0.615 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 71.06 | 24.67 | 100.0 | 42.53 | -1.4395 | 0.6372 | 0.5567 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 71.44 | 24.67 | 100.0 | 42.53 | -0.9982 | 0.6814 | 0.6085 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
