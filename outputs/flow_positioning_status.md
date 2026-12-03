# Flow / Positioning Proxy Status

Generated at: `2026-12-03T21:53:39.038671+00:00`
Latest date: `2026-12-03`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `45.77`
- overall_flow_conflict_score: `32.25`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 45.39 | 32.25 | 60.54 | 46.98 | -0.9075 | 0.7058 | 0.553 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 45.89 | 32.25 | 60.7 | 46.98 | -0.8057 | 0.7369 | 0.612 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 46.41 | 32.25 | 60.88 | 46.98 | -0.8323 | 0.8303 | 0.6597 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 45.39 | 32.25 | 60.54 | 46.98 | -0.7734 | 0.8228 | 0.5377 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
