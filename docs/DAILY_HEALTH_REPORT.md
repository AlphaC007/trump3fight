# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-21 01:31
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-20T16:35:36Z · https://github.com/AlphaC007/trump3fight/actions/runs/50651163283
- Most recent run #2: success (schedule) · 2026-12-20T11:39:14Z · https://github.com/AlphaC007/trump3fight/actions/runs/50620249279
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-20T16:35:45Z
- price_usd: 0.7512921902362111
- top10_holder_pct: 86.9217
- scenario_probabilities: Bull 0.4832, Base 0.4155, Stress 0.1013
- Probability drift: Bull +0.0743, Base -0.0797, Stress +0.0054

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
