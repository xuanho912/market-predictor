# Flow / Positioning Proxy Status

Generated at: `2026-12-02T16:17:40.591915+00:00`
Latest date: `2026-12-02`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `52.3`
- overall_flow_conflict_score: `37.42`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 52.3 | 37.42 | 63.12 | 58.95 | -1.6951 | 0.1809 | 0.1588 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 52.3 | 37.42 | 63.12 | 58.95 | -1.5787 | 0.2635 | 0.2359 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 52.3 | 37.42 | 63.12 | 58.95 | -1.9266 | 0.2268 | 0.2003 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 52.3 | 37.42 | 63.12 | 58.95 | -1.4261 | 0.2555 | 0.1928 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
