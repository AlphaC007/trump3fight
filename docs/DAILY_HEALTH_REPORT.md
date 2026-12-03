# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-03 23:20
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-03T14:15:18Z · https://github.com/AlphaC007/trump3fight/actions/runs/47124567169
- Most recent run #2: success (schedule) · 2026-12-03T06:15:31Z · https://github.com/AlphaC007/trump3fight/actions/runs/47048664069
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-03T14:15:24Z
- price_usd: 0.8293625187200216
- top10_holder_pct: 87.897
- scenario_probabilities: Bull 0.403, Base 0.4964, Stress 0.1006
- Probability drift: Bull -0.0132, Base +0.0028, Stress +0.0104

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
