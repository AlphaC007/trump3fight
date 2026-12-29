# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-29 15:49
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-29T06:21:26Z · https://github.com/AlphaC007/trump3fight/actions/runs/52463657274
- Most recent run #2: success (schedule) · 2026-12-28T21:51:43Z · https://github.com/AlphaC007/trump3fight/actions/runs/52393212581
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-29T06:21:42Z
- price_usd: 0.7588053300996237
- top10_holder_pct: 86.9468
- scenario_probabilities: Bull 0.3919, Base 0.4987, Stress 0.1094
- Probability drift: Bull -0.0093, Base +0.0019, Stress +0.0074

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
