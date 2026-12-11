# Flow / Positioning Proxy Status

Generated at: `2026-12-11T10:29:08.418735+00:00`
Latest date: `2026-12-10`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `42.4`
- overall_flow_conflict_score: `72.14`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 42.07 | 72.14 | 55.07 | 99.67 | 0.3965 | 1.6463 | 1.2098 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 40.02 | 72.14 | 54.4 | 99.67 | 0.1344 | 1.3772 | 1.0697 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 43.52 | 72.14 | 55.54 | 99.67 | 0.7147 | 1.5202 | 1.2846 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 44.0 | 72.14 | 55.7 | 99.67 | 1.1246 | 2.0563 | 1.4818 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
