# Stock Prediction Report

Generated at: `2026-12-31T03:12:58.880674+00:00`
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
- current_price: `136.67`
- market_context: `market_headwind`
- primary: `stock_downside_continuation` / `29.0%`
- secondary: `stock_failed_bounce` / `22.4%`
- risk: `stock_event_risk` / `14.2%`
- stock_confluence_score: `38.53` / `weak`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `39.2%`
- 60d_expected_return: `-2.1%`
- risk_reward_ratio: `0.19`
- strongest_alert: `Stock Breakdown Warning` / `WATCH` / `46.11`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `153.43`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `153.43`
- breakout_level: `153.43`
- breakdown_level: `118.25`
- nearest_support: `131.51`
- nearest_resistance: `144.41`
- bounce_target_zone: `{"conservative": 140.54, "base": 140.54, "extended": 158.59, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 133.77, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `387.54`
- market_context: `market_headwind`
- primary: `stock_failed_bounce` / `25.4%`
- secondary: `stock_downside_continuation` / `22.8%`
- risk: `stock_event_risk` / `14.5%`
- stock_confluence_score: `31.64` / `weak`
- stock_alpha_score_v1: `3.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `32.5%`
- 60d_expected_return: `-1.2%`
- risk_reward_ratio: `0.49`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `31.85`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `377.04`
- nearest_resistance: `403.29`
- bounce_target_zone: `{"conservative": 395.42, "base": 395.42, "extended": 441.0, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 381.63, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.85`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `33.6%`
- secondary: `stock_failed_bounce` / `18.3%`
- risk: `stock_event_risk` / `14.9%`
- stock_confluence_score: `37.27` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `21.0%`
- 60d_expected_return: `-4.6%`
- risk_reward_ratio: `0.29`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `73.19`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.03`
- primary_invalidation_level: `2.56`
- risk_scenario_activation_level: `2.53`
- trend_repair_confirmation_level: `4.03`
- breakout_level: `4.03`
- breakdown_level: `2.53`
- nearest_support: `2.62`
- nearest_resistance: `3.20`
- bounce_target_zone: `{"conservative": 3.02, "base": 3.02, "extended": 4.26, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.72, "critical_warning": 2.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `270.99`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `26.4%`
- secondary: `stock_downside_continuation` / `17.6%`
- risk: `stock_event_risk` / `14.5%`
- stock_confluence_score: `53.94` / `mixed`
- stock_alpha_score_v1: `46.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `63.2%`
- 60d_expected_return: `-0.6%`
- risk_reward_ratio: `0.59`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `25.79`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `283.53`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `283.53`
- breakout_level: `283.53`
- breakdown_level: `225.43`
- nearest_support: `263.12`
- nearest_resistance: `282.80`
- bounce_target_zone: `{"conservative": 276.9, "base": 276.9, "extended": 291.4, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 266.56, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
