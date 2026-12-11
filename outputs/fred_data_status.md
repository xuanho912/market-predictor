# FRED Data Status

Generated at: `2026-12-11T11:08:37.511693Z`

## Provider

- FRED_API_KEY present: `True`
- provider available: `True`
- fallback used: `False`
- rate limited: `False`
- successful series: `HY_OAS, BAA_SPREAD, DGS3MO, IG_OAS, DGS2, DGS10, DFII10, RECESSION, FINANCIAL_STRESS`
- failed series: `none`

## Series

| name | series_id | success | latest_date | latest_value | source | stale | error |
|---|---|---:|---|---:|---|---:|---|
| BAA_SPREAD | BAA10Y | True | 2026-12-09 | 1.57 | fred-api | False |  |
| DFII10 | DFII10 | True | 2026-12-09 | 2.81 | fred-api | False |  |
| DGS10 | DGS10 | True | 2026-12-09 | 4.92 | fred-api | False |  |
| DGS2 | DGS2 | True | 2026-12-09 | 4.78 | fred-api | False |  |
| DGS3MO | DGS3MO | True | 2026-12-09 | 4.38 | fred-api | False |  |
| FINANCIAL_STRESS | STLFSI4 | True | 2026-12-04 | -0.4519 | fred-api | False |  |
| HY_OAS | BAMLH0A0HYM2 | True | 2026-12-09 | 3.65 | fred-api | False |  |
| IG_OAS | BAMLC0A0CM | True | 2026-12-09 | 0.95 | fred-api | False |  |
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
| SPY | RISK_WARNING | RISK_WARNING | bearish_path | bearish_path | 0.1094 | 0.0568 |
| QQQ | RISK_WARNING | RISK_WARNING | bearish_path | bearish_path | 0.1094 | 0.0524 |
| IWM | RISK_WARNING | RISK_WARNING | bearish_path | bearish_path | 0.1094 | 0.0568 |
| DIA | RISK_WARNING | RISK_WARNING | bearish_path | bearish_path | 0.1094 | 0.0678 |

## Warning

If FRED uses local-cache-fred, stale_data remains true. Stale data must not be treated as fresh real-time confirmation.
