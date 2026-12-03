# Flow / Positioning Proxy Status

Generated at: `2026-12-03T22:06:21.320588+00:00`
Latest date: `2026-12-03`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `45.8`
- overall_flow_conflict_score: `32.25`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 45.39 | 32.25 | 60.54 | 46.98 | -0.8945 | 0.7144 | 0.5598 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 45.95 | 32.25 | 60.72 | 46.98 | -0.7946 | 0.7435 | 0.6175 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 46.46 | 32.25 | 60.89 | 46.98 | -0.8213 | 0.836 | 0.6642 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 45.39 | 32.25 | 60.54 | 46.98 | -0.7713 | 0.8246 | 0.5389 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
