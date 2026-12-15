# Stock Prediction Report

Generated at: `2026-12-15T15:41:46.889040+00:00`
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
- current_price: `120.71`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `33.1%`
- secondary: `stock_failed_bounce` / `21.4%`
- risk: `stock_event_risk` / `12.5%`
- stock_confluence_score: `41.6` / `weak`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `34.8%`
- 60d_expected_return: `-3.1%`
- risk_reward_ratio: `0.23`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `79.3`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `115.72`
- risk_scenario_activation_level: `112.27`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `112.27`
- nearest_support: `119.78`
- nearest_resistance: `129.92`
- bounce_target_zone: `{"conservative": 125.32, "base": 125.32, "extended": 177.64, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 117.26, "critical_warning": 115.72, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `370.37`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.4%`
- secondary: `stock_downside_continuation` / `19.4%`
- risk: `stock_event_risk` / `15.2%`
- stock_confluence_score: `33.96` / `weak`
- stock_alpha_score_v1: `0.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `39.7%`
- 60d_expected_return: `-1.0%`
- risk_reward_ratio: `0.58`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `32.43`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `355.02`
- nearest_resistance: `393.39`
- bounce_target_zone: `{"conservative": 381.88, "base": 381.88, "extended": 445.85, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 361.74, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.65`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `38.3%`
- secondary: `stock_failed_bounce` / `21.7%`
- risk: `stock_event_risk` / `10.6%`
- stock_confluence_score: `40.76` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `11.8%`
- 60d_expected_return: `-6.8%`
- risk_reward_ratio: `0.26`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `100`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.47`
- primary_invalidation_level: `2.46`
- risk_scenario_activation_level: `2.32`
- trend_repair_confirmation_level: `4.47`
- breakout_level: `4.47`
- breakdown_level: `2.32`
- nearest_support: `2.62`
- nearest_resistance: `3.01`
- bounce_target_zone: `{"conservative": 2.83, "base": 2.83, "extended": 4.71, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.52, "critical_warning": 2.46, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `243.11`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `28.2%`
- secondary: `stock_failed_bounce` / `24.7%`
- risk: `stock_event_risk` / `13.7%`
- stock_confluence_score: `32.49` / `weak`
- stock_alpha_score_v1: `24.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `42.6%`
- 60d_expected_return: `-2.1%`
- risk_reward_ratio: `0.4`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `36.16`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `279.85`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `279.85`
- breakout_level: `279.85`
- breakdown_level: `225.43`
- nearest_support: `234.31`
- nearest_resistance: `256.31`
- bounce_target_zone: `{"conservative": 249.71, "base": 249.71, "extended": 288.65, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 238.16, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
