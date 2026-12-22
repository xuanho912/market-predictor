# Flow / Positioning Proxy Status

Generated at: `2026-12-22T03:52:56.285485+00:00`
Latest date: `2026-12-21`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `79.69`
- overall_flow_conflict_score: `21.11`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 79.57 | 21.11 | 100.0 | 36.4 | -0.4588 | 0.6732 | 0.7876 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 79.51 | 21.11 | 100.0 | 36.4 | -0.5498 | 0.8493 | 0.7813 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 80.25 | 21.11 | 100.0 | 36.4 | -0.3559 | 0.7776 | 0.8634 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 79.44 | 21.11 | 100.0 | 36.4 | -0.5581 | 0.7007 | 0.7729 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
