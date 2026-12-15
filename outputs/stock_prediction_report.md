# Stock Prediction Report

Generated at: `2026-12-15T10:07:15.085330+00:00`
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
- current_price: `123.62`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `33.4%`
- secondary: `stock_failed_bounce` / `20.7%`
- risk: `stock_event_risk` / `12.8%`
- stock_confluence_score: `44.1` / `weak`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `35.8%`
- 60d_expected_return: `-3.3%`
- risk_reward_ratio: `0.26`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `78.21`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `118.13`
- risk_scenario_activation_level: `114.34`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `114.34`
- nearest_support: `123.54`
- nearest_resistance: `133.75`
- bounce_target_zone: `{"conservative": 128.68, "base": 128.68, "extended": 178.25, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 119.82, "critical_warning": 118.13, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `362.57`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.7%`
- secondary: `stock_downside_continuation` / `22.2%`
- risk: `stock_event_risk` / `14.8%`
- stock_confluence_score: `36.42` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `38.0%`
- 60d_expected_return: `-1.4%`
- risk_reward_ratio: `0.56`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `26.82`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `341.61`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `341.61`
- nearest_support: `347.33`
- nearest_resistance: `385.43`
- bounce_target_zone: `{"conservative": 374.0, "base": 374.0, "extended": 445.74, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 354.0, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.78`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `39.2%`
- secondary: `stock_failed_bounce` / `20.5%`
- risk: `stock_event_risk` / `10.7%`
- stock_confluence_score: `43.38` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `10.5%`
- 60d_expected_return: `-6.8%`
- risk_reward_ratio: `0.26`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `100`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.59`
- primary_invalidation_level: `2.58`
- risk_scenario_activation_level: `2.44`
- trend_repair_confirmation_level: `4.59`
- breakout_level: `4.59`
- breakdown_level: `2.44`
- nearest_support: `2.66`
- nearest_resistance: `3.15`
- bounce_target_zone: `{"conservative": 2.96, "base": 2.96, "extended": 4.84, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.64, "critical_warning": 2.58, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `235.70`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `29.0%`
- secondary: `stock_failed_bounce` / `24.6%`
- risk: `stock_event_risk` / `12.9%`
- stock_confluence_score: `33.65` / `weak`
- stock_alpha_score_v1: `27.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `42.3%`
- 60d_expected_return: `-2.1%`
- risk_reward_ratio: `0.38`
- strongest_alert: `Stock Breakdown Warning` / `NO_ALERT` / `34.91`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `280.67`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `223.70`
- trend_repair_confirmation_level: `280.67`
- breakout_level: `280.67`
- breakdown_level: `223.70`
- nearest_support: `226.98`
- nearest_resistance: `248.79`
- bounce_target_zone: `{"conservative": 242.24, "base": 242.24, "extended": 289.39, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 230.79, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
