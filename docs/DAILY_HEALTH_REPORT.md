# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-31 03:56
- Executive Summary: Core pipeline available; current risk assessment is [Under Pressure].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-30T18:54:34Z · https://github.com/AlphaC007/trump3fight/actions/runs/52817737808
- Most recent run #2: success (schedule) · 2026-12-30T13:40:47Z · https://github.com/AlphaC007/trump3fight/actions/runs/52761936541
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-30T18:54:46Z
- price_usd: 0.7572050035989192
- top10_holder_pct: 86.9469
- scenario_probabilities: Bull 0.3642, Base 0.4933, Stress 0.1425
- Probability drift: Bull -0.1204, Base +0.0791, Stress +0.0413

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Under Pressure]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
