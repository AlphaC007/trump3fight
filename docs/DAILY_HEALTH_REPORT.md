# System Health & Data Inspection Report

- Date (UTC+8): 2026-12-05 16:38
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2026-12-05T06:38:26Z · https://github.com/AlphaC007/trump3fight/actions/runs/47489969672
- Most recent run #2: success (schedule) · 2026-12-04T20:09:21Z · https://github.com/AlphaC007/trump3fight/actions/runs/47415664679
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2026-12-05T06:38:31Z
- price_usd: 0.7302996816326264
- top10_holder_pct: 88.1397
- scenario_probabilities: Bull 0.4059, Base 0.4957, Stress 0.0984
- Probability drift: Bull -0.0034, Base +0.0006, Stress +0.0028

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
