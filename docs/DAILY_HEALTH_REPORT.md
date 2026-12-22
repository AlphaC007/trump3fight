# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-23 03:40
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-22T18:34:51Z · https://github.com/AlphaC007/trump3fight/actions/runs/51137700922
- Most recent run #2: success (schedule) · 2026-12-22T13:29:51Z · https://github.com/AlphaC007/trump3fight/actions/runs/51069824173
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-22T18:35:05Z
- price_usd: 0.711987487670871
- top10_holder_pct: 86.8418
- scenario_probabilities: Bull 0.3818, Base 0.4988, Stress 0.1194
- Probability drift: Bull -0.0036, Base -0.0011, Stress +0.0047

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
