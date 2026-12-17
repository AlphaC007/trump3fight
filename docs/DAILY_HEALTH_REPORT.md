# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-18 02:05
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-17T17:28:52Z · https://github.com/AlphaC007/trump3fight/actions/runs/50114209592
- Most recent run #2: success (schedule) · 2026-12-17T12:23:23Z · https://github.com/AlphaC007/trump3fight/actions/runs/50051978177
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-17T17:29:00Z
- price_usd: 0.8221997340113764
- top10_holder_pct: 87.8252
- scenario_probabilities: Bull 0.4827, Base 0.416, Stress 0.1013
- Probability drift: Bull +0.0022, Base -0.0021, Stress -0.0001

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
