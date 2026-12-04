# Stock Prediction Report

Generated at: `2026-12-04T20:54:42.218715+00:00`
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
- current_price: `138.20`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `31.8%`
- secondary: `stock_failed_bounce` / `21.5%`
- risk: `stock_event_risk` / `14.2%`
- stock_confluence_score: `44.18` / `weak`
- stock_alpha_score_v1: `25.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `28.1%`
- 60d_expected_return: `-4.5%`
- risk_reward_ratio: `0.4`
- strongest_alert: `Stock Breakdown Warning` / `WARNING` / `71.3`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `194.90`
- primary_invalidation_level: `124.50`
- risk_scenario_activation_level: `123.87`
- trend_repair_confirmation_level: `194.90`
- breakout_level: `194.90`
- breakdown_level: `123.87`
- nearest_support: `127.78`
- nearest_resistance: `153.83`
- bounce_target_zone: `{"conservative": 146.01, "base": 146.01, "extended": 205.32, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 132.34, "critical_warning": 124.5, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `412.17`
- market_context: `risk_off_pressure`
- primary: `stock_trend_repair` / `24.6%`
- secondary: `stock_failed_bounce` / `22.4%`
- risk: `stock_downside_continuation` / `16.1%`
- stock_confluence_score: `48.68` / `mixed`
- stock_alpha_score_v1: `20.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `61.1%`
- 60d_expected_return: `0.1%`
- risk_reward_ratio: `0.74`
- strongest_alert: `Relative Strength Alert` / `WARNING` / `67.5`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `344.33`
- risk_scenario_activation_level: `344.33`
- trend_repair_confirmation_level: `435.17`
- breakout_level: `430.50`
- breakdown_level: `344.33`
- nearest_support: `396.82`
- nearest_resistance: `430.50`
- bounce_target_zone: `{"conservative": 423.68, "base": 435.17, "extended": 445.85, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 402.97, "critical_warning": 344.33, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.55`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.8%`
- secondary: `stock_failed_bounce` / `18.5%`
- risk: `stock_event_risk` / `15.0%`
- stock_confluence_score: `42.06` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `21.4%`
- 60d_expected_return: `-4.7%`
- risk_reward_ratio: `0.32`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `83.51`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.60`
- primary_invalidation_level: `2.97`
- risk_scenario_activation_level: `2.97`
- trend_repair_confirmation_level: `5.60`
- breakout_level: `5.60`
- breakdown_level: `2.97`
- nearest_support: `3.25`
- nearest_resistance: `3.99`
- bounce_target_zone: `{"conservative": 3.77, "base": 3.77, "extended": 5.89, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 3.38, "critical_warning": 2.97, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `247.51`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.4%`
- secondary: `stock_downside_continuation` / `21.3%`
- risk: `stock_event_risk` / `12.6%`
- stock_confluence_score: `37.5` / `weak`
- stock_alpha_score_v1: `31.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `53.7%`
- 60d_expected_return: `-1.1%`
- risk_reward_ratio: `0.58`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `26.62`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.53`
- risk_scenario_activation_level: `230.53`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `230.53`
- nearest_support: `237.51`
- nearest_resistance: `262.52`
- bounce_target_zone: `{"conservative": 255.02, "base": 255.02, "extended": 294.97, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 241.89, "critical_warning": 230.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
