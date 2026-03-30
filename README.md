# Macro Market Dashboard

Institutional-grade macro market scanner for edge and alpha — modeled after The Market Ear, MarketDesk.ai, and top-tier sell-side research desks (GS S&T, Nomura Cross-Asset, BofA, Citadel Securities).

## Purpose

Identify regime shifts, positioning extremes, and cross-asset divergences in real time — the same signals institutional desks use to generate alpha.

## Signal Architecture

The dashboard is organized around **six core signal pillars**:

| # | Pillar | Description |
|---|--------|-------------|
| 1 | **Positioning & Flows** | HF leverage, CTA positioning, Mag-7 exposure, pension rebalance, retail flows, stagflation pair |
| 2 | **Volatility Regime** | VIX complex, MOVE, OVX, skew, dealer gamma — 4-state regime classification (Low Vol → Transition → Stress → Crisis) |
| 3 | **Cross-Asset Signals** | 13+ ETF/index proxies with divergence detection (stagflation, liquidity squeeze, bond vigilante) |
| 4 | **Earnings & Fundamentals** | EPS momentum, guidance ratio, concentration risk, hyperscaler capex cycle |
| 5 | **Sentiment & Breadth** | Fear & Greed, DSI, weekly RSI, % above 50-DMA, BofA Bull & Bear, top-of-book liquidity |
| 6 | **Macro Regime** | GDP, CPI, unemployment, PMI, financial conditions, HY spreads — structural regime classification |

## Research Methodology

Mirrors the analytical style of institutional desks:

- **GS Brian Garrett**: Multi-desk synthesis (PB + Derivatives + ETF + Futures) into unified weekly narrative
- **The Market Ear**: One chart, one data point, one sentence thesis per signal
- **Nomura McElligott**: Regime label + positioning implications + "what breaks" scenario tree
- **BofA Hartnett**: Contrarian Zeitgeist signals with historical parallel mapping

## Build Plan

Four-phase implementation:

1. **Data Infrastructure** — Real-time feeds, VIX term structure, macro snapshots, FRED data, OHLCV histories
2. **Signal Computation Engine** — Regime detector, positioning score, sentiment composite, cross-asset divergence scanner, earnings momentum, stagflation score
3. **Alpha Signal Output** — Edge scanner (-5 to +5 per pillar), heat map, historical analog matcher, trade idea generator, alert system
4. **Research Style Layer** — Institutional desk formatting: GS Weekend Prep, Market Ear chart-driven, Nomura regime trees, Hartnett contrarian signals

See [`docs/indicator-catalog-and-build-plan.md`](docs/indicator-catalog-and-build-plan.md) for the complete indicator catalog with current readings and implementation details.

## Repository Structure

```
├── docs/                          # Documentation & build plan
│   └── indicator-catalog-and-build-plan.md   # Master indicator catalog (6 pillars, 50+ indicators)
├── research/                      # Source research & methodology catalogs
│   ├── market-ear/                # The Market Ear / ZeroHedge institutional research
│   ├── marketdesk/                # MarketDesk.ai library methodology catalog
│   ├── academic/                  # Academic papers & frameworks
│   └── ml-models/                 # ML/HuggingFace regime detection research
├── src/                           # Dashboard source code (Phase 1-4)
├── data/                          # Market data & snapshots
└── README.md
```

## Data Sources

| Source | Access | Coverage |
|--------|--------|----------|
| Finance API | Connected | Real-time quotes, OHLCV, macro snapshot, earnings |
| FRED | Public API | HY OAS, OVX, MOVE, macro time series |
| CBOE | Public | VIX term structure |
| MarketDesk.ai | Authenticated | Institutional research library (GS, Nomura, BofA, JPM, Barclays) |
| ZeroHedge / Market Ear | Authenticated | Daily institutional flow summaries |
| Citadel Securities | Public | Monthly macro checklists |
| HuggingFace | Connected | ML papers & models for regime detection |
| Wiley / Scholar | Connected | Academic frameworks (TAA, momentum, regime switching) |

## Academic Foundations

Key papers informing the framework:
- Oliveira et al. (2025) — Tactical Asset Allocation with Macro Regime Detection
- Shu et al. (2024) — Dynamic Asset Allocation with Asset-Specific Regime Forecasts
- Miori & Cucuringu (2022) — Returns-Driven Macro Regimes and Lead-Lag Behaviour
- Gharanchaei & Babazadeh (2024) — Crisis Alpha: Trading Algorithm Tested in Downturns
- Harvey et al. (2020) — Real-time Detection of Regimes of Predictability in US Equity Premium

## License

Private repository. All rights reserved.
