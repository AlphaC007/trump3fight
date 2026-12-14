# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-14 23:03
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-14T13:00:52Z · https://github.com/AlphaC007/trump3fight/actions/runs/49292091559
- Most recent run #2: success (schedule) · 2026-12-14T02:59:53Z · https://github.com/AlphaC007/trump3fight/actions/runs/49202205372
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-14T13:00:58Z
- price_usd: 0.8102620084773808
- top10_holder_pct: 87.8413
- scenario_probabilities: Bull 0.3945, Base 0.4981, Stress 0.1074
- Probability drift: Bull -0.0853, Base +0.0793, Stress +0.0060

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
