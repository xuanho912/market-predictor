# Stock Prediction Report

Generated at: `2026-12-29T20:01:56.515093+00:00`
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
- current_price: `139.77`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `28.5%`
- secondary: `stock_failed_bounce` / `24.8%`
- risk: `stock_event_risk` / `13.5%`
- stock_confluence_score: `32.43` / `weak`
- stock_alpha_score_v1: `30.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `41.6%`
- 60d_expected_return: `-2.2%`
- risk_reward_ratio: `0.19`
- strongest_alert: `Relative Weakness Alert` / `HIGH_CONVICTION` / `74.48`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `159.98`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `159.98`
- breakout_level: `159.98`
- breakdown_level: `118.25`
- nearest_support: `134.59`
- nearest_resistance: `147.55`
- bounce_target_zone: `{"conservative": 143.66, "base": 143.66, "extended": 165.17, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 136.86, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `383.79`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `25.9%`
- secondary: `stock_downside_continuation` / `21.9%`
- risk: `stock_event_risk` / `14.6%`
- stock_confluence_score: `29.88` / `weak`
- stock_alpha_score_v1: `0.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `30.5%`
- 60d_expected_return: `-1.2%`
- risk_reward_ratio: `0.5`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `33.59`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `372.81`
- nearest_resistance: `400.26`
- bounce_target_zone: `{"conservative": 392.02, "base": 392.02, "extended": 441.48, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 377.61, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.94`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `33.0%`
- secondary: `stock_failed_bounce` / `18.8%`
- risk: `stock_event_risk` / `12.8%`
- stock_confluence_score: `35.89` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `23.5%`
- 60d_expected_return: `-4.2%`
- risk_reward_ratio: `0.32`
- strongest_alert: `Stock Breakdown Warning` / `WARNING` / `70.42`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.03`
- primary_invalidation_level: `2.56`
- risk_scenario_activation_level: `2.56`
- trend_repair_confirmation_level: `4.03`
- breakout_level: `4.03`
- breakdown_level: `2.56`
- nearest_support: `2.70`
- nearest_resistance: `3.31`
- bounce_target_zone: `{"conservative": 3.13, "base": 3.13, "extended": 4.27, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.81, "critical_warning": 2.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `277.32`
- market_context: `risk_off_pressure`
- primary: `stock_trend_repair` / `23.3%`
- secondary: `stock_failed_bounce` / `23.3%`
- risk: `stock_downside_continuation` / `17.9%`
- stock_confluence_score: `48.89` / `mixed`
- stock_alpha_score_v1: `59.5` / `wait_for_confirmation`
- 20d_outperformance_probability: `74.1%`
- 60d_expected_return: `-0.0%`
- risk_reward_ratio: `0.72`
- strongest_alert: `Relative Strength Alert` / `WATCH` / `50.18`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `283.53`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `288.63`
- breakout_level: `283.53`
- breakdown_level: `225.43`
- nearest_support: `269.77`
- nearest_resistance: `283.53`
- bounce_target_zone: `{"conservative": 282.97, "base": 288.63, "extended": 291.08, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 272.79, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
