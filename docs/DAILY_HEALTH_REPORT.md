# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-11 23:57
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-11T14:05:47Z · https://github.com/AlphaC007/trump3fight/actions/runs/48798684116
- Most recent run #2: success (schedule) · 2026-12-11T05:03:30Z · https://github.com/AlphaC007/trump3fight/actions/runs/48717804621
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-11T14:05:54Z
- price_usd: 0.7485744937760045
- top10_holder_pct: 87.6378
- scenario_probabilities: Bull 0.4804, Base 0.4182, Stress 0.1014
- Probability drift: Bull +0.0000, Base +0.0000, Stress +0.0000

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
