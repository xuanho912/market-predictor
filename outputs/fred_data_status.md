# FRED Data Status

Generated at: `2026-12-16T06:17:16.002100Z`

## Provider

- FRED_API_KEY present: `True`
- provider available: `True`
- fallback used: `False`
- rate limited: `False`
- successful series: `IG_OAS, HY_OAS, DGS2, BAA_SPREAD, DGS10, DGS3MO, RECESSION, DFII10, FINANCIAL_STRESS`
- failed series: `none`

## Series

| name | series_id | success | latest_date | latest_value | source | stale | error |
|---|---|---:|---|---:|---|---:|---|
| BAA_SPREAD | BAA10Y | True | 2026-12-14 | 1.62 | fred-api | False |  |
| DFII10 | DFII10 | True | 2026-12-14 | 2.78 | fred-api | False |  |
| DGS10 | DGS10 | True | 2026-12-14 | 4.86 | fred-api | False |  |
| DGS2 | DGS2 | True | 2026-12-14 | 4.72 | fred-api | False |  |
| DGS3MO | DGS3MO | True | 2026-12-14 | 4.39 | fred-api | False |  |
| FINANCIAL_STRESS | STLFSI4 | True | 2026-12-04 | -0.4519 | fred-api | True |  |
| HY_OAS | BAMLH0A0HYM2 | True | 2026-12-14 | 3.85 | fred-api | False |  |
| IG_OAS | BAMLC0A0CM | True | 2026-12-14 | 1.01 | fred-api | False |  |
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
| SPY | RISK_WARNING | RISK_WARNING | bearish_path | bearish_path | 0.1461 | 0.0474 |
| QQQ | RISK_WARNING | RISK_WARNING | bearish_path | bearish_path | 0.1461 | 0.055 |
| IWM | RISK_WARNING | RISK_WARNING | bearish_path | bearish_path | 0.1462 | 0.0528 |
| DIA | RISK_WARNING | RISK_WARNING | bearish_path | bearish_path | 0.1461 | 0.0473 |

## Warning

If FRED uses local-cache-fred, stale_data remains true. Stale data must not be treated as fresh real-time confirmation.
