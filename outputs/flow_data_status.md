# Flow / Positioning Proxy Status

Generated at: `2026-12-16T14:53:57.675261+00:00`
Latest date: `2026-12-16`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `41.85`
- overall_flow_conflict_score: `51.24`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 41.85 | 51.24 | 66.35 | 62.93 | -1.82 | 0.1035 | 0.1031 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 41.85 | 51.24 | 66.35 | 62.93 | -1.8507 | 0.1255 | 0.1083 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 41.85 | 51.24 | 66.35 | 62.93 | -2.1704 | 0.1209 | 0.1304 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 41.85 | 51.24 | 66.35 | 62.93 | -1.922 | 0.1728 | 0.1891 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
