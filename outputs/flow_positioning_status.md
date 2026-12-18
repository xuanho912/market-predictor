# Flow / Positioning Proxy Status

Generated at: `2026-12-18T01:56:49.994685+00:00`
Latest date: `2026-12-17`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `64.78`
- overall_flow_conflict_score: `30.78`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 67.34 | 30.78 | 91.92 | 42.14 | 0.1549 | 1.0626 | 1.0598 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 65.21 | 30.78 | 91.23 | 42.14 | -0.2437 | 1.0332 | 0.8936 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 67.82 | 30.78 | 92.08 | 42.14 | 0.2595 | 1.0054 | 1.0852 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 58.75 | 30.78 | 89.11 | 42.14 | -0.6383 | 0.6846 | 0.7495 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
