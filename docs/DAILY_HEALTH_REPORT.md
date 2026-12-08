# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-08 10:38
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-08T01:01:25Z · https://github.com/AlphaC007/trump3fight/actions/runs/47958956268
- Most recent run #2: success (schedule) · 2026-12-07T18:29:00Z · https://github.com/AlphaC007/trump3fight/actions/runs/47891137500
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-08T01:01:33Z
- price_usd: 0.7441470819674041
- top10_holder_pct: 87.6765
- scenario_probabilities: Bull 0.4031, Base 0.4964, Stress 0.1005
- Probability drift: Bull -0.0021, Base +0.0005, Stress +0.0016

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
