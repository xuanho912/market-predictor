# Flow / Positioning Proxy Status

Generated at: `2026-12-02T17:56:11.467385+00:00`
Latest date: `2026-12-02`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `52.48`
- overall_flow_conflict_score: `36.99`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 52.48 | 36.99 | 63.51 | 57.59 | -1.5816 | 0.2574 | 0.226 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 52.48 | 36.99 | 63.51 | 57.59 | -1.4201 | 0.3627 | 0.3246 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 52.48 | 36.99 | 63.51 | 57.59 | -1.7209 | 0.3455 | 0.3051 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 52.48 | 36.99 | 63.51 | 57.59 | -1.3612 | 0.3104 | 0.2341 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
