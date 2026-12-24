# Flow / Positioning Proxy Status

Generated at: `2026-12-24T00:34:18.490080+00:00`
Latest date: `2026-12-23`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `72.37`
- overall_flow_conflict_score: `21.92`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 72.37 | 21.92 | 100.0 | 37.79 | -1.1689 | 0.5027 | 0.6025 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 72.49 | 21.92 | 100.0 | 37.79 | -1.4264 | 0.5869 | 0.6161 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 72.58 | 21.92 | 100.0 | 37.79 | -1.3794 | 0.5787 | 0.6261 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 72.04 | 21.92 | 100.0 | 37.79 | -1.3702 | 0.4561 | 0.4662 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
