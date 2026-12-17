# Flow / Positioning Proxy Status

Generated at: `2026-12-17T17:57:29.615412+00:00`
Latest date: `2026-12-17`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `59.36`
- overall_flow_conflict_score: `30.05`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 60.94 | 30.05 | 88.11 | 41.29 | -0.877 | 0.5738 | 0.6097 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 60.46 | 30.05 | 87.95 | 41.29 | -1.1333 | 0.5609 | 0.4971 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 60.46 | 30.05 | 87.95 | 41.29 | -1.235 | 0.5146 | 0.5651 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 55.58 | 30.05 | 86.35 | 41.29 | -1.3177 | 0.4234 | 0.4595 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
