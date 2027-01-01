# System Health & Data Inspection Report

- Date (UTC+8): 2027-01-01 15:47
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2027-01-01T05:50:38Z · https://github.com/AlphaC007/trump3fight/actions/runs/53096812695
- Most recent run #2: success (schedule) · 2026-12-31T19:19:25Z · https://github.com/AlphaC007/trump3fight/actions/runs/53024193779
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2027-01-01T05:50:44Z
- price_usd: 0.742408087038209
- top10_holder_pct: 87.0509
- scenario_probabilities: Bull 0.4197, Base 0.4929, Stress 0.0874
- Probability drift: Bull -0.0646, Base +0.0784, Stress -0.0138

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
