# Stock Prediction Report

Generated at: `2026-12-19T00:53:27.169955+00:00`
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
- current_price: `141.22`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `27.1%`
- secondary: `stock_failed_bounce` / `23.9%`
- risk: `stock_event_risk` / `14.0%`
- stock_confluence_score: `36.64` / `weak`
- stock_alpha_score_v1: `28.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `42.7%`
- 60d_expected_return: `-2.3%`
- risk_reward_ratio: `0.24`
- strongest_alert: `Relative Weakness Alert` / `WARNING` / `65.23`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `118.25`
- nearest_support: `134.98`
- nearest_resistance: `150.58`
- bounce_target_zone: `{"conservative": 145.9, "base": 145.9, "extended": 177.74, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 137.71, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `393.33`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.8%`
- secondary: `stock_downside_continuation` / `17.1%`
- risk: `stock_event_risk` / `14.9%`
- stock_confluence_score: `48.93` / `mixed`
- stock_alpha_score_v1: `22.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `47.0%`
- 60d_expected_return: `-0.4%`
- risk_reward_ratio: `0.65`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `24.16`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `378.87`
- nearest_resistance: `415.02`
- bounce_target_zone: `{"conservative": 404.17, "base": 404.17, "extended": 444.96, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 385.2, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.10`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.6%`
- secondary: `stock_bounce` / `17.6%`
- risk: `stock_failed_bounce` / `17.5%`
- stock_confluence_score: `42.66` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `22.3%`
- 60d_expected_return: `-3.5%`
- risk_reward_ratio: `0.33`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `75.82`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.03`
- primary_invalidation_level: `2.56`
- risk_scenario_activation_level: `2.56`
- trend_repair_confirmation_level: `4.03`
- breakout_level: `4.03`
- breakdown_level: `2.56`
- nearest_support: `2.86`
- nearest_resistance: `3.46`
- bounce_target_zone: `{"conservative": 3.28, "base": 3.28, "extended": 4.27, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.96, "critical_warning": 2.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `273.67`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.8%`
- secondary: `stock_trend_repair` / `18.6%`
- risk: `stock_downside_continuation` / `17.1%`
- stock_confluence_score: `60.12` / `moderate`
- stock_alpha_score_v1: `61.5` / `wait_for_confirmation`
- 20d_outperformance_probability: `68.2%`
- 60d_expected_return: `-0.4%`
- risk_reward_ratio: `0.65`
- strongest_alert: `Relative Strength Alert` / `NO_ALERT` / `24.56`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `278.90`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `275.37`
- breakout_level: `278.90`
- breakdown_level: `225.43`
- nearest_support: `264.37`
- nearest_resistance: `275.37`
- bounce_target_zone: `{"conservative": 280.64, "base": 280.64, "extended": 284.67, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 268.09, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
