# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-21 14:40
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-21T04:36:05Z · https://github.com/AlphaC007/trump3fight/actions/runs/50729228970
- Most recent run #2: success (schedule) · 2026-12-20T16:35:36Z · https://github.com/AlphaC007/trump3fight/actions/runs/50651163283
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-21T04:36:26Z
- price_usd: 0.7488944547514307
- top10_holder_pct: 87.0439
- scenario_probabilities: Bull 0.4795, Base 0.4191, Stress 0.1014
- Probability drift: Bull -0.0037, Base +0.0036, Stress +0.0001

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
