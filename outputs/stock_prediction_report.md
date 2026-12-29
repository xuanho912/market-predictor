# Stock Prediction Report

Generated at: `2026-12-29T11:43:22.216178+00:00`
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
- current_price: `141.85`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `27.7%`
- secondary: `stock_failed_bounce` / `24.8%`
- risk: `stock_event_risk` / `13.8%`
- stock_confluence_score: `33.42` / `weak`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `41.4%`
- 60d_expected_return: `-2.1%`
- risk_reward_ratio: `0.19`
- strongest_alert: `Relative Weakness Alert` / `HIGH_CONVICTION` / `72.0`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `159.98`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `159.98`
- breakout_level: `159.98`
- breakdown_level: `118.25`
- nearest_support: `136.64`
- nearest_resistance: `149.66`
- bounce_target_zone: `{"conservative": 145.75, "base": 145.75, "extended": 165.19, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 138.92, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `385.83`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `26.2%`
- secondary: `stock_downside_continuation` / `20.1%`
- risk: `stock_event_risk` / `14.9%`
- stock_confluence_score: `35.96` / `weak`
- stock_alpha_score_v1: `3.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `33.2%`
- 60d_expected_return: `-1.1%`
- risk_reward_ratio: `0.51`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `31.54`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `374.31`
- nearest_resistance: `403.12`
- bounce_target_zone: `{"conservative": 394.47, "base": 394.47, "extended": 442.02, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 379.35, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.05`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `30.4%`
- secondary: `stock_failed_bounce` / `19.6%`
- risk: `stock_event_risk` / `13.5%`
- stock_confluence_score: `36.92` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `30.0%`
- 60d_expected_return: `-3.6%`
- risk_reward_ratio: `0.32`
- strongest_alert: `Stock Breakdown Warning` / `WARNING` / `66.08`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.03`
- primary_invalidation_level: `2.56`
- risk_scenario_activation_level: `2.56`
- trend_repair_confirmation_level: `4.03`
- breakout_level: `4.03`
- breakdown_level: `2.56`
- nearest_support: `2.81`
- nearest_resistance: `3.41`
- bounce_target_zone: `{"conservative": 3.23, "base": 3.23, "extended": 4.27, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.92, "critical_warning": 2.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `275.06`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `22.9%`
- secondary: `stock_trend_repair` / `22.6%`
- risk: `stock_downside_continuation` / `18.1%`
- stock_confluence_score: `48.46` / `mixed`
- stock_alpha_score_v1: `59.5` / `wait_for_confirmation`
- 20d_outperformance_probability: `73.1%`
- 60d_expected_return: `-0.1%`
- risk_reward_ratio: `0.71`
- strongest_alert: `Relative Strength Alert` / `WATCH` / `43.52`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `283.53`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `283.53`
- breakout_level: `283.53`
- breakdown_level: `225.43`
- nearest_support: `267.56`
- nearest_resistance: `283.53`
- bounce_target_zone: `{"conservative": 280.69, "base": 280.69, "extended": 291.03, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 270.56, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
