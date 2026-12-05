# Stock Prediction Report

Generated at: `2026-12-05T20:33:15.367490+00:00`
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
- current_price: `138.81`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `31.7%`
- secondary: `stock_failed_bounce` / `21.4%`
- risk: `stock_event_risk` / `14.2%`
- stock_confluence_score: `44.45` / `weak`
- stock_alpha_score_v1: `25.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `28.4%`
- 60d_expected_return: `-4.4%`
- risk_reward_ratio: `0.4`
- strongest_alert: `Stock Breakdown Warning` / `WARNING` / `70.69`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `194.90`
- primary_invalidation_level: `124.50`
- risk_scenario_activation_level: `124.48`
- trend_repair_confirmation_level: `194.90`
- breakout_level: `194.90`
- breakdown_level: `124.48`
- nearest_support: `128.39`
- nearest_resistance: `154.44`
- bounce_target_zone: `{"conservative": 146.62, "base": 146.62, "extended": 205.32, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 132.95, "critical_warning": 124.5, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `410.65`
- market_context: `risk_off_pressure`
- primary: `stock_trend_repair` / `24.5%`
- secondary: `stock_failed_bounce` / `22.4%`
- risk: `stock_downside_continuation` / `16.1%`
- stock_confluence_score: `48.87` / `mixed`
- stock_alpha_score_v1: `20.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `60.9%`
- 60d_expected_return: `0.1%`
- risk_reward_ratio: `0.74`
- strongest_alert: `Relative Strength Alert` / `WARNING` / `67.5`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `344.33`
- risk_scenario_activation_level: `344.33`
- trend_repair_confirmation_level: `433.66`
- breakout_level: `430.50`
- breakdown_level: `344.33`
- nearest_support: `395.30`
- nearest_resistance: `430.50`
- bounce_target_zone: `{"conservative": 422.16, "base": 433.66, "extended": 445.85, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 401.44, "critical_warning": 344.33, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.56`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `34.2%`
- secondary: `stock_failed_bounce` / `17.6%`
- risk: `stock_event_risk` / `12.8%`
- stock_confluence_score: `45.29` / `mixed`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `21.8%`
- 60d_expected_return: `-4.5%`
- risk_reward_ratio: `0.33`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `83.88`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.60`
- primary_invalidation_level: `2.97`
- risk_scenario_activation_level: `2.97`
- trend_repair_confirmation_level: `5.60`
- breakout_level: `5.60`
- breakdown_level: `2.97`
- nearest_support: `3.26`
- nearest_resistance: `4.00`
- bounce_target_zone: `{"conservative": 3.78, "base": 3.78, "extended": 5.9, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 3.39, "critical_warning": 2.97, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `248.05`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `23.5%`
- secondary: `stock_downside_continuation` / `21.3%`
- risk: `stock_event_risk` / `12.6%`
- stock_confluence_score: `37.65` / `weak`
- stock_alpha_score_v1: `31.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `53.9%`
- 60d_expected_return: `-1.1%`
- risk_reward_ratio: `0.58`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `25.26`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.53`
- risk_scenario_activation_level: `230.53`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `230.53`
- nearest_support: `238.05`
- nearest_resistance: `263.05`
- bounce_target_zone: `{"conservative": 255.55, "base": 255.55, "extended": 294.97, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 242.42, "critical_warning": 230.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
