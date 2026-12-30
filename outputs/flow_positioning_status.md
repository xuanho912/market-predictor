# Flow / Positioning Proxy Status

Generated at: `2026-12-30T02:12:34.245941+00:00`
Latest date: `2026-12-29`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `61.48`
- overall_flow_conflict_score: `22.94`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 64.85 | 22.94 | 83.25 | 39.56 | -0.7668 | 0.7446 | 0.7315 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 58.96 | 22.94 | 81.32 | 39.56 | -1.3808 | 0.7244 | 0.6393 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 58.16 | 22.94 | 81.06 | 39.56 | -1.4346 | 0.6392 | 0.5585 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 63.95 | 22.94 | 82.95 | 39.56 | -0.9023 | 0.7265 | 0.6488 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
