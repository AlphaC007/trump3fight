# System Health & Data Inspection Report

- Date (UTC+8): 2026-11-30 04:59
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-11-29T19:45:57Z · https://github.com/AlphaC007/trump3fight/actions/runs/46302711487
- Most recent run #2: success (schedule) · 2026-11-29T15:04:17Z · https://github.com/AlphaC007/trump3fight/actions/runs/46276300845
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-11-29T19:46:04Z
- price_usd: 0.7267042469115413
- top10_holder_pct: 87.8922
- scenario_probabilities: Bull 0.485, Base 0.4138, Stress 0.1012
- Probability drift: Bull +0.0020, Base -0.0019, Stress -0.0001

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
