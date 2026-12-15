# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-15 18:21
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-15T09:14:51Z · https://github.com/AlphaC007/trump3fight/actions/runs/49505591825
- Most recent run #2: success (schedule) · 2026-12-15T00:34:21Z · https://github.com/AlphaC007/trump3fight/actions/runs/49430277872
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-15T09:14:58Z
- price_usd: 0.7425255981766944
- top10_holder_pct: 87.8198
- scenario_probabilities: Bull 0.4124, Base 0.4944, Stress 0.0932
- Probability drift: Bull +0.0079, Base -0.0017, Stress -0.0062

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
