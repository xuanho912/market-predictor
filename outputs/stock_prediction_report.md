# Stock Prediction Report

Generated at: `2026-12-16T14:54:23.274720+00:00`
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
- current_price: `122.09`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.3%`
- secondary: `stock_failed_bounce` / `22.1%`
- risk: `stock_event_risk` / `12.2%`
- stock_confluence_score: `43.03` / `weak`
- stock_alpha_score_v1: `26.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `34.5%`
- 60d_expected_return: `-2.7%`
- risk_reward_ratio: `0.22`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `75.85`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `117.52`
- risk_scenario_activation_level: `114.35`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `114.35`
- nearest_support: `119.11`
- nearest_resistance: `130.54`
- bounce_target_zone: `{"conservative": 126.31, "base": 126.31, "extended": 177.13, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 118.92, "critical_warning": 117.52, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `363.13`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.5%`
- secondary: `stock_downside_continuation` / `21.3%`
- risk: `stock_event_risk` / `15.0%`
- stock_confluence_score: `36.84` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `37.5%`
- 60d_expected_return: `-1.2%`
- risk_reward_ratio: `0.57`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `34.81`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.48`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.48`
- nearest_support: `348.84`
- nearest_resistance: `384.57`
- bounce_target_zone: `{"conservative": 373.85, "base": 373.85, "extended": 444.79, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 355.09, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.68`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `37.9%`
- secondary: `stock_failed_bounce` / `20.5%`
- risk: `stock_event_risk` / `11.0%`
- stock_confluence_score: `41.97` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `14.4%`
- 60d_expected_return: `-6.2%`
- risk_reward_ratio: `0.26`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `99.8`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.47`
- primary_invalidation_level: `2.50`
- risk_scenario_activation_level: `2.37`
- trend_repair_confirmation_level: `4.47`
- breakout_level: `4.47`
- breakdown_level: `2.37`
- nearest_support: `2.60`
- nearest_resistance: `3.02`
- bounce_target_zone: `{"conservative": 2.85, "base": 2.85, "extended": 4.7, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.56, "critical_warning": 2.5, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `246.07`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `24.5%`
- secondary: `stock_failed_bounce` / `24.5%`
- risk: `stock_event_risk` / `15.1%`
- stock_confluence_score: `34.64` / `weak`
- stock_alpha_score_v1: `26.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `46.8%`
- 60d_expected_return: `-1.6%`
- risk_reward_ratio: `0.42`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `36.42`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `271.50`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `271.50`
- breakout_level: `271.50`
- breakdown_level: `225.43`
- nearest_support: `237.64`
- nearest_resistance: `258.71`
- bounce_target_zone: `{"conservative": 252.39, "base": 252.39, "extended": 279.93, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 241.32, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
