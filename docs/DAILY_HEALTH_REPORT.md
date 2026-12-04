# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-04 09:37
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-04T00:14:47Z · https://github.com/AlphaC007/trump3fight/actions/runs/47234604245
- Most recent run #2: success (schedule) · 2026-12-03T14:15:18Z · https://github.com/AlphaC007/trump3fight/actions/runs/47124567169
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-04T00:14:53Z
- price_usd: 0.8219987261036673
- top10_holder_pct: 87.8911
- scenario_probabilities: Bull 0.4056, Base 0.4958, Stress 0.0986
- Probability drift: Bull +0.0026, Base -0.0006, Stress -0.0020

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
