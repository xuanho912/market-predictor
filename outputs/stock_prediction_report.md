# Stock Prediction Report

Generated at: `2026-12-10T18:58:11.014712+00:00`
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
- current_price: `126.59`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.3%`
- secondary: `stock_failed_bounce` / `23.6%`
- risk: `stock_event_risk` / `13.6%`
- stock_confluence_score: `41.59` / `weak`
- stock_alpha_score_v1: `23.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `32.1%`
- 60d_expected_return: `-5.2%`
- risk_reward_ratio: `0.35`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `77.48`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `118.51`
- risk_scenario_activation_level: `112.91`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `112.91`
- nearest_support: `124.50`
- nearest_resistance: `141.51`
- bounce_target_zone: `{"conservative": 134.05, "base": 134.05, "extended": 181.45, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 120.99, "critical_warning": 118.51, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `346.88`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `29.3%`
- secondary: `stock_downside_continuation` / `22.9%`
- risk: `stock_event_risk` / `13.9%`
- stock_confluence_score: `37.52` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `35.4%`
- 60d_expected_return: `-2.6%`
- risk_reward_ratio: `0.48`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `34.58`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `332.34`
- risk_scenario_activation_level: `322.27`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `322.27`
- nearest_support: `344.33`
- nearest_resistance: `373.72`
- bounce_target_zone: `{"conservative": 360.3, "base": 360.3, "extended": 448.39, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 336.81, "critical_warning": 332.34, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.79`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `37.3%`
- secondary: `stock_failed_bounce` / `24.7%`
- risk: `stock_event_risk` / `11.7%`
- stock_confluence_score: `40.8` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `5.8%`
- 60d_expected_return: `-8.2%`
- risk_reward_ratio: `0.26`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `100`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.17`
- primary_invalidation_level: `2.57`
- risk_scenario_activation_level: `2.41`
- trend_repair_confirmation_level: `5.17`
- breakout_level: `5.17`
- breakdown_level: `2.41`
- nearest_support: `2.77`
- nearest_resistance: `3.20`
- bounce_target_zone: `{"conservative": 3.0, "base": 3.0, "extended": 5.45, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.63, "critical_warning": 2.57, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `234.50`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `27.4%`
- secondary: `stock_downside_continuation` / `27.4%`
- risk: `stock_event_risk` / `12.5%`
- stock_confluence_score: `28.16` / `weak`
- stock_alpha_score_v1: `22.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `40.9%`
- 60d_expected_return: `-2.3%`
- risk_reward_ratio: `0.38`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `35.51`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `227.09`
- risk_scenario_activation_level: `221.95`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `221.95`
- nearest_support: `230.53`
- nearest_resistance: `248.19`
- bounce_target_zone: `{"conservative": 241.34, "base": 241.34, "extended": 294.1, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 229.37, "critical_warning": 227.09, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
