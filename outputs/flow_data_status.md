# Flow / Positioning Proxy Status

Generated at: `2026-12-31T08:01:05.478145+00:00`
Latest date: `2026-12-30`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `41.62`
- overall_flow_conflict_score: `35.16`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 44.46 | 35.16 | 54.37 | 50.36 | -0.0436 | 1.4328 | 0.9923 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 41.28 | 35.16 | 53.33 | 50.36 | -0.9672 | 1.0648 | 0.7024 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 37.97 | 35.16 | 52.24 | 50.36 | -0.4603 | 1.4191 | 0.8457 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 42.77 | 35.16 | 53.81 | 50.36 | -0.4092 | 1.3861 | 0.8381 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
