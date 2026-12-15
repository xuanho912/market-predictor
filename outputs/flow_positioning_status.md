# Flow / Positioning Proxy Status

Generated at: `2026-12-15T10:06:56.631467+00:00`
Latest date: `2026-12-14`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `39.23`
- overall_flow_conflict_score: `64.24`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 38.35 | 64.24 | 55.36 | 83.09 | -0.3773 | 1.0166 | 0.8489 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 36.56 | 64.24 | 54.78 | 83.09 | -0.7538 | 0.8271 | 0.6855 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 42.71 | 64.24 | 56.79 | 83.09 | 0.4296 | 1.1988 | 1.1692 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 39.29 | 64.24 | 55.67 | 83.09 | -0.2066 | 1.0044 | 0.9338 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
