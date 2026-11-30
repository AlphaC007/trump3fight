# System Health & Data Inspection Report

- Date (UTC+8): 2026-11-30 17:17
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-11-30T06:54:52Z · https://github.com/AlphaC007/trump3fight/actions/runs/46369768644
- Most recent run #2: success (schedule) · 2026-11-29T19:45:57Z · https://github.com/AlphaC007/trump3fight/actions/runs/46302711487
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-11-30T06:54:58Z
- price_usd: 0.7047842108765255
- top10_holder_pct: 87.7526
- scenario_probabilities: Bull 0.486, Base 0.4129, Stress 0.1011
- Probability drift: Bull +0.0010, Base -0.0009, Stress -0.0001

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
