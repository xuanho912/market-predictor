# Stock Prediction Report

Generated at: `2026-12-15T15:04:47.815944+00:00`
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
- current_price: `122.44`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.8%`
- secondary: `stock_failed_bounce` / `21.1%`
- risk: `stock_event_risk` / `12.5%`
- stock_confluence_score: `43.14` / `weak`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `35.5%`
- 60d_expected_return: `-2.9%`
- risk_reward_ratio: `0.23`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `77.42`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `117.56`
- risk_scenario_activation_level: `114.18`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `114.18`
- nearest_support: `122.02`
- nearest_resistance: `131.46`
- bounce_target_zone: `{"conservative": 126.95, "base": 126.95, "extended": 177.51, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 119.06, "critical_warning": 117.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `375.54`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.4%`
- secondary: `stock_downside_continuation` / `18.1%`
- risk: `stock_event_risk` / `15.1%`
- stock_confluence_score: `34.79` / `weak`
- stock_alpha_score_v1: `0.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `40.6%`
- 60d_expected_return: `-0.9%`
- risk_reward_ratio: `0.58`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `32.91`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `360.19`
- nearest_resistance: `398.56`
- bounce_target_zone: `{"conservative": 387.05, "base": 387.05, "extended": 445.85, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 366.91, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.67`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `38.2%`
- secondary: `stock_failed_bounce` / `21.6%`
- risk: `stock_event_risk` / `10.6%`
- stock_confluence_score: `40.29` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `11.8%`
- 60d_expected_return: `-6.7%`
- risk_reward_ratio: `0.26`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `100`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.47`
- primary_invalidation_level: `2.48`
- risk_scenario_activation_level: `2.35`
- trend_repair_confirmation_level: `4.47`
- breakout_level: `4.47`
- breakdown_level: `2.35`
- nearest_support: `2.66`
- nearest_resistance: `3.02`
- bounce_target_zone: `{"conservative": 2.85, "base": 2.85, "extended": 4.71, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.54, "critical_warning": 2.48, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `242.62`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `28.3%`
- secondary: `stock_failed_bounce` / `24.6%`
- risk: `stock_event_risk` / `13.7%`
- stock_confluence_score: `31.9` / `weak`
- stock_alpha_score_v1: `24.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `42.2%`
- 60d_expected_return: `-2.1%`
- risk_reward_ratio: `0.4`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `37.07`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `279.85`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `279.85`
- breakout_level: `279.85`
- breakdown_level: `225.43`
- nearest_support: `233.82`
- nearest_resistance: `255.82`
- bounce_target_zone: `{"conservative": 249.22, "base": 249.22, "extended": 288.65, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 237.67, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
