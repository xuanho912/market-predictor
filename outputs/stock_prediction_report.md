# Stock Prediction Report

Generated at: `2026-12-30T19:35:59.354384+00:00`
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

- company_name: `Nvidia Corp`
- status: `available`
- current_price: `135.41`
- market_context: `market_headwind`
- primary: `stock_downside_continuation` / `29.4%`
- secondary: `stock_failed_bounce` / `22.2%`
- risk: `stock_event_risk` / `14.0%`
- stock_confluence_score: `37.42` / `weak`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `39.0%`
- 60d_expected_return: `-2.1%`
- risk_reward_ratio: `0.19`
- strongest_alert: `Stock Breakdown Warning` / `WATCH` / `47.71`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `153.43`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `153.43`
- breakout_level: `153.43`
- breakdown_level: `118.25`
- nearest_support: `130.26`
- nearest_resistance: `143.15`
- bounce_target_zone: `{"conservative": 139.28, "base": 139.28, "extended": 158.58, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 132.52, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `382.72`
- market_context: `market_headwind`
- primary: `stock_failed_bounce` / `25.6%`
- secondary: `stock_downside_continuation` / `23.1%`
- risk: `stock_event_risk` / `14.2%`
- stock_confluence_score: `30.01` / `weak`
- stock_alpha_score_v1: `0.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `30.8%`
- 60d_expected_return: `-1.2%`
- risk_reward_ratio: `0.49`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `33.29`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `372.22`
- nearest_resistance: `398.47`
- bounce_target_zone: `{"conservative": 390.6, "base": 390.6, "extended": 441.0, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 376.81, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.82`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `35.5%`
- secondary: `stock_failed_bounce` / `17.3%`
- risk: `stock_event_risk` / `12.5%`
- stock_confluence_score: `37.86` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `20.6%`
- 60d_expected_return: `-4.6%`
- risk_reward_ratio: `0.3`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `75.7`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.03`
- primary_invalidation_level: `2.56`
- risk_scenario_activation_level: `2.50`
- trend_repair_confirmation_level: `4.03`
- breakout_level: `4.03`
- breakdown_level: `2.50`
- nearest_support: `2.59`
- nearest_resistance: `3.17`
- bounce_target_zone: `{"conservative": 2.99, "base": 2.99, "extended": 4.26, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.69, "critical_warning": 2.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `267.89`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `26.3%`
- secondary: `stock_downside_continuation` / `18.6%`
- risk: `stock_event_risk` / `11.4%`
- stock_confluence_score: `48.06` / `mixed`
- stock_alpha_score_v1: `53.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `65.2%`
- 60d_expected_return: `-0.6%`
- risk_reward_ratio: `0.61`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `27.63`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `283.53`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `283.53`
- breakout_level: `283.53`
- breakdown_level: `225.43`
- nearest_support: `260.02`
- nearest_resistance: `279.68`
- bounce_target_zone: `{"conservative": 273.78, "base": 273.78, "extended": 291.39, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 263.46, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
