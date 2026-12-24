# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-24 14:55
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-24T05:19:15Z · https://github.com/AlphaC007/trump3fight/actions/runs/51516621890
- Most recent run #2: success (schedule) · 2026-12-23T18:29:15Z · https://github.com/AlphaC007/trump3fight/actions/runs/51407101126
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-24T05:19:25Z
- price_usd: 0.7575293517058632
- top10_holder_pct: 86.9402
- scenario_probabilities: Bull 0.4178, Base 0.4933, Stress 0.0889
- Probability drift: Bull +0.0182, Base -0.0038, Stress -0.0144

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
