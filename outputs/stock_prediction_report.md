# Stock Prediction Report

Generated at: `2026-12-01T21:59:34.880452+00:00`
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
- current_price: `156.67`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `30.3%`
- secondary: `stock_failed_bounce` / `21.1%`
- risk: `stock_event_risk` / `14.7%`
- stock_confluence_score: `38.78` / `weak`
- stock_alpha_score_v1: `23.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `30.7%`
- 60d_expected_return: `-3.9%`
- risk_reward_ratio: `0.49`
- strongest_alert: `Stock Breakdown Warning` / `WATCH` / `56.8`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `209.14`
- primary_invalidation_level: `124.50`
- risk_scenario_activation_level: `124.50`
- trend_repair_confirmation_level: `209.14`
- breakout_level: `209.14`
- breakdown_level: `124.50`
- nearest_support: `145.25`
- nearest_resistance: `173.79`
- bounce_target_zone: `{"conservative": 165.23, "base": 165.23, "extended": 220.56, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 150.25, "critical_warning": 124.5, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `424.46`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.4%`
- secondary: `stock_trend_repair` / `19.0%`
- risk: `stock_downside_continuation` / `17.5%`
- stock_confluence_score: `52.43` / `mixed`
- stock_alpha_score_v1: `19.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `51.2%`
- 60d_expected_return: `-0.6%`
- risk_reward_ratio: `0.61`
- strongest_alert: `Relative Strength Alert` / `WATCH` / `46.73`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `433.38`
- primary_invalidation_level: `338.15`
- risk_scenario_activation_level: `338.15`
- trend_repair_confirmation_level: `425.66`
- breakout_level: `433.38`
- breakdown_level: `338.15`
- nearest_support: `408.60`
- nearest_resistance: `425.66`
- bounce_target_zone: `{"conservative": 436.35, "base": 436.35, "extended": 441.52, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 414.95, "critical_warning": 338.15, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.85`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `36.6%`
- secondary: `stock_failed_bounce` / `17.0%`
- risk: `stock_event_risk` / `12.2%`
- stock_confluence_score: `39.31` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `16.6%`
- 60d_expected_return: `-4.7%`
- risk_reward_ratio: `0.29`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `82.24`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.64`
- primary_invalidation_level: `2.97`
- risk_scenario_activation_level: `2.97`
- trend_repair_confirmation_level: `5.64`
- breakout_level: `5.64`
- breakdown_level: `2.97`
- nearest_support: `3.54`
- nearest_resistance: `4.31`
- bounce_target_zone: `{"conservative": 4.08, "base": 4.08, "extended": 5.95, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 3.68, "critical_warning": 2.97, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `253.43`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `25.0%`
- secondary: `stock_downside_continuation` / `23.8%`
- risk: `stock_event_risk` / `11.6%`
- stock_confluence_score: `35.28` / `weak`
- stock_alpha_score_v1: `31.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `50.8%`
- 60d_expected_return: `-1.6%`
- risk_reward_ratio: `0.5`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `31.15`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.53`
- risk_scenario_activation_level: `230.53`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `230.53`
- nearest_support: `243.79`
- nearest_resistance: `267.89`
- bounce_target_zone: `{"conservative": 260.66, "base": 260.66, "extended": 294.61, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 248.01, "critical_warning": 230.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
