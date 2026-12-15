# Stock Prediction Report

Generated at: `2026-12-15T16:19:34.502018+00:00`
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
- current_price: `121.56`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.9%`
- secondary: `stock_failed_bounce` / `21.2%`
- risk: `stock_event_risk` / `12.6%`
- stock_confluence_score: `43.56` / `weak`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `35.0%`
- 60d_expected_return: `-3.0%`
- risk_reward_ratio: `0.24`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `78.37`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `116.57`
- risk_scenario_activation_level: `113.12`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `113.12`
- nearest_support: `119.78`
- nearest_resistance: `130.77`
- bounce_target_zone: `{"conservative": 126.17, "base": 126.17, "extended": 177.64, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 118.11, "critical_warning": 116.57, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `369.06`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.5%`
- secondary: `stock_downside_continuation` / `19.8%`
- risk: `stock_event_risk` / `15.2%`
- stock_confluence_score: `33.75` / `weak`
- stock_alpha_score_v1: `0.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `39.3%`
- 60d_expected_return: `-1.1%`
- risk_reward_ratio: `0.57`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `32.03`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `353.71`
- nearest_resistance: `392.08`
- bounce_target_zone: `{"conservative": 380.57, "base": 380.57, "extended": 445.85, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 360.43, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.67`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `38.2%`
- secondary: `stock_failed_bounce` / `21.6%`
- risk: `stock_event_risk` / `10.6%`
- stock_confluence_score: `41.05` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `12.1%`
- 60d_expected_return: `-6.7%`
- risk_reward_ratio: `0.26`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `100`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.47`
- primary_invalidation_level: `2.48`
- risk_scenario_activation_level: `2.34`
- trend_repair_confirmation_level: `4.47`
- breakout_level: `4.47`
- breakdown_level: `2.34`
- nearest_support: `2.62`
- nearest_resistance: `3.03`
- bounce_target_zone: `{"conservative": 2.85, "base": 2.85, "extended": 4.71, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.54, "critical_warning": 2.48, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `241.95`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `28.4%`
- secondary: `stock_failed_bounce` / `24.6%`
- risk: `stock_event_risk` / `13.6%`
- stock_confluence_score: `32.55` / `weak`
- stock_alpha_score_v1: `24.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `42.3%`
- 60d_expected_return: `-2.1%`
- risk_reward_ratio: `0.39`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `35.43`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `279.85`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `279.85`
- breakout_level: `279.85`
- breakdown_level: `225.43`
- nearest_support: `233.15`
- nearest_resistance: `255.15`
- bounce_target_zone: `{"conservative": 248.55, "base": 248.55, "extended": 288.65, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 237.0, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
