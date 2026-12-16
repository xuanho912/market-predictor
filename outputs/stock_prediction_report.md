# Stock Prediction Report

Generated at: `2026-12-16T09:33:09.696887+00:00`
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
- current_price: `119.22`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `33.3%`
- secondary: `stock_failed_bounce` / `21.6%`
- risk: `stock_event_risk` / `12.4%`
- stock_confluence_score: `40.84` / `weak`
- stock_alpha_score_v1: `26.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `33.9%`
- 60d_expected_return: `-3.2%`
- risk_reward_ratio: `0.23`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `80.9`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `114.20`
- risk_scenario_activation_level: `110.72`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `110.72`
- nearest_support: `119.11`
- nearest_resistance: `128.49`
- bounce_target_zone: `{"conservative": 123.85, "base": 123.85, "extended": 177.68, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 115.74, "critical_warning": 114.2, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `366.18`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.4%`
- secondary: `stock_downside_continuation` / `20.4%`
- risk: `stock_event_risk` / `15.2%`
- stock_confluence_score: `32.21` / `weak`
- stock_alpha_score_v1: `0.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `39.6%`
- 60d_expected_return: `-1.1%`
- risk_reward_ratio: `0.58`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `35.51`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `350.83`
- nearest_resistance: `389.20`
- bounce_target_zone: `{"conservative": 377.69, "base": 377.69, "extended": 445.85, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 357.55, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.72`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `36.5%`
- secondary: `stock_failed_bounce` / `21.9%`
- risk: `stock_event_risk` / `12.8%`
- stock_confluence_score: `41.75` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `13.8%`
- 60d_expected_return: `-6.6%`
- risk_reward_ratio: `0.25`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `99.93`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.47`
- primary_invalidation_level: `2.53`
- risk_scenario_activation_level: `2.39`
- trend_repair_confirmation_level: `4.47`
- breakout_level: `4.47`
- breakdown_level: `2.39`
- nearest_support: `2.60`
- nearest_resistance: `3.08`
- bounce_target_zone: `{"conservative": 2.9, "base": 2.9, "extended": 4.71, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.59, "critical_warning": 2.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `242.28`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `26.5%`
- secondary: `stock_failed_bounce` / `23.3%`
- risk: `stock_event_risk` / `14.6%`
- stock_confluence_score: `32.63` / `weak`
- stock_alpha_score_v1: `24.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `43.1%`
- 60d_expected_return: `-1.8%`
- risk_reward_ratio: `0.43`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `36.99`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `279.85`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `279.85`
- breakout_level: `279.85`
- breakdown_level: `225.43`
- nearest_support: `233.36`
- nearest_resistance: `255.65`
- bounce_target_zone: `{"conservative": 248.97, "base": 248.97, "extended": 288.77, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 237.27, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
