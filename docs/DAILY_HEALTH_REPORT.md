# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-22 15:12
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-22T05:54:40Z · https://github.com/AlphaC007/trump3fight/actions/runs/50985230706
- Most recent run #2: success (schedule) · 2026-12-21T20:38:56Z · https://github.com/AlphaC007/trump3fight/actions/runs/50893887370
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-22T05:54:51Z
- price_usd: 0.7096265345603486
- top10_holder_pct: 87.0087
- scenario_probabilities: Bull 0.3813, Base 0.4987, Stress 0.12
- Probability drift: Bull -0.0161, Base +0.0011, Stress +0.0150

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
