# FRED Data Status

Generated at: `2026-12-18T02:20:55.418220Z`

## Provider

- FRED_API_KEY present: `True`
- provider available: `True`
- fallback used: `False`
- rate limited: `False`
- successful series: `DGS3MO, HY_OAS, DGS2, IG_OAS, BAA_SPREAD, DGS10, DFII10, FINANCIAL_STRESS, RECESSION`
- failed series: `none`

## Series

| name | series_id | success | latest_date | latest_value | source | stale | error |
|---|---|---:|---|---:|---|---:|---|
| BAA_SPREAD | BAA10Y | True | 2026-12-16 | 1.65 | fred-api | False |  |
| DFII10 | DFII10 | True | 2026-12-16 | 2.81 | fred-api | False |  |
| DGS10 | DGS10 | True | 2026-12-16 | 4.9 | fred-api | False |  |
| DGS2 | DGS2 | True | 2026-12-16 | 4.71 | fred-api | False |  |
| DGS3MO | DGS3MO | True | 2026-12-16 | 4.39 | fred-api | False |  |
| FINANCIAL_STRESS | STLFSI4 | True | 2026-12-11 | -0.2243 | fred-api | False |  |
| HY_OAS | BAMLH0A0HYM2 | True | 2026-12-16 | 3.89 | fred-api | False |  |
| IG_OAS | BAMLC0A0CM | True | 2026-12-16 | 1.03 | fred-api | False |  |
| RECESSION | USREC | True | 2026-11-01 | 0.0 | fred-api | True |  |

## Data Completeness Effect

- without FRED: `79`
- with current FRED status: `85`
- delta: `6`
- target 85 met: `True`
- current report score: `87.0`

## Risk Expansion / Failed Bounce Effect

| symbol | edge without | edge with | primary without | primary with | risk expansion delta | failed bounce delta |
|---|---|---|---|---|---:|---:|
| SPY | MODERATE_EDGE | RISK_WARNING | bearish_path | bearish_path | 0.1742 | 0.0871 |
| QQQ | MODERATE_EDGE | RISK_WARNING | bounce_path | bearish_path | 0.1741 | 0.074 |
| IWM | MODERATE_EDGE | RISK_WARNING | bounce_path | bounce_path | 0.1741 | 0.0695 |
| DIA | MODERATE_EDGE | RISK_WARNING | bounce_path | bearish_path | 0.1742 | 0.0794 |

## Warning

If FRED uses local-cache-fred, stale_data remains true. Stale data must not be treated as fresh real-time confirmation.
