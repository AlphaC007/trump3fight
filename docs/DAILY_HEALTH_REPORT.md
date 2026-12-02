# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-02 19:21
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-02T09:52:57Z · https://github.com/AlphaC007/trump3fight/actions/runs/46855471813
- Most recent run #2: success (schedule) · 2026-12-02T01:14:16Z · https://github.com/AlphaC007/trump3fight/actions/runs/46785580366
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-02T09:53:03Z
- price_usd: 0.805250341714182
- top10_holder_pct: 88.0225
- scenario_probabilities: Bull 0.4132, Base 0.4942, Stress 0.0926
- Probability drift: Bull +0.0022, Base -0.0005, Stress -0.0017

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
