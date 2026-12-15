# Flow / Positioning Proxy Status

Generated at: `2026-12-15T16:42:52.092704+00:00`
Latest date: `2026-12-15`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `38.03`
- overall_flow_conflict_score: `50.58`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 38.03 | 50.58 | 59.39 | 63.77 | -1.4243 | 0.3745 | 0.3232 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 38.03 | 50.58 | 59.39 | 63.77 | -1.545 | 0.3584 | 0.2964 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 38.03 | 50.58 | 59.39 | 63.77 | -1.7137 | 0.3449 | 0.3571 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 38.03 | 50.58 | 59.39 | 63.77 | -1.6844 | 0.3144 | 0.3077 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
