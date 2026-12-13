# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-13 22:00
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-13T12:14:24Z · https://github.com/AlphaC007/trump3fight/actions/runs/49108205649
- Most recent run #2: success (schedule) · 2026-12-13T03:38:47Z · https://github.com/AlphaC007/trump3fight/actions/runs/49062571406
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-13T12:14:31Z
- price_usd: 0.741621982253744
- top10_holder_pct: 87.619
- scenario_probabilities: Bull 0.4201, Base 0.4928, Stress 0.0871
- Probability drift: Bull -0.0598, Base +0.0741, Stress -0.0143

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
