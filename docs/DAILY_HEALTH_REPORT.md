# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-28 15:37
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-28T05:16:12Z · https://github.com/AlphaC007/trump3fight/actions/runs/52230210010
- Most recent run #2: success (schedule) · 2026-12-27T17:39:52Z · https://github.com/AlphaC007/trump3fight/actions/runs/52146531628
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-28T05:16:25Z
- price_usd: 0.7264285418113616
- top10_holder_pct: 86.933
- scenario_probabilities: Bull 0.4848, Base 0.414, Stress 0.1012
- Probability drift: Bull +0.0055, Base -0.0053, Stress -0.0002

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
