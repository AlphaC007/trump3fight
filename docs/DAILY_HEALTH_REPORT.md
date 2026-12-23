# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-24 03:21
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-23T18:29:15Z · https://github.com/AlphaC007/trump3fight/actions/runs/51407101126
- Most recent run #2: success (schedule) · 2026-12-23T13:06:59Z · https://github.com/AlphaC007/trump3fight/actions/runs/51339680941
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-23T18:29:24Z
- price_usd: 0.7608140023111672
- top10_holder_pct: 86.8122
- scenario_probabilities: Bull 0.3996, Base 0.4971, Stress 0.1033
- Probability drift: Bull +0.0047, Base -0.0010, Stress -0.0037

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
