# Flow / Positioning Proxy Status

Generated at: `2026-12-02T22:48:20.558147+00:00`
Latest date: `2026-12-02`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `50.55`
- overall_flow_conflict_score: `39.29`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 50.32 | 39.29 | 62.07 | 60.82 | -1.0233 | 0.6032 | 0.5297 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 50.44 | 39.29 | 62.11 | 60.82 | -0.9334 | 0.6453 | 0.578 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 51.13 | 39.29 | 62.33 | 60.82 | -0.9681 | 0.7256 | 0.6409 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 50.32 | 39.29 | 62.07 | 60.82 | -1.0141 | 0.5908 | 0.4461 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
