# Stock Prediction Report

Generated at: `2026-12-11T20:08:18.393603+00:00`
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
- current_price: `128.33`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.3%`
- secondary: `stock_failed_bounce` / `21.6%`
- risk: `stock_event_risk` / `14.0%`
- stock_confluence_score: `43.56` / `weak`
- stock_alpha_score_v1: `23.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `34.8%`
- 60d_expected_return: `-4.3%`
- risk_reward_ratio: `0.33`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `74.42`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `120.99`
- risk_scenario_activation_level: `115.91`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `115.91`
- nearest_support: `123.88`
- nearest_resistance: `141.87`
- bounce_target_zone: `{"conservative": 135.1, "base": 135.1, "extended": 180.53, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 123.25, "critical_warning": 120.99, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `348.79`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `28.1%`
- secondary: `stock_downside_continuation` / `23.6%`
- risk: `stock_event_risk` / `13.8%`
- stock_confluence_score: `29.0` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `33.9%`
- 60d_expected_return: `-2.4%`
- risk_reward_ratio: `0.48`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `33.95`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `335.18`
- risk_scenario_activation_level: `325.76`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `325.76`
- nearest_support: `343.60`
- nearest_resistance: `373.93`
- bounce_target_zone: `{"conservative": 361.36, "base": 361.36, "extended": 447.25, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 339.37, "critical_warning": 335.18, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.80`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `37.1%`
- secondary: `stock_failed_bounce` / `23.2%`
- risk: `stock_event_risk` / `12.2%`
- stock_confluence_score: `42.94` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `8.6%`
- 60d_expected_return: `-7.3%`
- risk_reward_ratio: `0.25`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `100`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.86`
- primary_invalidation_level: `2.59`
- risk_scenario_activation_level: `2.44`
- trend_repair_confirmation_level: `4.86`
- breakout_level: `4.86`
- breakdown_level: `2.44`
- nearest_support: `2.74`
- nearest_resistance: `3.18`
- bounce_target_zone: `{"conservative": 2.99, "base": 2.99, "extended": 5.12, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.65, "critical_warning": 2.59, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `229.07`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `29.6%`
- secondary: `stock_failed_bounce` / `25.4%`
- risk: `stock_event_risk` / `12.3%`
- stock_confluence_score: `27.57` / `weak`
- stock_alpha_score_v1: `24.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `38.1%`
- 60d_expected_return: `-2.4%`
- risk_reward_ratio: `0.36`
- strongest_alert: `Relative Weakness Alert` / `WATCH` / `42.64`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `221.75`
- risk_scenario_activation_level: `216.68`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `216.68`
- nearest_support: `226.36`
- nearest_resistance: `242.59`
- bounce_target_zone: `{"conservative": 235.83, "base": 235.83, "extended": 293.98, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 224.0, "critical_warning": 221.75, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
