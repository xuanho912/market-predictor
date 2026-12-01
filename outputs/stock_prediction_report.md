# Stock Prediction Report

Generated at: `2026-12-01T11:44:54.996737+00:00`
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
- current_price: `152.55`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.3%`
- secondary: `stock_failed_bounce` / `18.7%`
- risk: `stock_event_risk` / `14.9%`
- stock_confluence_score: `43.05` / `weak`
- stock_alpha_score_v1: `25.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `31.6%`
- 60d_expected_return: `-4.2%`
- risk_reward_ratio: `0.5`
- strongest_alert: `Stock Breakdown Warning` / `WARNING` / `62.71`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `209.98`
- primary_invalidation_level: `124.50`
- risk_scenario_activation_level: `124.50`
- trend_repair_confirmation_level: `209.98`
- breakout_level: `209.98`
- breakdown_level: `124.50`
- nearest_support: `140.83`
- nearest_resistance: `170.13`
- bounce_target_zone: `{"conservative": 161.34, "base": 161.34, "extended": 221.7, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 145.96, "critical_warning": 124.5, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `413.73`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.5%`
- secondary: `stock_trend_repair` / `18.9%`
- risk: `stock_downside_continuation` / `16.9%`
- stock_confluence_score: `52.39` / `mixed`
- stock_alpha_score_v1: `17.0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `51.3%`
- 60d_expected_return: `-0.4%`
- risk_reward_ratio: `0.65`
- strongest_alert: `Relative Strength Alert` / `WATCH` / `39.15`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `422.56`
- primary_invalidation_level: `338.15`
- risk_scenario_activation_level: `338.15`
- trend_repair_confirmation_level: `417.00`
- breakout_level: `422.56`
- breakdown_level: `338.15`
- nearest_support: `398.04`
- nearest_resistance: `417.00`
- bounce_target_zone: `{"conservative": 425.5, "base": 425.5, "extended": 432.69, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 404.32, "critical_warning": 338.15, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.72`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `38.8%`
- secondary: `stock_failed_bounce` / `16.4%`
- risk: `stock_event_risk` / `11.9%`
- stock_confluence_score: `37.67` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `12.6%`
- 60d_expected_return: `-5.4%`
- risk_reward_ratio: `0.28`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `89.53`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.83`
- primary_invalidation_level: `2.97`
- risk_scenario_activation_level: `2.97`
- trend_repair_confirmation_level: `5.83`
- breakout_level: `5.83`
- breakdown_level: `2.97`
- nearest_support: `3.41`
- nearest_resistance: `4.18`
- bounce_target_zone: `{"conservative": 3.95, "base": 3.95, "extended": 6.14, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 3.55, "critical_warning": 2.97, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `239.70`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `28.2%`
- secondary: `stock_failed_bounce` / `23.5%`
- risk: `stock_event_risk` / `11.0%`
- stock_confluence_score: `31.55` / `weak`
- stock_alpha_score_v1: `27.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `44.5%`
- 60d_expected_return: `-1.9%`
- risk_reward_ratio: `0.48`
- strongest_alert: `Stock Breakdown Warning` / `NO_ALERT` / `33.74`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.53`
- risk_scenario_activation_level: `226.60`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `226.60`
- nearest_support: `230.53`
- nearest_resistance: `253.99`
- bounce_target_zone: `{"conservative": 246.85, "base": 246.85, "extended": 294.5, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 234.34, "critical_warning": 230.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
