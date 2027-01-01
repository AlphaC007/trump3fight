# System Health & Data Inspection Report

- Date (UTC+8): 2027-01-02 04:34
- Executive Summary: Core pipeline available; current risk assessment is [Stable].

## 1) Pipeline Health
- Most recent run #1: success (schedule) · 2027-01-01T19:17:12Z · https://github.com/AlphaC007/trump3fight/actions/runs/53186583636
- Most recent run #2: success (schedule) · 2027-01-01T14:30:30Z · https://github.com/AlphaC007/trump3fight/actions/runs/53152103698
- Upstream APIs: CoinGecko/DexScreener normal; on-chain may trigger fallback.

## 2) Data Delta
- as_of_utc: 2027-01-01T19:17:17Z
- price_usd: 0.7338075820101324
- top10_holder_pct: 87.0267
- scenario_probabilities: Bull 0.4121, Base 0.4945, Stress 0.0934
- Probability drift: Bull +0.0046, Base -0.0009, Stress -0.0037

## 3) Falsification Radar
- Trigger A: Data blind spot (missing real-time exchange netflow field)
- Trigger B: Data blind spot (dex_depth_2pct_usd not consistently available)
- Trigger C: Not triggered
- Diamond Hands state: [Stable]

## 4) Risk Flags & Honesty Boundary
- If `using_heuristic_proxy` is active, it must be explicitly disclosed in snapshots.
- This report follows: conclusion first, data-backed evidence, and explicit blind-spot disclosure.
