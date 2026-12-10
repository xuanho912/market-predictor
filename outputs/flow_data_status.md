# Flow / Positioning Proxy Status

Generated at: `2026-12-10T15:26:19.716028+00:00`
Latest date: `2026-12-10`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `33.16`
- overall_flow_conflict_score: `64.06`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 33.16 | 64.06 | 50.53 | 87.7 | -1.5351 | 0.3018 | 0.2216 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 33.16 | 64.06 | 50.53 | 87.7 | -1.4775 | 0.3871 | 0.3003 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 33.16 | 64.06 | 50.53 | 87.7 | -1.7549 | 0.3595 | 0.3037 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 33.16 | 64.06 | 50.53 | 87.7 | -1.6236 | 0.4061 | 0.2923 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
