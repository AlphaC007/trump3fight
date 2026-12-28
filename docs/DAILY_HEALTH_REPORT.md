# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-29 07:03
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-28T21:51:43Z · https://github.com/AlphaC007/trump3fight/actions/runs/52393212581
- Most recent run #2: success (schedule) · 2026-12-28T15:37:18Z · https://github.com/AlphaC007/trump3fight/actions/runs/52327752201
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-28T21:52:14Z
- price_usd: 0.7586229542768569
- top10_holder_pct: 86.9315
- scenario_probabilities: Bull 0.4012, Base 0.4968, Stress 0.102
- Probability drift: Bull -0.0794, Base +0.0788, Stress +0.0006

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
