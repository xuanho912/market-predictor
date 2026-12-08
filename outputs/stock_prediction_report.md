# Stock Prediction Report

Generated at: `2026-12-08T14:56:09.810091+00:00`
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
- current_price: `131.96`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `31.8%`
- secondary: `stock_failed_bounce` / `23.8%`
- risk: `stock_event_risk` / `13.7%`
- stock_confluence_score: `37.73` / `weak`
- stock_alpha_score_v1: `25.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `30.6%`
- 60d_expected_return: `-5.1%`
- risk_reward_ratio: `0.37`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `74.62`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `177.54`
- primary_invalidation_level: `123.56`
- risk_scenario_activation_level: `117.75`
- trend_repair_confirmation_level: `177.54`
- breakout_level: `177.54`
- breakdown_level: `117.75`
- nearest_support: `124.50`
- nearest_resistance: `147.46`
- bounce_target_zone: `{"conservative": 139.71, "base": 139.71, "extended": 187.87, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 126.15, "critical_warning": 123.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `360.25`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `29.4%`
- secondary: `stock_downside_continuation` / `19.8%`
- risk: `stock_event_risk` / `14.6%`
- stock_confluence_score: `37.62` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `37.5%`
- 60d_expected_return: `-2.0%`
- risk_reward_ratio: `0.51`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `35.82`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `344.33`
- risk_scenario_activation_level: `335.55`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `335.55`
- nearest_support: `344.33`
- nearest_resistance: `387.20`
- bounce_target_zone: `{"conservative": 373.72, "base": 373.72, "extended": 448.46, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 350.15, "critical_warning": 344.33, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.17`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `37.0%`
- secondary: `stock_failed_bounce` / `22.3%`
- risk: `stock_event_risk` / `12.6%`
- stock_confluence_score: `37.3` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `8.1%`
- 60d_expected_return: `-6.8%`
- risk_reward_ratio: `0.27`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `94.55`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.54`
- primary_invalidation_level: `2.94`
- risk_scenario_activation_level: `2.78`
- trend_repair_confirmation_level: `5.54`
- breakout_level: `5.54`
- breakdown_level: `2.78`
- nearest_support: `2.97`
- nearest_resistance: `3.59`
- bounce_target_zone: `{"conservative": 3.38, "base": 3.38, "extended": 5.82, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 3.01, "critical_warning": 2.94, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `243.50`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `28.5%`
- secondary: `stock_failed_bounce` / `25.1%`
- risk: `stock_event_risk` / `10.7%`
- stock_confluence_score: `29.33` / `weak`
- stock_alpha_score_v1: `27.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `42.5%`
- 60d_expected_return: `-2.1%`
- risk_reward_ratio: `0.48`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `37.76`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.53`
- risk_scenario_activation_level: `230.30`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `230.30`
- nearest_support: `233.90`
- nearest_resistance: `257.90`
- bounce_target_zone: `{"conservative": 250.7, "base": 250.7, "extended": 294.57, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 238.1, "critical_warning": 230.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
