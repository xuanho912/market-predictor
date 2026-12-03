# Stock Prediction Report

Generated at: `2026-12-03T20:38:17.366743+00:00`
Model version: `stock_baseline_v1`

This module extends the dashboard to watchlist stocks. It is not a trading system and does not produce execution instructions.

## Summary

- supported_symbols: `4`
- watchlist_size: `4`
- strongest_stock_symbol: `SMR`
- stock_data_quality_score: `100.0`
- validation_status: `not_yet_validated`
- missing_high_value_data: `['single_stock_options']`

## Symbols

### NVDA

- company_name: `NVIDIA Corporation`
- status: `available`
- current_price: `149.64`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `33.0%`
- secondary: `stock_failed_bounce` / `19.2%`
- risk: `stock_event_risk` / `14.7%`
- stock_confluence_score: `39.05` / `weak`
- stock_alpha_score_v1: `23.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `29.5%`
- 60d_expected_return: `-4.1%`
- risk_reward_ratio: `0.41`
- strongest_alert: `Stock Breakdown Warning` / `WARNING` / `62.68`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `196.25`
- primary_invalidation_level: `124.50`
- risk_scenario_activation_level: `124.50`
- trend_repair_confirmation_level: `196.25`
- breakout_level: `196.25`
- breakdown_level: `124.50`
- nearest_support: `139.36`
- nearest_resistance: `165.06`
- bounce_target_zone: `{"conservative": 157.35, "base": 157.35, "extended": 206.53, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 143.86, "critical_warning": 124.5, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `426.08`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.6%`
- secondary: `stock_trend_repair` / `21.8%`
- risk: `stock_downside_continuation` / `17.0%`
- stock_confluence_score: `52.69` / `mixed`
- stock_alpha_score_v1: `20.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `57.0%`
- 60d_expected_return: `-0.3%`
- risk_reward_ratio: `0.66`
- strongest_alert: `Relative Strength Alert` / `WARNING` / `58.64`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `434.78`
- primary_invalidation_level: `338.15`
- risk_scenario_activation_level: `338.15`
- trend_repair_confirmation_level: `430.49`
- breakout_level: `434.78`
- breakdown_level: `338.15`
- nearest_support: `410.61`
- nearest_resistance: `430.49`
- bounce_target_zone: `{"conservative": 437.68, "base": 437.68, "extended": 445.96, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 416.79, "critical_warning": 338.15, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.93`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `34.6%`
- secondary: `stock_failed_bounce` / `17.7%`
- risk: `stock_event_risk` / `12.3%`
- stock_confluence_score: `43.36` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `21.4%`
- 60d_expected_return: `-3.9%`
- risk_reward_ratio: `0.3`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `74.12`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.60`
- primary_invalidation_level: `2.97`
- risk_scenario_activation_level: `2.97`
- trend_repair_confirmation_level: `5.60`
- breakout_level: `5.60`
- breakdown_level: `2.97`
- nearest_support: `3.64`
- nearest_resistance: `4.37`
- bounce_target_zone: `{"conservative": 4.15, "base": 4.15, "extended": 5.89, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 3.77, "critical_warning": 2.97, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `264.39`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.8%`
- secondary: `stock_downside_continuation` / `17.8%`
- risk: `stock_event_risk` / `15.5%`
- stock_confluence_score: `44.73` / `weak`
- stock_alpha_score_v1: `43.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `64.4%`
- 60d_expected_return: `-0.8%`
- risk_reward_ratio: `0.59`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `27.46`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.53`
- risk_scenario_activation_level: `230.53`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `230.53`
- nearest_support: `254.78`
- nearest_resistance: `278.81`
- bounce_target_zone: `{"conservative": 271.6, "base": 271.6, "extended": 294.58, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 258.98, "critical_warning": 230.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
