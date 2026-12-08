# Flow / Positioning Proxy Status

Generated at: `2026-12-08T07:56:51.426486+00:00`
Latest date: `2026-12-07`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `49.76`
- overall_flow_conflict_score: `31.24`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 49.56 | 31.24 | 63.67 | 49.62 | -0.6841 | 0.8775 | 0.6766 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 49.76 | 31.24 | 63.74 | 49.62 | -0.6822 | 0.85 | 0.6948 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 50.45 | 31.24 | 63.97 | 49.62 | -0.6542 | 0.9577 | 0.7576 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 49.25 | 31.24 | 63.57 | 49.62 | -0.8943 | 1.0409 | 0.6485 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
