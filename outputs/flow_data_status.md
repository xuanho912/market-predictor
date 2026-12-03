# Flow / Positioning Proxy Status

Generated at: `2026-12-03T21:10:44.215285+00:00`
Latest date: `2026-12-03`

## Summary

- flow_available: `True`
- flow_proxy_only: `True`
- true_flow_available: `False`
- average_flow_quality_score: `100.0`
- overall_flow_confirmation_score: `45.65`
- overall_flow_conflict_score: `32.19`

## Symbol Detail

| symbol | quality | confirmation | conflict | risk-on | risk-off | volume z | rel vol 5d | rel vol 20d | note |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| SPY | 100.0 | 45.39 | 32.19 | 60.55 | 46.92 | -0.9672 | 0.6663 | 0.5221 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| QQQ | 100.0 | 45.56 | 32.19 | 60.6 | 46.92 | -0.8663 | 0.7004 | 0.5817 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| IWM | 100.0 | 46.27 | 32.19 | 60.84 | 46.92 | -0.8653 | 0.8133 | 0.6462 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |
| DIA | 100.0 | 45.39 | 32.19 | 60.55 | 46.92 | -0.8328 | 0.7707 | 0.5036 | Proxy only: ETF volume, factor rotation, sector rotation, HYG/LQD, TLT and UUP. No true fund-flow or positioning feed. |

## Guardrail

- This is not true fund flow or true positioning.
- Do not use proxy flow as an execution input.
- Use it only to improve forecast scenario confirmation, conflict detection and confidence calibration.
