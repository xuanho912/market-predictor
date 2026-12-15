# Stock Prediction Report

Generated at: `2026-12-15T16:43:13.632094+00:00`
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
- current_price: `121.13`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `33.0%`
- secondary: `stock_failed_bounce` / `21.3%`
- risk: `stock_event_risk` / `12.5%`
- stock_confluence_score: `43.62` / `weak`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `34.9%`
- 60d_expected_return: `-3.0%`
- risk_reward_ratio: `0.24`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `78.84`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `116.14`
- risk_scenario_activation_level: `112.69`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `112.69`
- nearest_support: `119.77`
- nearest_resistance: `130.34`
- bounce_target_zone: `{"conservative": 125.74, "base": 125.74, "extended": 177.64, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 117.68, "critical_warning": 116.14, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `367.83`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.5%`
- secondary: `stock_downside_continuation` / `20.1%`
- risk: `stock_event_risk` / `15.2%`
- stock_confluence_score: `33.6` / `weak`
- stock_alpha_score_v1: `0.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `39.2%`
- 60d_expected_return: `-1.1%`
- risk_reward_ratio: `0.57`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `31.91`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `352.48`
- nearest_resistance: `390.85`
- bounce_target_zone: `{"conservative": 379.34, "base": 379.34, "extended": 445.85, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 359.19, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.63`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `38.4%`
- secondary: `stock_failed_bounce` / `21.9%`
- risk: `stock_event_risk` / `10.5%`
- stock_confluence_score: `41.23` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `11.5%`
- 60d_expected_return: `-6.9%`
- risk_reward_ratio: `0.26`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `100`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.47`
- primary_invalidation_level: `2.44`
- risk_scenario_activation_level: `2.30`
- trend_repair_confirmation_level: `4.47`
- breakout_level: `4.47`
- breakdown_level: `2.30`
- nearest_support: `2.62`
- nearest_resistance: `2.99`
- bounce_target_zone: `{"conservative": 2.81, "base": 2.81, "extended": 4.71, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.5, "critical_warning": 2.44, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `244.45`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `26.1%`
- secondary: `stock_failed_bounce` / `23.6%`
- risk: `stock_event_risk` / `14.7%`
- stock_confluence_score: `33.49` / `weak`
- stock_alpha_score_v1: `24.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `43.2%`
- 60d_expected_return: `-1.8%`
- risk_reward_ratio: `0.43`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `33.77`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `279.85`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `279.85`
- breakout_level: `279.85`
- breakdown_level: `225.43`
- nearest_support: `235.65`
- nearest_resistance: `257.65`
- bounce_target_zone: `{"conservative": 251.05, "base": 251.05, "extended": 288.65, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 239.5, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
