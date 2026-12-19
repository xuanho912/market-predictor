# Flow / Positioning Proxy Status

Generated at: `2026-12-19T00:53:07.417189+00:00`
Latest date: `2026-12-18`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `78.55`
- overall_flow_conflict_score: `22.45`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 79.18 | 22.45 | 100.0 | 35.84 | 1.3555 | 1.5139 | 1.609 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 76.64 | 22.45 | 100.0 | 35.84 | 0.3098 | 1.2695 | 1.1178 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 79.18 | 22.45 | 100.0 | 35.84 | 1.0394 | 1.271 | 1.3535 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 79.18 | 22.45 | 100.0 | 35.84 | 1.0474 | 1.3203 | 1.3633 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
