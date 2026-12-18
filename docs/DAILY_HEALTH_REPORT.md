# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-19 01:54
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-18T17:11:51Z · https://github.com/AlphaC007/trump3fight/actions/runs/50346560072
- Most recent run #2: success (schedule) · 2026-12-18T11:59:05Z · https://github.com/AlphaC007/trump3fight/actions/runs/50290613723
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-18T17:12:07Z
- price_usd: 0.7576591529423113
- top10_holder_pct: 87.817
- scenario_probabilities: Bull 0.4863, Base 0.4126, Stress 0.1011
- Probability drift: Bull -0.0178, Base -0.0040, Stress +0.0218

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
