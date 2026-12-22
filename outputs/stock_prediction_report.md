# Stock Prediction Report

Generated at: `2026-12-22T19:23:13.064729+00:00`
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
- current_price: `135.40`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `31.4%`
- secondary: `stock_failed_bounce` / `21.0%`
- risk: `stock_event_risk` / `14.0%`
- stock_confluence_score: `42.91` / `weak`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `33.0%`
- 60d_expected_return: `-2.6%`
- risk_reward_ratio: `0.23`
- strongest_alert: `Stock Breakdown Warning` / `WATCH` / `55.95`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `159.98`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `159.98`
- breakout_level: `159.98`
- breakdown_level: `118.25`
- nearest_support: `129.24`
- nearest_resistance: `144.62`
- bounce_target_zone: `{"conservative": 140.01, "base": 140.01, "extended": 166.13, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 131.93, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `392.25`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.5%`
- secondary: `stock_downside_continuation` / `17.6%`
- risk: `stock_event_risk` / `15.3%`
- stock_confluence_score: `39.59` / `weak`
- stock_alpha_score_v1: `9.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `41.2%`
- 60d_expected_return: `-0.8%`
- risk_reward_ratio: `0.56`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `27.82`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `377.79`
- nearest_resistance: `413.94`
- bounce_target_zone: `{"conservative": 403.1, "base": 403.1, "extended": 444.96, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 384.11, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.84`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `34.4%`
- secondary: `stock_failed_bounce` / `17.6%`
- risk: `stock_event_risk` / `12.7%`
- stock_confluence_score: `37.19` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `22.2%`
- 60d_expected_return: `-4.8%`
- risk_reward_ratio: `0.34`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `83.29`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.03`
- primary_invalidation_level: `2.56`
- risk_scenario_activation_level: `2.49`
- trend_repair_confirmation_level: `4.03`
- breakout_level: `4.03`
- breakdown_level: `2.49`
- nearest_support: `2.58`
- nearest_resistance: `3.22`
- bounce_target_zone: `{"conservative": 3.03, "base": 3.03, "extended": 4.28, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.69, "critical_warning": 2.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `278.49`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.5%`
- secondary: `stock_trend_repair` / `19.1%`
- risk: `stock_downside_continuation` / `17.6%`
- stock_confluence_score: `52.99` / `mixed`
- stock_alpha_score_v1: `54.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `67.7%`
- 60d_expected_return: `-0.5%`
- risk_reward_ratio: `0.62`
- strongest_alert: `Relative Strength Alert` / `NO_ALERT` / `35.41`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `283.38`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `283.33`
- breakout_level: `283.38`
- breakdown_level: `225.43`
- nearest_support: `269.81`
- nearest_resistance: `283.33`
- bounce_target_zone: `{"conservative": 285.01, "base": 285.01, "extended": 292.01, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 273.28, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
