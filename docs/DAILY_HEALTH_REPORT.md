# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-20 13:48
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-20T04:03:38Z · https://github.com/AlphaC007/trump3fight/actions/runs/50578754851
- Most recent run #2: success (schedule) · 2026-12-19T16:20:29Z · https://github.com/AlphaC007/trump3fight/actions/runs/50510341520
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-20T04:03:46Z
- price_usd: 0.7584602266925486
- top10_holder_pct: 87.0373
- scenario_probabilities: Bull 0.394, Base 0.4983, Stress 0.1077
- Probability drift: Bull -0.0262, Base +0.0055, Stress +0.0207

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
