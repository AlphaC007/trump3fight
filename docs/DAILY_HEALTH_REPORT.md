# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-28 02:15
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-27T17:39:52Z · https://github.com/AlphaC007/trump3fight/actions/runs/52146531628
- Most recent run #2: success (schedule) · 2026-12-27T12:40:52Z · https://github.com/AlphaC007/trump3fight/actions/runs/52110015117
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-27T17:40:16Z
- price_usd: 0.7492292562782615
- top10_holder_pct: 86.8037
- scenario_probabilities: Bull 0.4793, Base 0.4193, Stress 0.1014
- Probability drift: Bull -0.0024, Base +0.0023, Stress +0.0001

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
