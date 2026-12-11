# Stock Prediction Report

Generated at: `2026-12-11T11:51:38.832573+00:00`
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
- current_price: `125.57`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.4%`
- secondary: `stock_failed_bounce` / `23.7%`
- risk: `stock_event_risk` / `13.6%`
- stock_confluence_score: `42.27` / `weak`
- stock_alpha_score_v1: `25.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `32.7%`
- 60d_expected_return: `-5.3%`
- risk_reward_ratio: `0.35`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `78.51`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `117.47`
- risk_scenario_activation_level: `111.86`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `111.86`
- nearest_support: `124.50`
- nearest_resistance: `140.52`
- bounce_target_zone: `{"conservative": 133.05, "base": 133.05, "extended": 181.47, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 119.96, "critical_warning": 117.47, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `347.87`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `29.2%`
- secondary: `stock_downside_continuation` / `22.7%`
- risk: `stock_event_risk` / `13.9%`
- stock_confluence_score: `36.81` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `35.9%`
- 60d_expected_return: `-2.5%`
- risk_reward_ratio: `0.48`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `32.02`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `333.30`
- risk_scenario_activation_level: `323.20`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `323.20`
- nearest_support: `344.33`
- nearest_resistance: `374.78`
- bounce_target_zone: `{"conservative": 361.32, "base": 361.32, "extended": 448.44, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 337.78, "critical_warning": 333.3, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.78`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `37.4%`
- secondary: `stock_failed_bounce` / `24.8%`
- risk: `stock_event_risk` / `11.7%`
- stock_confluence_score: `43.62` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `5.9%`
- 60d_expected_return: `-8.3%`
- risk_reward_ratio: `0.26`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `100`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.17`
- primary_invalidation_level: `2.56`
- risk_scenario_activation_level: `2.40`
- trend_repair_confirmation_level: `5.17`
- breakout_level: `5.17`
- breakdown_level: `2.40`
- nearest_support: `2.77`
- nearest_resistance: `3.19`
- bounce_target_zone: `{"conservative": 2.99, "base": 2.99, "extended": 5.45, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.62, "critical_warning": 2.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `233.16`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `27.6%`
- secondary: `stock_failed_bounce` / `27.5%`
- risk: `stock_event_risk` / `12.4%`
- stock_confluence_score: `30.42` / `weak`
- stock_alpha_score_v1: `26.0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `42.2%`
- 60d_expected_return: `-2.3%`
- risk_reward_ratio: `0.38`
- strongest_alert: `Stock Breakdown Warning` / `NO_ALERT` / `36.5`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `225.72`
- risk_scenario_activation_level: `220.56`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `220.56`
- nearest_support: `230.53`
- nearest_resistance: `246.90`
- bounce_target_zone: `{"conservative": 240.03, "base": 240.03, "extended": 294.13, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 228.01, "critical_warning": 225.72, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
