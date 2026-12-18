# Stock Prediction Report

Generated at: `2026-12-18T10:04:36.307502+00:00`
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
- current_price: `137.77`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `29.6%`
- secondary: `stock_failed_bounce` / `23.0%`
- risk: `stock_event_risk` / `13.5%`
- stock_confluence_score: `34.94` / `weak`
- stock_alpha_score_v1: `26.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `40.7%`
- 60d_expected_return: `-2.5%`
- risk_reward_ratio: `0.24`
- strongest_alert: `Relative Weakness Alert` / `WARNING` / `70.29`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `118.25`
- nearest_support: `131.56`
- nearest_resistance: `147.09`
- bounce_target_zone: `{"conservative": 142.43, "base": 142.43, "extended": 177.71, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 134.28, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `376.03`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.5%`
- secondary: `stock_downside_continuation` / `19.4%`
- risk: `stock_event_risk` / `15.5%`
- stock_confluence_score: `39.72` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `35.4%`
- 60d_expected_return: `-1.2%`
- risk_reward_ratio: `0.53`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `30.43`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `361.70`
- nearest_resistance: `397.53`
- bounce_target_zone: `{"conservative": 386.78, "base": 386.78, "extended": 444.83, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 367.97, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.68`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `38.5%`
- secondary: `stock_failed_bounce` / `17.6%`
- risk: `stock_event_risk` / `11.6%`
- stock_confluence_score: `44.18` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `14.4%`
- 60d_expected_return: `-5.6%`
- risk_reward_ratio: `0.28`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `98.06`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.10`
- primary_invalidation_level: `2.50`
- risk_scenario_activation_level: `2.37`
- trend_repair_confirmation_level: `4.10`
- breakout_level: `4.10`
- breakdown_level: `2.37`
- nearest_support: `2.56`
- nearest_resistance: `3.02`
- bounce_target_zone: `{"conservative": 2.85, "base": 2.85, "extended": 4.33, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.55, "critical_warning": 2.5, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `268.03`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.3%`
- secondary: `stock_downside_continuation` / `17.5%`
- risk: `stock_event_risk` / `15.0%`
- stock_confluence_score: `53.74` / `mixed`
- stock_alpha_score_v1: `49.0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `60.4%`
- 60d_expected_return: `-0.7%`
- risk_reward_ratio: `0.58`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `24.54`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `273.16`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `271.50`
- breakout_level: `273.16`
- breakdown_level: `225.43`
- nearest_support: `258.92`
- nearest_resistance: `271.50`
- bounce_target_zone: `{"conservative": 274.87, "base": 274.87, "extended": 280.61, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 262.9, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
