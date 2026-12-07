# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-07 17:16
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-07T06:54:49Z · https://github.com/AlphaC007/trump3fight/actions/runs/47767553219
- Most recent run #2: success (schedule) · 2026-12-06T19:43:50Z · https://github.com/AlphaC007/trump3fight/actions/runs/47693219369
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-07T06:54:56Z
- price_usd: 0.7440033572459531
- top10_holder_pct: 88.1831
- scenario_probabilities: Bull 0.4072, Base 0.4955, Stress 0.0973
- Probability drift: Bull -0.0001, Base +0.0000, Stress +0.0001

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
