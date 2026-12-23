# Flow / Positioning Proxy Status

Generated at: `2026-12-23T19:03:13.467637+00:00`
Latest date: `2026-12-23`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `72.27`
- overall_flow_conflict_score: `20.29`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 72.27 | 20.29 | 97.63 | 34.98 | -2.0033 | 0.2241 | 0.2836 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 72.27 | 20.29 | 97.63 | 34.98 | -2.1964 | 0.3604 | 0.3677 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 72.27 | 20.29 | 97.63 | 34.98 | -2.3799 | 0.2937 | 0.3314 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 72.27 | 20.29 | 97.63 | 34.98 | -1.8559 | 0.2554 | 0.2871 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
