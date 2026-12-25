# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-26 03:04
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-25T18:09:19Z · https://github.com/AlphaC007/trump3fight/actions/runs/51826918191
- Most recent run #2: success (schedule) · 2026-12-25T13:03:50Z · https://github.com/AlphaC007/trump3fight/actions/runs/51789377717
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-25T18:09:30Z
- price_usd: 0.7675383778861657
- top10_holder_pct: 86.9088
- scenario_probabilities: Bull 0.4159, Base 0.4937, Stress 0.0904
- Probability drift: Bull -0.0628, Base +0.0738, Stress -0.0110

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
