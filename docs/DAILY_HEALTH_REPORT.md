# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-27 01:52
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-26T17:11:27Z · https://github.com/AlphaC007/trump3fight/actions/runs/51980594296
- Most recent run #2: success (schedule) · 2026-12-26T12:27:11Z · https://github.com/AlphaC007/trump3fight/actions/runs/51947604602
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-26T17:11:37Z
- price_usd: 0.7494680531761688
- top10_holder_pct: 86.7991
- scenario_probabilities: Bull 0.4803, Base 0.4183, Stress 0.1014
- Probability drift: Bull +0.0658, Base -0.0757, Stress +0.0099

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
