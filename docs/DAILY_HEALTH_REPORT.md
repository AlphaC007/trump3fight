# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-02 00:52
- Executive Summary: Core pipeline available; current risk assessment is [Under Pressure].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-01T14:55:48Z · https://github.com/AlphaC007/trump3fight/actions/runs/46673048411
- Most recent run #2: success (schedule) · 2026-12-01T00:45:07Z · https://github.com/AlphaC007/trump3fight/actions/runs/46547753239
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-01T14:55:57Z
- price_usd: 0.8791121488054979
- top10_holder_pct: 88.0536
- scenario_probabilities: Bull 0.3809, Base 0.4937, Stress 0.1254
- Probability drift: Bull -0.0255, Base -0.0020, Stress +0.0275

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Under Pressure]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
