# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-25 03:16
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-24T18:08:02Z · https://github.com/AlphaC007/trump3fight/actions/runs/51640732432
- Most recent run #2: success (schedule) · 2026-12-24T13:15:14Z · https://github.com/AlphaC007/trump3fight/actions/runs/51592643047
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-24T18:08:12Z
- price_usd: 0.7677591756207977
- top10_holder_pct: 86.8347
- scenario_probabilities: Bull 0.4852, Base 0.4136, Stress 0.1012
- Probability drift: Bull -0.0003, Base +0.0003, Stress +0.0000

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
