# Stock Prediction Report

Generated at: `2026-12-18T17:46:16.557186+00:00`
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
- current_price: `139.32`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `27.9%`
- secondary: `stock_failed_bounce` / `23.7%`
- risk: `stock_event_risk` / `13.9%`
- stock_confluence_score: `34.47` / `weak`
- stock_alpha_score_v1: `30.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `42.8%`
- 60d_expected_return: `-2.3%`
- risk_reward_ratio: `0.24`
- strongest_alert: `Relative Weakness Alert` / `WARNING` / `68.59`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `171.50`
- primary_invalidation_level: `118.25`
- risk_scenario_activation_level: `118.25`
- trend_repair_confirmation_level: `171.50`
- breakout_level: `171.50`
- breakdown_level: `118.25`
- nearest_support: `133.18`
- nearest_resistance: `148.52`
- bounce_target_zone: `{"conservative": 143.92, "base": 143.92, "extended": 177.64, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 135.87, "critical_warning": 118.25, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `390.86`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `25.0%`
- secondary: `stock_downside_continuation` / `18.0%`
- risk: `stock_event_risk` / `15.7%`
- stock_confluence_score: `43.75` / `weak`
- stock_alpha_score_v1: `17.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `44.8%`
- 60d_expected_return: `-0.9%`
- risk_reward_ratio: `0.57`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `25.73`
- historical_analog_support: `conflicting` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `430.50`
- primary_invalidation_level: `343.60`
- risk_scenario_activation_level: `343.60`
- trend_repair_confirmation_level: `430.50`
- breakout_level: `430.50`
- breakdown_level: `343.60`
- nearest_support: `376.42`
- nearest_resistance: `412.53`
- bounce_target_zone: `{"conservative": 401.69, "base": 401.69, "extended": 444.94, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 382.74, "critical_warning": 343.6, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `2.87`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `36.3%`
- secondary: `stock_failed_bounce` / `17.1%`
- risk: `stock_event_risk` / `12.2%`
- stock_confluence_score: `43.7` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `17.2%`
- 60d_expected_return: `-4.7%`
- risk_reward_ratio: `0.28`
- strongest_alert: `Stock Breakdown Warning` / `EXTREME` / `87.29`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `4.03`
- primary_invalidation_level: `2.56`
- risk_scenario_activation_level: `2.56`
- trend_repair_confirmation_level: `4.03`
- breakout_level: `4.03`
- breakdown_level: `2.56`
- nearest_support: `2.64`
- nearest_resistance: `3.20`
- bounce_target_zone: `{"conservative": 3.03, "base": 3.03, "extended": 4.25, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 2.74, "critical_warning": 2.56, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `274.60`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `25.0%`
- secondary: `stock_downside_continuation` / `17.9%`
- risk: `stock_event_risk` / `15.3%`
- stock_confluence_score: `52.78` / `mixed`
- stock_alpha_score_v1: `51.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `64.6%`
- 60d_expected_return: `-0.7%`
- risk_reward_ratio: `0.58`
- strongest_alert: `Relative Strength Alert` / `NO_ALERT` / `26.52`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `279.83`
- primary_invalidation_level: `225.43`
- risk_scenario_activation_level: `225.43`
- trend_repair_confirmation_level: `275.37`
- breakout_level: `279.83`
- breakdown_level: `225.43`
- nearest_support: `265.30`
- nearest_resistance: `275.37`
- bounce_target_zone: `{"conservative": 281.57, "base": 281.57, "extended": 284.67, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 269.36, "critical_warning": 225.43, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
