# Stock Prediction Report

Generated at: `2026-12-23T03:16:15.844530+00:00`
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
- current_price: `134.93`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `31.5%`
- secondary: `stock_failed_bounce` / `20.9%`
- risk: `stock_event_risk` / `13.9%`
- stock_confluence_score: `41.71` / `weak`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `32.6%`
- 60d_expected_return: `-2.7%`
- risk_reward_ratio: `0.23`
- strongest_alert: `Stock Breakdown Warning` / `WATCH` / `56.51`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `159.98`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `159.98`
- breakout_level: `159.98`
- breakdown_level: `118.25`
- nearest_support: `128.78`
- nearest_resistance: `144.16`
- bounce_target_zone: `{"conservative": 139.54, "base": 139.54, "extended": 166.13, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 131.47, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `392.16`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.5%`
- secondary: `stock_downside_continuation` / `17.6%`
- risk: `stock_event_risk` / `15.4%`
- stock_confluence_score: `38.54` / `weak`
- stock_alpha_score_v1: `9.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `41.0%`
- 60d_expected_return: `-0.9%`
- risk_reward_ratio: `0.56`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `30.48`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `377.68`
- nearest_resistance: `413.88`
- bounce_target_zone: `{"conservative": 403.02, "base": 403.02, "extended": 444.98, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 384.02, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.73`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `35.8%`
- secondary: `stock_failed_bounce` / `17.2%`
- risk: `stock_event_risk` / `12.4%`
- stock_confluence_score: `42.89` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `19.9%`
- 60d_expected_return: `-5.5%`
- risk_reward_ratio: `0.34`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `88.42`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.03`
- primary_invalidation_level: `2.52`
- risk_scenario_activation_level: `2.38`
- trend_repair_confirmation_level: `4.03`
- breakout_level: `4.03`
- breakdown_level: `2.38`
- nearest_support: `2.56`
- nearest_resistance: `3.11`
- bounce_target_zone: `{"conservative": 2.92, "base": 2.92, "extended": 4.29, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.59, "critical_warning": 2.52, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `279.81`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.4%`
- secondary: `stock_trend_repair` / `19.4%`
- risk: `stock_downside_continuation` / `17.6%`
- stock_confluence_score: `50.68` / `mixed`
- stock_alpha_score_v1: `54.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `68.0%`
- 60d_expected_return: `-0.5%`
- risk_reward_ratio: `0.62`
- strongest_alert: `Relative Strength Alert` / `NO_ALERT` / `36.8`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.71`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `283.33`
- breakout_level: `284.71`
- breakdown_level: `225.43`
- nearest_support: `271.09`
- nearest_resistance: `283.33`
- bounce_target_zone: `{"conservative": 286.35, "base": 286.35, "extended": 292.05, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 274.59, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
