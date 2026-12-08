# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-08 19:30
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-08T10:13:42Z · https://github.com/AlphaC007/trump3fight/actions/runs/48037503164
- Most recent run #2: success (schedule) · 2026-12-08T01:01:25Z · https://github.com/AlphaC007/trump3fight/actions/runs/47958956268
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-08T10:13:50Z
- price_usd: 0.7569790040820148
- top10_holder_pct: 87.7178
- scenario_probabilities: Bull 0.4057, Base 0.4958, Stress 0.0985
- Probability drift: Bull +0.0026, Base -0.0006, Stress -0.0020

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
