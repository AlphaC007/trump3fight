# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-30 15:30
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-30T05:28:14Z · https://github.com/AlphaC007/trump3fight/actions/runs/52686951422
- Most recent run #2: success (schedule) · 2026-12-29T19:28:14Z · https://github.com/AlphaC007/trump3fight/actions/runs/52596594969
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-30T05:28:27Z
- price_usd: 0.7640083164194131
- top10_holder_pct: 86.9815
- scenario_probabilities: Bull 0.4834, Base 0.4154, Stress 0.1012
- Probability drift: Bull +0.0777, Base -0.0804, Stress +0.0027

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
