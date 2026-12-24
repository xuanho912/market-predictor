# Flow / Positioning Proxy Status

Generated at: `2026-12-24T03:00:02.434213+00:00`
Latest date: `2026-12-23`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `72.41`
- overall_flow_conflict_score: `21.92`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 72.42 | 21.92 | 100.0 | 37.79 | -1.1534 | 0.5073 | 0.608 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 72.55 | 21.92 | 100.0 | 37.79 | -1.4041 | 0.5931 | 0.6226 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 72.62 | 21.92 | 100.0 | 37.79 | -1.3642 | 0.5828 | 0.6305 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 72.04 | 21.92 | 100.0 | 37.79 | -1.2816 | 0.4917 | 0.5026 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
