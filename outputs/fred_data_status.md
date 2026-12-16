# FRED Data Status

Generated at: `2026-12-16T21:07:21.855479Z`

## Provider

- FRED_API_KEY present: `True`
- provider available: `True`
- fallback used: `False`
- rate limited: `False`
- successful series: `DGS10, DGS2, BAA_SPREAD, HY_OAS, DGS3MO, IG_OAS, DFII10, RECESSION, FINANCIAL_STRESS`
- failed series: `none`

## Series

| name | series_id | success | latest_date | latest_value | source | stale | error |
|---|---|---:|---|---:|---|---:|---|
| BAA_SPREAD | BAA10Y | True | 2026-12-14 | 1.62 | fred-api | False |  |
| DFII10 | DFII10 | True | 2026-12-14 | 2.78 | fred-api | False |  |
| DGS10 | DGS10 | True | 2026-12-14 | 4.86 | fred-api | False |  |
| DGS2 | DGS2 | True | 2026-12-14 | 4.72 | fred-api | False |  |
| DGS3MO | DGS3MO | True | 2026-12-14 | 4.39 | fred-api | False |  |
| FINANCIAL_STRESS | STLFSI4 | True | 2026-12-11 | -0.2243 | fred-api | False |  |
| HY_OAS | BAMLH0A0HYM2 | True | 2026-12-15 | 3.91 | fred-api | False |  |
| IG_OAS | BAMLC0A0CM | True | 2026-12-15 | 1.03 | fred-api | False |  |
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
| SPY | WEAK_EDGE | RISK_WARNING | bearish_path | bearish_path | 0.1885 | 0.0929 |
| QQQ | WEAK_EDGE | RISK_WARNING | bearish_path | bearish_path | 0.1885 | 0.0797 |
| IWM | MODERATE_EDGE | RISK_WARNING | bounce_path | bearish_path | 0.1884 | 0.0928 |
| DIA | WEAK_EDGE | RISK_WARNING | bearish_path | bearish_path | 0.1884 | 0.0929 |

## Warning

If FRED uses local-cache-fred, stale_data remains true. Stale data must not be treated as fresh real-time confirmation.
