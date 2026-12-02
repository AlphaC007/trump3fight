# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-03 06:15
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-02T20:38:56Z · https://github.com/AlphaC007/trump3fight/actions/runs/46965649455
- Most recent run #2: success (schedule) · 2026-12-02T09:52:57Z · https://github.com/AlphaC007/trump3fight/actions/runs/46855471813
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-02T20:39:04Z
- price_usd: 0.7870376194043129
- top10_holder_pct: 88.0165
- scenario_probabilities: Bull 0.419, Base 0.493, Stress 0.088
- Probability drift: Bull +0.0058, Base -0.0012, Stress -0.0046

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
