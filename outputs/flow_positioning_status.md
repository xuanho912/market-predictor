# Flow / Positioning Proxy Status

Generated at: `2026-12-03T03:09:07.502807+00:00`
Latest date: `2026-12-02`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `50.62`
- overall_flow_conflict_score: `39.29`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 50.32 | 39.29 | 62.07 | 60.82 | -1.0054 | 0.6136 | 0.5389 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 50.72 | 39.29 | 62.2 | 60.82 | -0.8826 | 0.6734 | 0.6032 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 51.14 | 39.29 | 62.34 | 60.82 | -0.9662 | 0.7265 | 0.6417 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 50.32 | 39.29 | 62.07 | 60.82 | -1.0129 | 0.5917 | 0.4468 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
