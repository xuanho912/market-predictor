# Stock Prediction Report

Generated at: `2026-12-15T20:23:33.979825+00:00`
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
- current_price: `120.56`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `33.1%`
- secondary: `stock_failed_bounce` / `21.4%`
- risk: `stock_event_risk` / `12.5%`
- stock_confluence_score: `42.26` / `weak`
- stock_alpha_score_v1: `26.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `34.1%`
- 60d_expected_return: `-3.1%`
- risk_reward_ratio: `0.23`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `79.46`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `115.56`
- risk_scenario_activation_level: `112.10`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `112.10`
- nearest_support: `119.68`
- nearest_resistance: `129.77`
- bounce_target_zone: `{"conservative": 125.16, "base": 125.16, "extended": 177.65, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 117.1, "critical_warning": 115.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `367.29`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.4%`
- secondary: `stock_downside_continuation` / `20.2%`
- risk: `stock_event_risk` / `15.2%`
- stock_confluence_score: `34.06` / `weak`
- stock_alpha_score_v1: `0.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `39.3%`
- 60d_expected_return: `-1.1%`
- risk_reward_ratio: `0.58`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `30.51`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `351.94`
- nearest_resistance: `390.31`
- bounce_target_zone: `{"conservative": 378.8, "base": 378.8, "extended": 445.85, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 358.65, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.72`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `38.0%`
- secondary: `stock_failed_bounce` / `21.2%`
- risk: `stock_event_risk` / `10.8%`
- stock_confluence_score: `44.2` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `13.6%`
- 60d_expected_return: `-6.4%`
- risk_reward_ratio: `0.26`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `100`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.47`
- primary_invalidation_level: `2.53`
- risk_scenario_activation_level: `2.40`
- trend_repair_confirmation_level: `4.47`
- breakout_level: `4.47`
- breakdown_level: `2.40`
- nearest_support: `2.60`
- nearest_resistance: `3.08`
- bounce_target_zone: `{"conservative": 2.9, "base": 2.9, "extended": 4.71, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.59, "critical_warning": 2.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `243.58`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `27.9%`
- secondary: `stock_failed_bounce` / `22.6%`
- risk: `stock_event_risk` / `11.7%`
- stock_confluence_score: `35.21` / `weak`
- stock_alpha_score_v1: `29.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `45.0%`
- 60d_expected_return: `-1.7%`
- risk_reward_ratio: `0.46`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `30.0`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `279.85`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `279.85`
- breakout_level: `279.85`
- breakdown_level: `225.43`
- nearest_support: `234.66`
- nearest_resistance: `256.95`
- bounce_target_zone: `{"conservative": 250.27, "base": 250.27, "extended": 288.77, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 238.57, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
