# Flow / Positioning Proxy Status

Generated at: `2026-12-18T10:04:17.276874+00:00`
Latest date: `2026-12-17`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `67.17`
- overall_flow_conflict_score: `30.78`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 70.07 | 30.78 | 92.82 | 42.14 | 0.525 | 1.1694 | 1.243 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 67.5 | 30.78 | 91.98 | 42.14 | 0.1501 | 1.2119 | 1.0752 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 68.16 | 30.78 | 92.2 | 42.14 | 0.2952 | 1.0106 | 1.1101 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 62.96 | 30.78 | 90.49 | 42.14 | 0.2706 | 0.9997 | 1.085 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
