# Flow / Positioning Proxy Status

Generated at: `2026-12-24T18:46:58.461438+00:00`
Latest date: `2026-12-24`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `74.53`
- overall_flow_conflict_score: `23.75`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 74.53 | 23.75 | 100.0 | 40.95 | -1.5785 | 0.3749 | 0.4194 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 74.53 | 23.75 | 100.0 | 40.95 | -2.4167 | 0.3704 | 0.3698 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 74.53 | 23.75 | 100.0 | 40.95 | -2.1857 | 0.3342 | 0.3356 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 74.53 | 23.75 | 100.0 | 40.95 | -1.3979 | 0.4465 | 0.4451 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
