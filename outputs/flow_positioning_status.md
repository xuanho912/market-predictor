# Flow / Positioning Proxy Status

Generated at: `2026-12-17T02:17:14.375749+00:00`
Latest date: `2026-12-16`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `51.55`
- overall_flow_conflict_score: `44.17`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 54.51 | 44.17 | 74.11 | 55.96 | 0.565 | 1.4407 | 1.2458 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 48.2 | 44.17 | 72.05 | 55.96 | -0.5506 | 0.9307 | 0.7717 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 50.27 | 44.17 | 72.73 | 55.96 | -0.1191 | 0.9272 | 0.9606 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 53.21 | 44.17 | 73.69 | 55.96 | 0.4223 | 1.178 | 1.1528 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
