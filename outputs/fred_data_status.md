# FRED Data Status

Generated at: `2026-12-31T03:40:04.787804Z`

## Provider

- FRED_API_KEY present: `True`
- provider available: `True`
- fallback used: `False`
- rate limited: `False`
- successful series: `DGS3MO, HY_OAS, DGS10, IG_OAS, DGS2, DFII10, FINANCIAL_STRESS, BAA_SPREAD, RECESSION`
- failed series: `none`

## Series

| name | series_id | success | latest_date | latest_value | source | stale | error |
|---|---|---:|---|---:|---|---:|---|
| BAA_SPREAD | BAA10Y | True | 2026-12-29 | 1.57 | fred-api | False |  |
| DFII10 | DFII10 | True | 2026-12-29 | 2.89 | fred-api | False |  |
| DGS10 | DGS10 | True | 2026-12-29 | 5.07 | fred-api | False |  |
| DGS2 | DGS2 | True | 2026-12-29 | 4.85 | fred-api | False |  |
| DGS3MO | DGS3MO | True | 2026-12-29 | 4.47 | fred-api | False |  |
| FINANCIAL_STRESS | STLFSI4 | True | 2026-12-25 | -0.7245 | fred-api | False |  |
| HY_OAS | BAMLH0A0HYM2 | True | 2026-12-29 | 3.51 | fred-api | False |  |
| IG_OAS | BAMLC0A0CM | True | 2026-12-29 | 0.96 | fred-api | False |  |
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
| SPY | MODERATE_EDGE | MODERATE_EDGE | bounce_path | bounce_path | 0.0191 | 0.0046 |
| QQQ | WEAK_EDGE | WEAK_EDGE | bearish_path | bearish_path | 0.0191 | 0.0068 |
| IWM | MODERATE_EDGE | MODERATE_EDGE | bearish_path | bearish_path | 0.0191 | 0.0068 |
| DIA | MODERATE_EDGE | MODERATE_EDGE | bounce_path | bounce_path | 0.0191 | 0.0057 |

## Warning

If FRED uses local-cache-fred, stale_data remains true. Stale data must not be treated as fresh real-time confirmation.
