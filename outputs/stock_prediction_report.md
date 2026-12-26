# Stock Prediction Report

Generated at: `2026-12-26T10:39:02.757421+00:00`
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

- company_name: `Nvidia Corp`
- status: `available`
- current_price: `141.83`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `27.6%`
- secondary: `stock_failed_bounce` / `24.8%`
- risk: `stock_event_risk` / `14.1%`
- stock_confluence_score: `32.55` / `weak`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `39.5%`
- 60d_expected_return: `-2.3%`
- risk_reward_ratio: `0.21`
- strongest_alert: `Relative Weakness Alert` / `HIGH_CONVICTION` / `78.82`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `159.98`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `159.98`
- breakout_level: `159.98`
- breakdown_level: `118.25`
- nearest_support: `136.18`
- nearest_resistance: `150.30`
- bounce_target_zone: `{"conservative": 146.06, "base": 146.06, "extended": 165.63, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 138.65, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `393.52`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `25.1%`
- secondary: `stock_downside_continuation` / `18.1%`
- risk: `stock_event_risk` / `15.6%`
- stock_confluence_score: `40.36` / `weak`
- stock_alpha_score_v1: `20.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `43.1%`
- 60d_expected_return: `-0.9%`
- risk_reward_ratio: `0.56`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `27.57`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `379.75`
- nearest_resistance: `414.17`
- bounce_target_zone: `{"conservative": 403.84, "base": 403.84, "extended": 444.27, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 385.78, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.03`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `29.0%`
- secondary: `stock_failed_bounce` / `19.3%`
- risk: `stock_event_risk` / `14.0%`
- stock_confluence_score: `39.07` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `32.8%`
- 60d_expected_return: `-3.6%`
- risk_reward_ratio: `0.34`
- strongest_alert: `Stock Breakdown Warning` / `WARNING` / `68.06`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.03`
- primary_invalidation_level: `2.56`
- risk_scenario_activation_level: `2.56`
- trend_repair_confirmation_level: `4.03`
- breakout_level: `4.03`
- breakdown_level: `2.56`
- nearest_support: `2.78`
- nearest_resistance: `3.40`
- bounce_target_zone: `{"conservative": 3.21, "base": 3.21, "extended": 4.28, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.89, "critical_warning": 2.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `280.65`
- market_context: `risk_off_pressure`
- primary: `stock_trend_repair` / `24.9%`
- secondary: `stock_failed_bounce` / `22.5%`
- risk: `stock_downside_continuation` / `17.8%`
- stock_confluence_score: `50.13` / `mixed`
- stock_alpha_score_v1: `59.5` / `wait_for_confirmation`
- 20d_outperformance_probability: `74.6%`
- 60d_expected_return: `0.1%`
- risk_reward_ratio: `0.74`
- strongest_alert: `Relative Strength Alert` / `WATCH` / `53.82`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.93`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `292.04`
- breakout_level: `284.93`
- breakdown_level: `225.43`
- nearest_support: `273.06`
- nearest_resistance: `283.53`
- bounce_target_zone: `{"conservative": 286.35, "base": 292.04, "extended": 292.04, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 276.1, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
