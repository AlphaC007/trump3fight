# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-09 20:11
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-09T10:15:11Z · https://github.com/AlphaC007/trump3fight/actions/runs/48279194219
- Most recent run #2: success (schedule) · 2026-12-08T22:53:16Z · https://github.com/AlphaC007/trump3fight/actions/runs/48181103744
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-09T10:15:18Z
- price_usd: 0.7446690410975293
- top10_holder_pct: 87.6822
- scenario_probabilities: Bull 0.4791, Base 0.4195, Stress 0.1014
- Probability drift: Bull +0.0626, Base -0.0741, Stress +0.0115

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
