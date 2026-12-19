# Flow / Positioning Proxy Status

Generated at: `2026-12-19T09:40:18.856472+00:00`
Latest date: `2026-12-18`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `78.62`
- overall_flow_conflict_score: `22.45`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 79.18 | 22.45 | 100.0 | 35.84 | 1.4093 | 1.5398 | 1.6365 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 76.96 | 22.45 | 100.0 | 35.84 | 0.3685 | 1.2981 | 1.143 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 79.18 | 22.45 | 100.0 | 35.84 | 1.0545 | 1.2763 | 1.3591 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 79.18 | 22.45 | 100.0 | 35.84 | 1.3341 | 1.4334 | 1.48 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
