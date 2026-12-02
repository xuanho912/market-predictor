# Stock Prediction Report

Generated at: `2026-12-02T22:48:49.106553+00:00`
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
- current_price: `151.72`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `32.3%`
- secondary: `stock_failed_bounce` / `19.6%`
- risk: `stock_event_risk` / `14.6%`
- stock_confluence_score: `38.51` / `weak`
- stock_alpha_score_v1: `23.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `28.3%`
- 60d_expected_return: `-4.2%`
- risk_reward_ratio: `0.47`
- strongest_alert: `Stock Breakdown Warning` / `WARNING` / `61.41`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `206.79`
- primary_invalidation_level: `124.50`
- risk_scenario_activation_level: `124.50`
- trend_repair_confirmation_level: `206.79`
- breakout_level: `206.79`
- breakdown_level: `124.50`
- nearest_support: `140.37`
- nearest_resistance: `168.74`
- bounce_target_zone: `{"conservative": 160.23, "base": 160.23, "extended": 218.14, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 145.34, "critical_warning": 124.5, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### TSLA

- company_name: `Tesla Inc`
- status: `available`
- current_price: `424.59`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.3%`
- secondary: `stock_trend_repair` / `19.6%`
- risk: `stock_downside_continuation` / `17.4%`
- stock_confluence_score: `53.16` / `mixed`
- stock_alpha_score_v1: `17.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `52.5%`
- 60d_expected_return: `-0.5%`
- risk_reward_ratio: `0.62`
- strongest_alert: `Relative Strength Alert` / `WATCH` / `48.15`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `433.41`
- primary_invalidation_level: `338.15`
- risk_scenario_activation_level: `338.15`
- trend_repair_confirmation_level: `427.86`
- breakout_level: `433.41`
- breakdown_level: `338.15`
- nearest_support: `408.92`
- nearest_resistance: `427.86`
- bounce_target_zone: `{"conservative": 436.34, "base": 436.34, "extended": 443.53, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 415.19, "critical_warning": 338.15, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### SMR

- company_name: `Nuscale Power Corp`
- status: `available`
- current_price: `3.84`
- market_context: `risk_off_pressure`
- primary: `stock_downside_continuation` / `34.9%`
- secondary: `stock_failed_bounce` / `18.0%`
- risk: `stock_event_risk` / `14.4%`
- stock_confluence_score: `41.22` / `weak`
- stock_alpha_score_v1: `0` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `16.0%`
- 60d_expected_return: `-4.7%`
- risk_reward_ratio: `0.27`
- strongest_alert: `Stock Breakdown Warning` / `HIGH_CONVICTION` / `79.42`
- historical_analog_support: `supportive` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `5.64`
- primary_invalidation_level: `2.97`
- risk_scenario_activation_level: `2.97`
- trend_repair_confirmation_level: `5.64`
- breakout_level: `5.64`
- breakdown_level: `2.97`
- nearest_support: `3.54`
- nearest_resistance: `4.29`
- bounce_target_zone: `{"conservative": 4.06, "base": 4.06, "extended": 5.94, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 3.67, "critical_warning": 2.97, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`

### CEG

- company_name: `Constellation Energy Corp`
- status: `available`
- current_price: `261.14`
- market_context: `risk_off_pressure`
- primary: `stock_failed_bounce` / `24.2%`
- secondary: `stock_downside_continuation` / `20.3%`
- risk: `stock_event_risk` / `12.6%`
- stock_confluence_score: `35.88` / `weak`
- stock_alpha_score_v1: `31.5` / `weak_or_no_alpha_edge`
- 20d_outperformance_probability: `51.6%`
- 60d_expected_return: `-1.2%`
- risk_reward_ratio: `0.52`
- strongest_alert: `Stock Failed Bounce Risk` / `NO_ALERT` / `30.45`
- historical_analog_support: `weak` / samples `10`
- validation_status: `not_yet_validated`

- primary_confirmation_level: `284.97`
- primary_invalidation_level: `230.53`
- risk_scenario_activation_level: `230.53`
- trend_repair_confirmation_level: `284.97`
- breakout_level: `284.97`
- breakdown_level: `230.53`
- nearest_support: `251.38`
- nearest_resistance: `275.78`
- bounce_target_zone: `{"conservative": 268.46, "base": 268.46, "extended": 294.73, "source": "scenario_path + atr + recent_resistance", "meaning": "概率反抽情景参考区间，不是目标价承诺。", "not_trading_instruction": true}`
- failed_bounce_warning_zone: `{"first_warning": 255.65, "critical_warning": 230.53, "source": "risk_path + atr + recent_support", "meaning": "跌入该区间说明失败反抽风险上升。", "not_trading_instruction": true}`
