# Stock Prediction Report

Generated at: `2026-12-09T17:23:48.961509+00:00`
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
- current_price: `132.83`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `30.7%`
- secondary: `stock_failed_bounce` / `23.3%`
- risk: `stock_event_risk` / `14.2%`
- stock_confluence_score: `38.28` / `weak`
- stock_alpha_score_v1: `25.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `33.9%`
- 60d_expected_return: `-4.7%`
- risk_reward_ratio: `0.38`
- strongest_alert: `Stock Breakdown Warning` / `WARNING` / `71.89`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `177.54`
- primary_invalidation_level: `124.50`
- risk_scenario_activation_level: `118.84`
- trend_repair_confirmation_level: `177.54`
- breakout_level: `177.54`
- breakdown_level: `118.84`
- nearest_support: `124.50`
- nearest_resistance: `148.10`
- bounce_target_zone: `{"conservative": 140.46, "base": 140.46, "extended": 187.72, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 127.11, "critical_warning": 124.5, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `356.12`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `29.6%`
- secondary: `stock_downside_continuation` / `20.7%`
- risk: `stock_event_risk` / `14.4%`
- stock_confluence_score: `36.88` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `35.8%`
- 60d_expected_return: `-2.3%`
- risk_reward_ratio: `0.49`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `35.08`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `341.56`
- risk_scenario_activation_level: `331.49`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `331.49`
- nearest_support: `344.33`
- nearest_resistance: `382.99`
- bounce_target_zone: `{"conservative": 369.56, "base": 369.56, "extended": 448.42, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 346.04, "critical_warning": 341.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.98`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `38.4%`
- secondary: `stock_failed_bounce` / `22.9%`
- risk: `stock_event_risk` / `10.3%`
- stock_confluence_score: `39.83` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `6.4%`
- 60d_expected_return: `-7.5%`
- risk_reward_ratio: `0.28`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `99.71`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.54`
- primary_invalidation_level: `2.76`
- risk_scenario_activation_level: `2.60`
- trend_repair_confirmation_level: `5.54`
- breakout_level: `5.54`
- breakdown_level: `2.60`
- nearest_support: `2.92`
- nearest_resistance: `3.41`
- bounce_target_zone: `{"conservative": 3.2, "base": 3.2, "extended": 5.82, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.83, "critical_warning": 2.76, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `240.17`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `27.3%`
- secondary: `stock_downside_continuation` / `26.0%`
- risk: `stock_event_risk` / `13.2%`
- stock_confluence_score: `28.49` / `weak`
- stock_alpha_score_v1: `22.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `41.6%`
- 60d_expected_return: `-2.2%`
- risk_reward_ratio: `0.44`
- strongest_alert: `Stock Failed Bounce Risk` / `WATCH` / `38.81`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.53`
- risk_scenario_activation_level: `226.83`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `226.83`
- nearest_support: `230.53`
- nearest_resistance: `254.73`
- bounce_target_zone: `{"conservative": 247.45, "base": 247.45, "extended": 294.67, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 234.71, "critical_warning": 230.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
