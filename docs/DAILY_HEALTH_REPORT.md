# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-31 15:34
- Executive Summary: Core pipeline available; current risk assessment is [Under Pressure].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-31T05:29:30Z · https://github.com/AlphaC007/trump3fight/actions/runs/52908865527
- Most recent run #2: success (schedule) · 2026-12-30T18:54:34Z · https://github.com/AlphaC007/trump3fight/actions/runs/52817737808
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-31T05:29:59Z
- price_usd: 0.7742369727090509
- top10_holder_pct: 86.9893
- scenario_probabilities: Bull 0.3655, Base 0.4937, Stress 0.1408
- Probability drift: Bull +0.0013, Base +0.0004, Stress -0.0017

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Under Pressure]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
