# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-20 01:22
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-19T16:20:29Z · https://github.com/AlphaC007/trump3fight/actions/runs/50510341520
- Most recent run #2: success (schedule) · 2026-12-19T11:29:36Z · https://github.com/AlphaC007/trump3fight/actions/runs/50481901290
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-19T16:20:39Z
- price_usd: 0.7878555173821543
- top10_holder_pct: 86.9094
- scenario_probabilities: Bull 0.4202, Base 0.4928, Stress 0.087
- Probability drift: Bull -0.0593, Base +0.0737, Stress -0.0144

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
