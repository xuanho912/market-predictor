# Stock Prediction Report

Generated at: `2026-12-17T17:57:51.571212+00:00`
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
- current_price: `136.39`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `30.1%`
- secondary: `stock_failed_bounce` / `22.7%`
- risk: `stock_event_risk` / `13.4%`
- stock_confluence_score: `33.18` / `weak`
- stock_alpha_score_v1: `26.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `40.3%`
- 60d_expected_return: `-2.5%`
- risk_reward_ratio: `0.23`
- strongest_alert: `Relative Weakness Alert` / `WARNING` / `71.97`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `118.25`
- nearest_support: `130.28`
- nearest_resistance: `145.55`
- bounce_target_zone: `{"conservative": 140.97, "base": 140.97, "extended": 177.61, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 132.95, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `377.40`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.4%`
- secondary: `stock_downside_continuation` / `18.9%`
- risk: `stock_event_risk` / `15.4%`
- stock_confluence_score: `39.22` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `36.1%`
- 60d_expected_return: `-1.1%`
- risk_reward_ratio: `0.53`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `32.92`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `363.07`
- nearest_resistance: `398.89`
- bounce_target_zone: `{"conservative": 388.15, "base": 388.15, "extended": 444.83, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 369.34, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.65`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `37.0%`
- secondary: `stock_failed_bounce` / `18.8%`
- risk: `stock_event_risk` / `13.7%`
- stock_confluence_score: `43.18` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `13.9%`
- 60d_expected_return: `-6.0%`
- risk_reward_ratio: `0.26`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `98.33`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.10`
- primary_invalidation_level: `2.47`
- risk_scenario_activation_level: `2.34`
- trend_repair_confirmation_level: `4.10`
- breakout_level: `4.10`
- breakdown_level: `2.34`
- nearest_support: `2.56`
- nearest_resistance: `2.99`
- bounce_target_zone: `{"conservative": 2.82, "base": 2.82, "extended": 4.33, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.52, "critical_warning": 2.47, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `264.37`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `25.6%`
- secondary: `stock_downside_continuation` / `18.4%`
- risk: `stock_event_risk` / `15.7%`
- stock_confluence_score: `48.81` / `mixed`
- stock_alpha_score_v1: `45.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `58.2%`
- 60d_expected_return: `-1.2%`
- risk_reward_ratio: `0.48`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `27.4`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `271.50`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `271.50`
- breakout_level: `271.50`
- breakdown_level: `225.43`
- nearest_support: `255.34`
- nearest_resistance: `271.50`
- bounce_target_zone: `{"conservative": 271.14, "base": 271.14, "extended": 280.53, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 259.29, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
