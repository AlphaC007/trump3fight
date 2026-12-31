# System Health & Data Inspection Report

- Date (UTC+8): 2027-01-01 04:16
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-31T19:19:25Z · https://github.com/AlphaC007/trump3fight/actions/runs/53024193779
- Most recent run #2: success (schedule) · 2026-12-31T13:54:23Z · https://github.com/AlphaC007/trump3fight/actions/runs/52976844137
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-31T19:19:31Z
- price_usd: 0.724783231402024
- top10_holder_pct: 87.0072
- scenario_probabilities: Bull 0.4843, Base 0.4145, Stress 0.1012
- Probability drift: Bull +0.1095, Base -0.0822, Stress -0.0273

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
