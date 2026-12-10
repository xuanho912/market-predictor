# Stock Prediction Report

Generated at: `2026-12-10T11:15:03.749566+00:00`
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
- current_price: `132.82`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `30.7%`
- secondary: `stock_failed_bounce` / `23.3%`
- risk: `stock_event_risk` / `14.2%`
- stock_confluence_score: `38.88` / `weak`
- stock_alpha_score_v1: `23.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `32.8%`
- 60d_expected_return: `-4.7%`
- risk_reward_ratio: `0.38`
- strongest_alert: `Stock Breakdown Warning` / `WARNING` / `71.9`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `177.54`
- primary_invalidation_level: `124.50`
- risk_scenario_activation_level: `118.75`
- trend_repair_confirmation_level: `177.54`
- breakout_level: `177.54`
- breakdown_level: `118.75`
- nearest_support: `124.50`
- nearest_resistance: `148.17`
- bounce_target_zone: `{"conservative": 140.49, "base": 140.49, "extended": 187.77, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 127.06, "critical_warning": 124.5, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `349.02`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `29.6%`
- secondary: `stock_downside_continuation` / `21.7%`
- risk: `stock_event_risk` / `14.2%`
- stock_confluence_score: `38.38` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `34.0%`
- 60d_expected_return: `-2.5%`
- risk_reward_ratio: `0.48`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `30.59`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `334.16`
- risk_scenario_activation_level: `323.88`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `323.88`
- nearest_support: `344.33`
- nearest_resistance: `376.45`
- bounce_target_zone: `{"conservative": 362.73, "base": 362.73, "extended": 448.79, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 338.73, "critical_warning": 334.16, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.07`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `36.6%`
- secondary: `stock_failed_bounce` / `23.0%`
- risk: `stock_event_risk` / `12.5%`
- stock_confluence_score: `44.09` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `7.4%`
- 60d_expected_return: `-7.2%`
- risk_reward_ratio: `0.27`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `95.75`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.54`
- primary_invalidation_level: `2.84`
- risk_scenario_activation_level: `2.68`
- trend_repair_confirmation_level: `5.54`
- breakout_level: `5.54`
- breakdown_level: `2.68`
- nearest_support: `2.92`
- nearest_resistance: `3.49`
- bounce_target_zone: `{"conservative": 3.28, "base": 3.28, "extended": 5.82, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.91, "critical_warning": 2.84, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `242.32`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `27.2%`
- secondary: `stock_downside_continuation` / `25.7%`
- risk: `stock_event_risk` / `13.4%`
- stock_confluence_score: `30.99` / `weak`
- stock_alpha_score_v1: `22.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `42.1%`
- 60d_expected_return: `-2.2%`
- risk_reward_ratio: `0.46`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `33.2`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.53`
- risk_scenario_activation_level: `228.88`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `228.88`
- nearest_support: `232.54`
- nearest_resistance: `256.99`
- bounce_target_zone: `{"conservative": 249.65, "base": 249.65, "extended": 294.75, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 236.82, "critical_warning": 230.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
