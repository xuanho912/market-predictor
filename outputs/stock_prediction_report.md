# Stock Prediction Report

Generated at: `2026-12-10T15:26:38.564730+00:00`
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
- current_price: `128.05`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.2%`
- secondary: `stock_failed_bounce` / `23.6%`
- risk: `stock_event_risk` / `13.7%`
- stock_confluence_score: `42.87` / `weak`
- stock_alpha_score_v1: `23.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `31.7%`
- 60d_expected_return: `-5.1%`
- risk_reward_ratio: `0.34`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `76.03`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `120.08`
- risk_scenario_activation_level: `114.55`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `114.55`
- nearest_support: `124.50`
- nearest_resistance: `142.77`
- bounce_target_zone: `{"conservative": 135.41, "base": 135.41, "extended": 181.32, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 122.53, "critical_warning": 120.08, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `354.08`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `29.2%`
- secondary: `stock_downside_continuation` / `22.0%`
- risk: `stock_event_risk` / `14.1%`
- stock_confluence_score: `28.86` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `35.8%`
- 60d_expected_return: `-2.4%`
- risk_reward_ratio: `0.48`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `36.46`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `339.65`
- risk_scenario_activation_level: `329.66`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `329.66`
- nearest_support: `344.33`
- nearest_resistance: `380.72`
- bounce_target_zone: `{"conservative": 367.4, "base": 367.4, "extended": 448.26, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 344.09, "critical_warning": 339.65, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.88`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `37.0%`
- secondary: `stock_failed_bounce` / `24.3%`
- risk: `stock_event_risk` / `11.9%`
- stock_confluence_score: `39.48` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `6.6%`
- 60d_expected_return: `-7.6%`
- risk_reward_ratio: `0.25`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `100`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.17`
- primary_invalidation_level: `2.66`
- risk_scenario_activation_level: `2.51`
- trend_repair_confirmation_level: `5.17`
- breakout_level: `5.17`
- breakdown_level: `2.51`
- nearest_support: `2.86`
- nearest_resistance: `3.29`
- bounce_target_zone: `{"conservative": 3.08, "base": 3.08, "extended": 5.44, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.73, "critical_warning": 2.66, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `237.70`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `28.5%`
- secondary: `stock_failed_bounce` / `26.9%`
- risk: `stock_event_risk` / `10.0%`
- stock_confluence_score: `27.5` / `weak`
- stock_alpha_score_v1: `27.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `43.0%`
- 60d_expected_return: `-2.2%`
- risk_reward_ratio: `0.42`
- strongest_alert: `Stock Failed Bounce Risk` / `WATCH` / `39.25`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.31`
- risk_scenario_activation_level: `225.20`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `225.20`
- nearest_support: `230.53`
- nearest_resistance: `251.32`
- bounce_target_zone: `{"conservative": 244.51, "base": 244.51, "extended": 294.05, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 232.59, "critical_warning": 230.31, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
