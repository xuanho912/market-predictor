# Stock Prediction Report

Generated at: `2026-12-12T12:18:25.717051+00:00`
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
- current_price: `127.53`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.4%`
- secondary: `stock_failed_bounce` / `21.7%`
- risk: `stock_event_risk` / `13.9%`
- stock_confluence_score: `43.97` / `weak`
- stock_alpha_score_v1: `23.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `34.3%`
- 60d_expected_return: `-4.4%`
- risk_reward_ratio: `0.33`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `75.22`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `120.19`
- risk_scenario_activation_level: `115.11`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `115.11`
- nearest_support: `123.88`
- nearest_resistance: `141.07`
- bounce_target_zone: `{"conservative": 134.3, "base": 134.3, "extended": 180.53, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 122.45, "critical_warning": 120.19, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `349.17`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `28.1%`
- secondary: `stock_downside_continuation` / `23.6%`
- risk: `stock_event_risk` / `13.8%`
- stock_confluence_score: `29.71` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `33.8%`
- 60d_expected_return: `-2.4%`
- risk_reward_ratio: `0.48`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `32.09`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `335.56`
- risk_scenario_activation_level: `326.13`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `326.13`
- nearest_support: `343.60`
- nearest_resistance: `374.30`
- bounce_target_zone: `{"conservative": 361.74, "base": 361.74, "extended": 447.25, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 339.75, "critical_warning": 335.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.74`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `38.8%`
- secondary: `stock_failed_bounce` / `22.9%`
- risk: `stock_event_risk` / `10.2%`
- stock_confluence_score: `42.11` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `7.8%`
- 60d_expected_return: `-7.7%`
- risk_reward_ratio: `0.26`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `100`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.86`
- primary_invalidation_level: `2.53`
- risk_scenario_activation_level: `2.39`
- trend_repair_confirmation_level: `4.86`
- breakout_level: `4.86`
- breakdown_level: `2.39`
- nearest_support: `2.73`
- nearest_resistance: `3.12`
- bounce_target_zone: `{"conservative": 2.93, "base": 2.93, "extended": 5.12, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.6, "critical_warning": 2.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `225.93`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `31.4%`
- secondary: `stock_failed_bounce` / `24.9%`
- risk: `stock_event_risk` / `9.6%`
- stock_confluence_score: `30.03` / `weak`
- stock_alpha_score_v1: `36.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `42.1%`
- 60d_expected_return: `-2.4%`
- risk_reward_ratio: `0.37`
- strongest_alert: `Relative Weakness Alert` / `WATCH` / `47.25`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `218.56`
- risk_scenario_activation_level: `213.46`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `213.46`
- nearest_support: `225.43`
- nearest_resistance: `239.53`
- bounce_target_zone: `{"conservative": 232.73, "base": 232.73, "extended": 294.04, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 220.83, "critical_warning": 218.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
