# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-19 13:51
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-19T04:22:21Z · https://github.com/AlphaC007/trump3fight/actions/runs/50442873528
- Most recent run #2: success (schedule) · 2026-12-18T17:11:51Z · https://github.com/AlphaC007/trump3fight/actions/runs/50346560072
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-19T04:22:30Z
- price_usd: 0.7889303131896112
- top10_holder_pct: 87.9242
- scenario_probabilities: Bull 0.4783, Base 0.4203, Stress 0.1014
- Probability drift: Bull -0.0080, Base +0.0077, Stress +0.0003

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
