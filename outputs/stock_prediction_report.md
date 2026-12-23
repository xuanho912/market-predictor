# Stock Prediction Report

Generated at: `2026-12-23T19:03:41.624537+00:00`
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
- current_price: `139.01`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `30.4%`
- secondary: `stock_failed_bounce` / `21.6%`
- risk: `stock_event_risk` / `14.3%`
- stock_confluence_score: `45.74` / `mixed`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `33.9%`
- 60d_expected_return: `-2.6%`
- risk_reward_ratio: `0.23`
- strongest_alert: `Stock Breakdown Warning` / `WATCH` / `51.61`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `159.98`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `159.98`
- breakout_level: `159.98`
- breakdown_level: `118.25`
- nearest_support: `132.85`
- nearest_resistance: `148.27`
- bounce_target_zone: `{"conservative": 143.64, "base": 143.64, "extended": 166.15, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 135.55, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `393.86`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.7%`
- secondary: `stock_downside_continuation` / `17.7%`
- risk: `stock_event_risk` / `15.4%`
- stock_confluence_score: `39.88` / `weak`
- stock_alpha_score_v1: `11.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `41.4%`
- 60d_expected_return: `-0.9%`
- risk_reward_ratio: `0.56`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `27.74`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `379.43`
- nearest_resistance: `415.51`
- bounce_target_zone: `{"conservative": 404.68, "base": 404.68, "extended": 444.93, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 385.74, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.81`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `34.8%`
- secondary: `stock_failed_bounce` / `17.4%`
- risk: `stock_event_risk` / `12.6%`
- stock_confluence_score: `44.02` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `21.4%`
- 60d_expected_return: `-5.2%`
- risk_reward_ratio: `0.34`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `84.76`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.03`
- primary_invalidation_level: `2.56`
- risk_scenario_activation_level: `2.45`
- trend_repair_confirmation_level: `4.03`
- breakout_level: `4.03`
- breakdown_level: `2.45`
- nearest_support: `2.56`
- nearest_resistance: `3.19`
- bounce_target_zone: `{"conservative": 3.0, "base": 3.0, "extended": 4.29, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.66, "critical_warning": 2.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `281.66`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.4%`
- secondary: `stock_trend_repair` / `19.8%`
- risk: `stock_downside_continuation` / `17.5%`
- stock_confluence_score: `55.14` / `mixed`
- stock_alpha_score_v1: `54.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `68.1%`
- 60d_expected_return: `-0.4%`
- risk_reward_ratio: `0.62`
- strongest_alert: `Relative Strength Alert` / `NO_ALERT` / `37.45`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `286.57`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `283.53`
- breakout_level: `286.57`
- breakdown_level: `225.43`
- nearest_support: `272.92`
- nearest_resistance: `283.53`
- bounce_target_zone: `{"conservative": 288.21, "base": 288.21, "extended": 292.27, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 276.41, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
