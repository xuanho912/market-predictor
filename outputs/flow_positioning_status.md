# Flow / Positioning Proxy Status

Generated at: `2026-12-01T09:28:00.391094+00:00`
Latest date: `2026-11-30`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `52.93`
- overall_flow_conflict_score: `52.12`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 54.65 | 52.12 | 64.18 | 80.42 | -0.1494 | 0.7165 | 0.9194 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 53.21 | 52.12 | 63.7 | 80.42 | -0.4246 | 0.6332 | 0.7881 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 53.07 | 52.12 | 63.66 | 80.42 | -0.6037 | 0.6501 | 0.7754 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 50.78 | 52.12 | 62.91 | 80.42 | -0.9781 | 0.5019 | 0.4935 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
