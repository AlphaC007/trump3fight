# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-16 14:08
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-16T05:26:52Z · https://github.com/AlphaC007/trump3fight/actions/runs/49726509865
- Most recent run #2: success (schedule) · 2026-12-16T01:54:48Z · https://github.com/AlphaC007/trump3fight/actions/runs/49696866759
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-16T05:27:06Z
- price_usd: 0.8161936457497029
- top10_holder_pct: 87.886
- scenario_probabilities: Bull 0.4072, Base 0.4955, Stress 0.0973
- Probability drift: Bull -0.0072, Base +0.0015, Stress +0.0057

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
