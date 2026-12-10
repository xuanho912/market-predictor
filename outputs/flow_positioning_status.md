# Flow / Positioning Proxy Status

Generated at: `2026-12-10T18:57:48.230135+00:00`
Latest date: `2026-12-10`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `36.16`
- overall_flow_conflict_score: `70.72`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 35.09 | 70.72 | 52.59 | 97.43 | -0.7338 | 0.8933 | 0.6559 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 35.26 | 70.72 | 52.65 | 97.43 | -0.7376 | 0.8653 | 0.6713 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 36.92 | 70.72 | 53.19 | 97.43 | -0.5175 | 0.9732 | 0.8221 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 37.37 | 70.72 | 53.34 | 97.43 | -0.3495 | 1.1996 | 0.8635 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
