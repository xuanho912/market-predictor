# Stock Prediction Report

Generated at: `2026-12-03T15:06:29.253458+00:00`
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
- current_price: `148.72`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `33.1%`
- secondary: `stock_failed_bounce` / `19.3%`
- risk: `stock_event_risk` / `14.6%`
- stock_confluence_score: `37.86` / `weak`
- stock_alpha_score_v1: `23.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `29.7%`
- 60d_expected_return: `-4.1%`
- risk_reward_ratio: `0.41`
- strongest_alert: `Stock Breakdown Warning` / `WARNING` / `63.58`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `196.25`
- primary_invalidation_level: `124.50`
- risk_scenario_activation_level: `124.50`
- trend_repair_confirmation_level: `196.25`
- breakout_level: `196.25`
- breakdown_level: `124.50`
- nearest_support: `138.48`
- nearest_resistance: `164.09`
- bounce_target_zone: `{"conservative": 156.41, "base": 156.41, "extended": 206.49, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 142.96, "critical_warning": 124.5, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `424.51`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.6%`
- secondary: `stock_trend_repair` / `21.9%`
- risk: `stock_downside_continuation` / `17.0%`
- stock_confluence_score: `51.36` / `mixed`
- stock_alpha_score_v1: `17.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `56.0%`
- 60d_expected_return: `-0.3%`
- risk_reward_ratio: `0.66`
- strongest_alert: `Relative Strength Alert` / `WARNING` / `59.84`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `433.08`
- primary_invalidation_level: `338.15`
- risk_scenario_activation_level: `338.15`
- trend_repair_confirmation_level: `427.86`
- breakout_level: `433.08`
- breakdown_level: `338.15`
- nearest_support: `409.27`
- nearest_resistance: `427.86`
- bounce_target_zone: `{"conservative": 435.94, "base": 435.94, "extended": 443.1, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 415.36, "critical_warning": 338.15, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.86`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `33.7%`
- secondary: `stock_failed_bounce` / `18.4%`
- risk: `stock_event_risk` / `14.4%`
- stock_confluence_score: `35.64` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `20.7%`
- 60d_expected_return: `-4.2%`
- risk_reward_ratio: `0.27`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `75.94`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.60`
- primary_invalidation_level: `2.97`
- risk_scenario_activation_level: `2.97`
- trend_repair_confirmation_level: `5.60`
- breakout_level: `5.60`
- breakdown_level: `2.97`
- nearest_support: `3.58`
- nearest_resistance: `4.28`
- bounce_target_zone: `{"conservative": 4.07, "base": 4.07, "extended": 5.88, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 3.7, "critical_warning": 2.97, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `265.89`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.6%`
- secondary: `stock_downside_continuation` / `17.7%`
- risk: `stock_event_risk` / `15.3%`
- stock_confluence_score: `44.72` / `weak`
- stock_alpha_score_v1: `43.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `65.2%`
- 60d_expected_return: `-0.7%`
- risk_reward_ratio: `0.6`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `29.19`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.53`
- risk_scenario_activation_level: `230.53`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `230.53`
- nearest_support: `256.36`
- nearest_resistance: `280.19`
- bounce_target_zone: `{"conservative": 273.04, "base": 273.04, "extended": 294.5, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 260.53, "critical_warning": 230.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
