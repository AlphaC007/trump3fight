# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-23 14:47
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-23T05:13:07Z · https://github.com/AlphaC007/trump3fight/actions/runs/51254082678
- Most recent run #2: success (schedule) · 2026-12-22T18:34:51Z · https://github.com/AlphaC007/trump3fight/actions/runs/51137700922
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-23T05:13:18Z
- price_usd: 0.7503906520181316
- top10_holder_pct: 86.9685
- scenario_probabilities: Bull 0.4043, Base 0.4961, Stress 0.0996
- Probability drift: Bull +0.0225, Base -0.0027, Stress -0.0198

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
