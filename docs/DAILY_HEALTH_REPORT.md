# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-17 14:47
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-17T05:00:56Z · https://github.com/AlphaC007/trump3fight/actions/runs/49980182731
- Most recent run #2: success (schedule) · 2026-12-16T20:38:57Z · https://github.com/AlphaC007/trump3fight/actions/runs/49899408577
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-17T05:01:03Z
- price_usd: 0.8253527725755158
- top10_holder_pct: 87.8689
- scenario_probabilities: Bull 0.4152, Base 0.4938, Stress 0.091
- Probability drift: Bull +0.0046, Base -0.0010, Stress -0.0036

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
