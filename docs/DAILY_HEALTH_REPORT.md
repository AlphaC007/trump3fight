# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-09 07:48
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-08T22:53:16Z · https://github.com/AlphaC007/trump3fight/actions/runs/48181103744
- Most recent run #2: success (schedule) · 2026-12-08T17:40:30Z · https://github.com/AlphaC007/trump3fight/actions/runs/48121108631
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-08T22:53:22Z
- price_usd: 0.739261991159361
- top10_holder_pct: 87.6203
- scenario_probabilities: Bull 0.4165, Base 0.4936, Stress 0.0899
- Probability drift: Bull +0.0073, Base -0.0014, Stress -0.0059

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
