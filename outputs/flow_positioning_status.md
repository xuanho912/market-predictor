# Flow / Positioning Proxy Status

Generated at: `2026-12-12T10:41:16.609772+00:00`
Latest date: `2026-12-11`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `41.25`
- overall_flow_conflict_score: `63.9`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 40.5 | 63.9 | 56.13 | 84.29 | 0.0338 | 1.2503 | 1.035 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 40.04 | 63.9 | 55.98 | 84.29 | -0.0405 | 1.1946 | 0.9992 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 42.18 | 63.9 | 56.68 | 84.29 | 0.3448 | 1.221 | 1.1326 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 42.27 | 63.9 | 56.71 | 84.29 | 0.3099 | 1.3597 | 1.1471 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
