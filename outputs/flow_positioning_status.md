# Flow / Positioning Proxy Status

Generated at: `2026-12-18T17:45:48.367240+00:00`
Latest date: `2026-12-18`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `72.28`
- overall_flow_conflict_score: `21.98`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 72.65 | 21.98 | 100.0 | 34.92 | -0.5871 | 0.6874 | 0.7295 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 71.45 | 21.98 | 100.0 | 34.92 | -0.8939 | 0.679 | 0.5964 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 71.89 | 21.98 | 100.0 | 34.92 | -0.9964 | 0.6062 | 0.6455 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 73.12 | 21.98 | 100.0 | 34.92 | -0.5206 | 0.7581 | 0.7824 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
