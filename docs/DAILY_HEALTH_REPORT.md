# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-16 19:59
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-16T11:18:44Z · https://github.com/AlphaC007/trump3fight/actions/runs/49784270249
- Most recent run #2: success (schedule) · 2026-12-16T05:26:52Z · https://github.com/AlphaC007/trump3fight/actions/runs/49726509865
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-16T11:18:51Z
- price_usd: 0.8113494789331948
- top10_holder_pct: 87.8427
- scenario_probabilities: Bull 0.4091, Base 0.4951, Stress 0.0958
- Probability drift: Bull +0.0019, Base -0.0004, Stress -0.0015

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
