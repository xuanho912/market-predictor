# Stock Prediction Report

Generated at: `2026-12-11T16:29:41.452692+00:00`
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
- current_price: `126.99`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.5%`
- secondary: `stock_failed_bounce` / `21.8%`
- risk: `stock_event_risk` / `13.8%`
- stock_confluence_score: `43.1` / `weak`
- stock_alpha_score_v1: `23.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `33.7%`
- 60d_expected_return: `-4.4%`
- risk_reward_ratio: `0.33`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `75.79`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `119.73`
- risk_scenario_activation_level: `114.70`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `114.70`
- nearest_support: `123.88`
- nearest_resistance: `140.39`
- bounce_target_zone: `{"conservative": 133.69, "base": 133.69, "extended": 180.43, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 121.96, "critical_warning": 119.73, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `347.86`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `28.1%`
- secondary: `stock_downside_continuation` / `23.7%`
- risk: `stock_event_risk` / `13.8%`
- stock_confluence_score: `27.76` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `33.2%`
- 60d_expected_return: `-2.4%`
- risk_reward_ratio: `0.48`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `36.33`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `334.28`
- risk_scenario_activation_level: `324.87`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `324.87`
- nearest_support: `344.18`
- nearest_resistance: `372.95`
- bounce_target_zone: `{"conservative": 360.41, "base": 360.41, "extended": 447.22, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 338.46, "critical_warning": 334.28, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.80`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `37.1%`
- secondary: `stock_failed_bounce` / `23.2%`
- risk: `stock_event_risk` / `12.3%`
- stock_confluence_score: `40.16` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `8.1%`
- 60d_expected_return: `-7.1%`
- risk_reward_ratio: `0.25`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `100`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.86`
- primary_invalidation_level: `2.59`
- risk_scenario_activation_level: `2.45`
- trend_repair_confirmation_level: `4.86`
- breakout_level: `4.86`
- breakdown_level: `2.45`
- nearest_support: `2.74`
- nearest_resistance: `3.18`
- bounce_target_zone: `{"conservative": 2.99, "base": 2.99, "extended": 5.11, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.66, "critical_warning": 2.59, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `231.10`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `29.4%`
- secondary: `stock_failed_bounce` / `25.4%`
- risk: `stock_event_risk` / `12.4%`
- stock_confluence_score: `26.91` / `weak`
- stock_alpha_score_v1: `24.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `38.2%`
- 60d_expected_return: `-2.3%`
- risk_reward_ratio: `0.37`
- strongest_alert: `Relative Weakness Alert` / `WATCH` / `41.84`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `223.78`
- risk_scenario_activation_level: `218.71`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `218.71`
- nearest_support: `226.36`
- nearest_resistance: `244.62`
- bounce_target_zone: `{"conservative": 237.86, "base": 237.86, "extended": 293.98, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 226.03, "critical_warning": 223.78, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
