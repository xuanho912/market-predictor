# Stock Prediction Report

Generated at: `2026-12-17T02:55:58.624931+00:00`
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
- current_price: `123.28`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.1%`
- secondary: `stock_failed_bounce` / `21.8%`
- risk: `stock_event_risk` / `12.4%`
- stock_confluence_score: `44.78` / `weak`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `35.0%`
- 60d_expected_return: `-2.7%`
- risk_reward_ratio: `0.22`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `74.52`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `115.41`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `115.41`
- nearest_support: `118.25`
- nearest_resistance: `131.86`
- bounce_target_zone: `{"conservative": 127.57, "base": 127.57, "extended": 177.22, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 120.06, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `363.56`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.7%`
- secondary: `stock_downside_continuation` / `21.3%`
- risk: `stock_event_risk` / `15.2%`
- stock_confluence_score: `38.29` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `36.7%`
- 60d_expected_return: `-1.3%`
- risk_reward_ratio: `0.56`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `30.27`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.58`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.58`
- nearest_support: `349.03`
- nearest_resistance: `385.35`
- bounce_target_zone: `{"conservative": 374.46, "base": 374.46, "extended": 445.03, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 355.39, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.65`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `36.6%`
- secondary: `stock_failed_bounce` / `21.4%`
- risk: `stock_event_risk` / `13.0%`
- stock_confluence_score: `45.02` / `mixed`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `13.0%`
- 60d_expected_return: `-6.4%`
- risk_reward_ratio: `0.25`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `100`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.47`
- primary_invalidation_level: `2.46`
- risk_scenario_activation_level: `2.33`
- trend_repair_confirmation_level: `4.47`
- breakout_level: `4.47`
- breakdown_level: `2.33`
- nearest_support: `2.56`
- nearest_resistance: `3.00`
- bounce_target_zone: `{"conservative": 2.82, "base": 2.82, "extended": 4.71, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.52, "critical_warning": 2.46, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `252.00`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `24.4%`
- secondary: `stock_failed_bounce` / `24.3%`
- risk: `stock_event_risk` / `12.4%`
- stock_confluence_score: `41.29` / `weak`
- stock_alpha_score_v1: `33.0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `50.4%`
- 60d_expected_return: `-1.4%`
- risk_reward_ratio: `0.5`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `27.81`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `271.50`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `271.50`
- breakout_level: `271.50`
- breakdown_level: `225.43`
- nearest_support: `243.26`
- nearest_resistance: `265.10`
- bounce_target_zone: `{"conservative": 258.55, "base": 258.55, "extended": 280.24, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 247.09, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
