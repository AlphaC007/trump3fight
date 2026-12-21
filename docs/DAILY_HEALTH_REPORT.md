# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-22 05:19
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-21T20:38:56Z · https://github.com/AlphaC007/trump3fight/actions/runs/50893887370
- Most recent run #2: success (schedule) · 2026-12-21T14:15:34Z · https://github.com/AlphaC007/trump3fight/actions/runs/50819894980
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-21T20:39:06Z
- price_usd: 0.7288644258784996
- top10_holder_pct: 86.8915
- scenario_probabilities: Bull 0.3974, Base 0.4976, Stress 0.105
- Probability drift: Bull -0.0034, Base +0.0007, Stress +0.0027

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
