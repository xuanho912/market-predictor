# Stock Prediction Report

Generated at: `2026-12-21T21:07:46.590215+00:00`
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
- current_price: `141.44`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `24.9%`
- secondary: `stock_failed_bounce` / `23.7%`
- risk: `stock_event_risk` / `13.8%`
- stock_confluence_score: `41.75` / `weak`
- stock_alpha_score_v1: `34.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `52.8%`
- 60d_expected_return: `-1.7%`
- risk_reward_ratio: `0.27`
- strongest_alert: `Stock Breakdown Warning` / `WATCH` / `47.28`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `118.25`
- nearest_support: `135.29`
- nearest_resistance: `150.66`
- bounce_target_zone: `{"conservative": 146.05, "base": 146.05, "extended": 177.65, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 137.98, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `391.54`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.0%`
- secondary: `stock_downside_continuation` / `17.3%`
- risk: `stock_event_risk` / `15.1%`
- stock_confluence_score: `43.68` / `weak`
- stock_alpha_score_v1: `19.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `47.2%`
- 60d_expected_return: `-0.5%`
- risk_reward_ratio: `0.63`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `25.21`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `376.95`
- nearest_resistance: `413.43`
- bounce_target_zone: `{"conservative": 402.48, "base": 402.48, "extended": 445.09, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 383.33, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.01`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `31.2%`
- secondary: `stock_failed_bounce` / `18.6%`
- risk: `stock_event_risk` / `13.5%`
- stock_confluence_score: `38.84` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `26.1%`
- 60d_expected_return: `-4.2%`
- risk_reward_ratio: `0.34`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `76.48`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.03`
- primary_invalidation_level: `2.56`
- risk_scenario_activation_level: `2.56`
- trend_repair_confirmation_level: `4.03`
- breakout_level: `4.03`
- breakdown_level: `2.56`
- nearest_support: `2.75`
- nearest_resistance: `3.38`
- bounce_target_zone: `{"conservative": 3.19, "base": 3.19, "extended": 4.28, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.86, "critical_warning": 2.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `280.73`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.8%`
- secondary: `stock_trend_repair` / `21.8%`
- risk: `stock_downside_continuation` / `17.1%`
- stock_confluence_score: `55.73` / `mixed`
- stock_alpha_score_v1: `54.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `69.6%`
- 60d_expected_return: `-0.3%`
- risk_reward_ratio: `0.66`
- strongest_alert: `Relative Strength Alert` / `WATCH` / `41.35`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `285.81`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `283.33`
- breakout_level: `285.81`
- breakdown_level: `225.43`
- nearest_support: `271.69`
- nearest_resistance: `283.33`
- bounce_target_zone: `{"conservative": 287.51, "base": 287.51, "extended": 292.37, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 275.31, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
