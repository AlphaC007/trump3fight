# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-26 14:53
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-26T04:59:52Z · https://github.com/AlphaC007/trump3fight/actions/runs/51899998340
- Most recent run #2: success (schedule) · 2026-12-25T18:09:19Z · https://github.com/AlphaC007/trump3fight/actions/runs/51826918191
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-26T05:00:02Z
- price_usd: 0.7589758564670677
- top10_holder_pct: 86.9231
- scenario_probabilities: Bull 0.4174, Base 0.4934, Stress 0.0892
- Probability drift: Bull +0.0015, Base -0.0003, Stress -0.0012

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
