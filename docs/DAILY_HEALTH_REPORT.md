# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-12 14:11
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-12T04:53:53Z · https://github.com/AlphaC007/trump3fight/actions/runs/48933244911
- Most recent run #2: success (schedule) · 2026-12-11T22:53:00Z · https://github.com/AlphaC007/trump3fight/actions/runs/48893019322
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-12T04:54:02Z
- price_usd: 0.7535659805541391
- top10_holder_pct: 87.7195
- scenario_probabilities: Bull 0.4792, Base 0.4194, Stress 0.1014
- Probability drift: Bull -0.0010, Base +0.0010, Stress +0.0000

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
