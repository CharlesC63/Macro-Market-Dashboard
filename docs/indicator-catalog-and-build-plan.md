# Macro Market Dashboard: Complete Indicator Catalog & Build Plan

## Executive Summary

This document catalogs every indicator, data source, analytical framework, and research style identified across The Market Ear (ZeroHedge), MarketDesk.ai institutional research library, academic literature, and ML research. It provides the complete blueprint for building a macro market scanner that identifies edge and alpha using the same methodologies employed by Goldman Sachs S&T, Nomura Cross-Asset, BofA, and other institutional desks.

The dashboard is organized around six core "signal pillars" that collectively form the alpha generation framework: Positioning & Flows, Volatility Regime, Cross-Asset Signals, Earnings & Fundamentals, Sentiment & Breadth, and Macro Regime Detection.

---

## Signal Pillar 1: Positioning & Flows

The single most actionable signal category, identified consistently across both The Market Ear and MarketDesk.ai institutional research. Positioning asymmetry — when fast money has already sold but fear is just appearing — is the core alpha mechanism.

### Indicators to Track

| Indicator | Source | Signal Logic | Current Reading (Mar 29, 2026) |
|-----------|--------|-------------|-------------------------------|
| HF Gross Leverage | [GS Prime](https://www.zerohedge.com/the-market-ear/latest/1) | Percentile ranking vs. 1-yr; extreme low = capitulation | 309.8% gross (98th %ile 1-yr) but net falling |
| HF Net Leverage | [GS Prime](https://www.zerohedge.com/the-market-ear/latest/1) | Weekly change; sharp drops (-3.1 pts) = de-risking | Sharpest weekly drop since Liberation Day |
| European L/S Ratio | [GS Prime](https://www.zerohedge.com/the-market-ear/10-year-low-1) | New 10-year low signals extreme de-grossing | 10-year low |
| CTA Net Position ($bn) | [GS Futures Desk / UBS](https://www.tickmill.com/blog/institutional-insights-ubs-ctas-positioning-and-flows-biweekly-update) | Near max-short = mechanical selling exhausted | ~-$200bn net short ([MarketDesk](https://marketdesk.ai/library/browse/jrbFEhzvq4z)) |
| Mag-7 Net Exposure | [Lee Coopersmith / GS](https://www.zerohedge.com/the-market-ear/if-you-believe-voodoo-and-small-quant-studies) | March 2020-level lows = extreme underweight | March 2020 levels |
| Systematic Positioning | [GS PT Desk](https://www.zerohedge.com/the-market-ear/if-you-believe-voodoo-and-small-quant-studies) | "Running out of steam" = mechanical selling nearing end | Near exhaustion |
| Pension Rebalance Flows | [Cullen Morgan](https://www.zerohedge.com/the-market-ear/if-you-believe-voodoo-and-small-quant-studies) | Month-end buying model; 89th %ile = large forced bid | $19bn US equity buy (89th %ile) |
| Stagflation Pair Positioning | [GS Marquee](https://www.zerohedge.com/the-market-ear/no-one-positioned-yet) (GSXUSTGL/GSXUSTGS) | All-time low positioning = uncrowded trade | All-time low both sides |
| Retail Flows | [Citadel Securities](https://www.citadelsecurities.com/news-and-insights/march-macro-checklist/) | Net notional on down days vs. up days (4.3x in Feb) | Jan = record buying; Feb = 5th largest ever |
| ETF % of Tape | [GS ETF Desk / Barclays](https://marketdesk.ai/library/browse/jrbFEhzvq4z) | >40% = stress/liquidity indicator | >40%, hit 47% (5-year high) |

### Research Style Notes
- **GS Brian Garrett Weekend Prep**: Integrates PB + Derivatives + ETF + Futures desks into unified weekly narrative. Uses percentile-based framing for all positioning data. Explicitly identifies "capitulation" via dual gross+net declining criteria ([MarketDesk](https://marketdesk.ai/library/browse/jrbFEhzvq4z)).
- **GS Positioning Mondays**: Weekly format combining PB data with EPFR flows, buyback desk, and strats. Subjective "bottom line" integrating sentiment + price action + flow data.
- **The Market Ear**: Concise chart-driven format — one chart, one data point, one sentence thesis. Sources include GS Prime, FactSet, Bloomberg, Deutsche Bank, Jefferies, BofA Quant.

---

## Signal Pillar 2: Volatility Regime

Volatility regime classification is the backbone of risk management and timing signals. The key framework (from [Nomura McElligott](https://marketdesk.ai/library/browse/jrbFEhzvq4z)) uses explicit regime labels: Low Vol → UNWIND → UNTRADEABLE.

### Indicators to Track

| Indicator | Source | Signal Logic | Current Reading |
|-----------|--------|-------------|-----------------|
| VIX (Spot) | [CBOE](https://www.cboe.com/tradable-products/vix/term-structure/) | >30 = elevated stress regime | 31.05 |
| VIX Term Structure | [CBOE](https://www.cboe.com/tradable-products/vix/term-structure/) | Backwardation = panic; contango = calm | Front: 31.17 (Apr) → 28.93 (Jan '27); flattening |
| VIX Backwardation Depth | [Citadel Securities](https://www.citadelsecurities.com/news-and-insights/march-macro-checklist/) | Spot inversion vs. front-month = "most pronounced since Nov" | Most pronounced since Nov 2025 |
| MOVE Index (Bond Vol) | [ICE BofAML](https://www.investing.com/indices/ice-bofaml-move-historical-data) | >110 = bond stress; correlates with stagflation pair | 111.95 (Mar 27) |
| OVX (Oil Vol) | [FRED/CBOE](https://fred.stlouisfed.org/series/OVXCLS) | >90 = extreme; Russia/Ukraine 2022 levels | 92.37–96.64 |
| SPX Realized vs. Implied Vol | [GS Derivatives](https://marketdesk.ai/library/browse/jrbFEhzvq4z) | Gamma richness, realized catching up to implied | Implied at highest since Nov (~18v) |
| SPX 1-Month Skew | [Citadel Securities](https://www.citadelsecurities.com/news-and-insights/march-macro-checklist/) | 96th percentile = extreme put demand | 96th percentile vs. last year |
| SPX Call Skew (25dc/ATM) | [GS Derivatives](https://marketdesk.ai/library/browse/jrbFEhzvq4z) | Collapsed to ~0.72 = no one pricing upside | ~0.72 (historical low ref: 2021-22) |
| SPX Implied/Realized Correlation | [Citadel Securities](https://www.citadelsecurities.com/news-and-insights/march-macro-checklist/) | Highest since Nov 2025 = correlation spike | Highest since Nov 2025 |
| SPX Dealer Gamma | [GS / Nomura](https://marketdesk.ai/library/browse/jrbFEhzvq4z) | Negative gamma = dealer amplifies moves; positive = dampens | Negative below, positive at SPX 7k |
| VIXY (VIX Short-Term Futures ETF) | Finance data | Direct VIX exposure proxy | $38.23 (+7.72% on Mar 27) |

### Regime Classification Framework
Based on [Nomura McElligott's Cross-Asset framework](https://marketdesk.ai/library/browse/jrbFEhzvq4z) and academic research on regime switching ([Shu et al., 2024](https://arxiv.org/abs/2406.09578); [Pomorski & Gorse, 2023](https://arxiv.org/abs/2310.04536)):

| Regime | Characteristics | Positioning Behavior | Vol Signature |
|--------|----------------|---------------------|---------------|
| **Low Vol / Grind** | VIX <18, MOVE <90, contango steep | Leverage accumulates, CTA long, carry trades | Realized << Implied |
| **Transition / Crack** | VIX 18-28, MOVE 90-110, contango flattening | De-grossing begins, CTA selling | Realized catching implied |
| **Stress / Unwind** | VIX 28-40, MOVE >110, backwardation | Forced selling, margin calls, CTA max-short | Realized > Implied, correlation spike |
| **Crisis / Untradeable** | VIX >40, MOVE >130, deep backwardation | Liquidity vacuum, no price discovery | Vol of vol explodes |

**Current Regime Assessment: STRESS / UNWIND** — VIX at 31, MOVE at 112, OVX at 92+, CTA max-short, HF de-grossing at capitulation pace.

---

## Signal Pillar 3: Cross-Asset Confirmation Signals

When multiple asset classes confirm the same directional thesis simultaneously, conviction is highest. The Market Ear and MarketDesk institutional research emphasize cross-asset coherence as a prerequisite for high-conviction macro calls.

### Indicators to Track

| Indicator | Proxy/ETF | Current Signal | Edge Implication |
|-----------|-----------|---------------|-----------------|
| S&P 500 (US Large Cap) | SPY | $634.09 (-7.8% from YE) | Risk-off confirmed |
| Nasdaq 100 (Tech/Growth) | QQQ | $562.58 (-9.4% from YE) | Growth underperforming |
| Mag-7 | MAGS | $55.45 (-17.8% from YE) | Mega-cap destruction accelerating |
| Russell 2000 (Small Cap) | IWM | $243.10 (-1.75% day) | Broad weakness |
| Intl Developed (EAFE) | EFA | $93.80 | Outperforming US YTD |
| Emerging Markets | EEM | $55.20 | Relative resilience |
| 20+ Year Treasuries | TLT | $85.64 (-2.8% from YE) | Bonds NOT rallying = stagflation signal |
| High Yield Credit | HYG | $78.72 (-2.4% from YE) | Spreads widening (3.21 OAS per [FRED](https://fred.stlouisfed.org/series/BAMLH0A0HYM2)) |
| IG Credit | LQD | $107.62 | Mild stress |
| Oil (Crude) | USO | $124.20 (+78.5% from YE) | Supply shock in progress |
| Gold | GLD | $414.70 (+4.0% from YE) | Safe haven bid despite MTD pressure |
| Silver | SLV | $63.44 (+4.39% day) | Precious metals bid |
| MOVE vs. GSPUSTAG | [Marquee](https://www.zerohedge.com/the-market-ear/bond-vol-says-yes) | Rising together | Stagflation pair confirmed by bond vol |
| World Mfg PMI vs. Money Supply | [Macrobond](https://www.zerohedge.com/the-market-ear/stagflation-starting-show-indicators) | Contracting together | Stagflation early warning |

### Key Cross-Asset Divergences to Monitor
1. **Oil surging + Equities falling + Bonds flat** = Stagflation (current)
2. **Gold falling + Oil rising** = Liquidity squeeze / margin call selling (current in gold)
3. **TLT not rallying during equity selloff** = No flight-to-quality safe haven = bond vigilante risk
4. **HYG widening slowly vs. equity crash** = Credit "yet to flinch" ([MarketDesk](https://marketdesk.ai/library/browse/jrbFEhzvq4z)) — potential delayed risk

### GS Stagflation Pair Trade Framework
Per [GS Trading Desk](https://www.zerohedge.com/the-market-ear/bombed-out-and-just-now-bouncing):
- **GSXUSTGL (Long leg)**: Commodity equities (O&G, gold miners, industrial metals, agriculture), defensive compounders (utilities, pharma, high-quality staples)
- **GSXUSTGS (Short leg)**: Low-quality consumer discretionary, semis & hardware, consumer finance, regional banks, cyclicals that consume oil, unprofitable tech

---

## Signal Pillar 4: Earnings & Fundamentals

The Market Ear's Sunday content is heavily weighted toward earnings data, reflecting the view that earnings momentum is the most durable alpha driver through macro volatility.

### Indicators to Track

| Indicator | Source | Current Reading |
|-----------|--------|-----------------|
| S&P 500 Q1 2026 EPS Growth (YoY) | [FactSet](https://www.zerohedge.com/the-market-ear/now-earnings-momo-starts) | 12% consensus |
| EPS Growth Acceleration Path | [FactSet](https://www.zerohedge.com/the-market-ear/now-earnings-momo-starts) | Q1: 12% → Q2: 18% → Q3: 20% → Q4: 19% |
| Info Tech EPS Contribution | [FactSet](https://www.zerohedge.com/the-market-ear/tech-trust) | 87% of S&P 500 Q1 EPS growth |
| NVDA EPS Growth | [FactSet](https://www.zerohedge.com/the-market-ear/2-stocks-drive-50) | 118% YoY (35% of S&P 500 contribution) |
| MU EPS Growth | [FactSet](https://www.zerohedge.com/the-market-ear/2-stocks-drive-50) | 682% YoY (18% of S&P 500 contribution) |
| Positive EPS Guidance Ratio | [FactSet](https://www.zerohedge.com/the-market-ear/earnings-guidance) | 60/110 positive (vs. 5yr avg 44) |
| Global Earnings Revision Ratio | [BofA Quant](https://www.zerohedge.com/the-market-ear/resilient-earnings-0) | Improved 0.97 → 0.98 in March |
| Cyclical EPS Growth | [Jefferies](https://www.zerohedge.com/the-market-ear/cyclical-earnings-highest-level-several-years) | Highest level in several years |
| Hyperscaler FCF Growth | [GIR](https://www.zerohedge.com/the-market-ear/fcf-through) | -32% over past 12 months |
| Hyperscaler Capex Growth (Peak) | [Goldman](https://www.zerohedge.com/the-market-ear/peak-ai-capex-0) | Peaking this quarter, declining to ~0% |
| Earnings Beat Rate | Historical pattern | Actuals consistently beat by 3-8% |

### Key Earnings Edge Signals
1. **Earnings MoMo**: The transition from deceleration to acceleration in consensus EPS growth (Q4'25: 7% est. → Q1'26: 12% est.) historically drives positive price action.
2. **Guidance Optimism**: 60/110 positive guidance is the highest relative to the 5-year average (44), suggesting corporate confidence despite geopolitical chaos.
3. **Concentration Risk**: Two stocks (NVDA + MU) drive >50% of S&P 500 EPS growth — extreme fragility if either disappoints.
4. **Earnings vs. Price Disconnect**: Earnings resilient (revision ratio 0.98) while prices crater = valuation compression creating opportunity.

---

## Signal Pillar 5: Sentiment & Breadth

Extreme sentiment readings are the primary "near-bottom" signals identified in The Market Ear's ["10 Bottom Indicators"](https://www.zerohedge.com/the-market-ear/if-you-believe-voodoo-and-small-quant-studies) framework.

### Indicators to Track

| Indicator | Source | Signal Logic | Current Reading |
|-----------|--------|-------------|-----------------|
| CNN Fear & Greed Index | [The Market Ear](https://www.zerohedge.com/the-market-ear/if-you-believe-voodoo-and-small-quant-studies) | ≤10 = historically near bottom | 10 or below |
| S&P 500 Daily Sentiment Index | [The Market Stats](https://www.zerohedge.com/the-market-ear/if-you-believe-voodoo-and-small-quant-studies) | 15 = lowest since April 2025 | 15 |
| SPX Weekly RSI | [@optionflys](https://www.zerohedge.com/the-market-ear/if-you-believe-voodoo-and-small-quant-studies) | Near 10 after 5 red weeks | ~10 |
| % S&P Financials > 50-Day EMA | [Seth Golden](https://www.zerohedge.com/the-market-ear/if-you-believe-voodoo-and-small-quant-studies) | 0% = only seen near end of major drawdowns | 0% |
| % NDX > 50-Day MA | [Cullen Morgan](https://www.zerohedge.com/the-market-ear/so-close-magnificent-bear) | <15% = historically signals near-term bounce | <15% |
| SPX Breadth (% outperforming) | [Citadel Securities](https://www.citadelsecurities.com/news-and-insights/march-macro-checklist/) | 67% outperforming = 98th %ile (30yr) = rotation, not collapse | 67% (98th %ile) |
| BofA Bull & Bear Indicator | [BofA / Hartnett](https://marketdesk.ai/library/browse/jrbFEhzvq4z) | Down to 7.4 from 8.4; <2.0 = contrarian buy | 7.4 |
| Consecutive Down Weeks | Price data | NDX: 5 straight down weeks (longest since Spring '22); SPX: 5 red weeks | 5 weeks |
| ES1 Top-of-Book Liquidity | [Citadel Securities](https://www.citadelsecurities.com/news-and-insights/march-macro-checklist/) | 4th %ile over 2 years = dangerously thin | 4th percentile |
| Cumulative Daily Move vs. Return | [Citadel Securities](https://www.citadelsecurities.com/news-and-insights/march-macro-checklist/) | 44x larger than return = 95th %ile = "motion without direction" | 95th percentile (40yr) |

---

## Signal Pillar 6: Macro Regime & Structural

The deepest layer of the framework — identifying the macro regime that governs all other signals.

### Indicators to Track

| Indicator | Source | Current Reading |
|-----------|--------|-----------------|
| US GDP Growth Rate | [BEA](https://www.bea.gov/) | Consumer spending contribution: 1.58 (declining from 2.34) |
| US CPI / Inflation Rate | [BLS](http://www.bls.gov) | CPI: 326.79 (Feb 2026) |
| US Unemployment Rate | [BLS](http://www.bls.gov/) | 4.4% (Feb 2026, rising from 4.3%) |
| US Interest Rate | [Fed](https://www.federalreserve.gov) | Per macro snapshot data |
| Consumer Confidence | [UMich](http://www.sca.isr.umich.edu/) | 53.3 (Mar 2026, declining from 56.6) |
| Chicago PMI | [ISM](https://chicago.ismworld.org/) | 57.7 (Feb, up from 54.0) |
| World Mfg PMI + Money Supply | [Macrobond](https://www.zerohedge.com/the-market-ear/stagflation-starting-show-indicators) | Both contracting |
| Financial Conditions | [Macrobond](https://www.zerohedge.com/the-market-ear/stagflation-starting-show-indicators) | Tightening |
| HY OAS Spread | [FRED](https://fred.stlouisfed.org/series/BAMLH0A0HYM2) | 3.21 (Mar 26, widening) |

### Current Macro Regime: STAGFLATION RISK (Early Stage)

Evidence:
1. Oil spiking +78% YTD ([USO price data](https://www.zerohedge.com/the-market-ear/latest/1)) driven by Iran War / Strait of Hormuz disruption
2. Consumer confidence falling (53.3 → declining) while unemployment rising (4.3% → 4.4%)
3. MOVE Index elevated (112) correlating with [GSPUSTAG stagflation pair](https://www.zerohedge.com/the-market-ear/bond-vol-says-yes)
4. Financial conditions tightening + global money supply contracting ([Macrobond](https://www.zerohedge.com/the-market-ear/stagflation-starting-show-indicators))
5. UK/European rate cut expectations reversed due to energy inflation ([Business Insider](https://www.businessinsider.com/bridgewater-flagship-avoided-significant-pain-march-macro-performance-2026-3))
6. Macro hedge funds getting destroyed (Caxton -15%, Brevan Howard -6%, Taula -7%) — wrong-footed on rates ([Business Insider](https://www.businessinsider.com/bridgewater-flagship-avoided-significant-pain-march-macro-performance-2026-3))

---

## Academic & ML Research Foundations

### Key Academic Papers for Framework

| Paper | Relevance | Method |
|-------|-----------|--------|
| [Tactical Asset Allocation with Macro Regime Detection](https://arxiv.org/html/2503.11499v1) (Oliveira et al., 2025) | First to apply regime detection from large macro dataset to TAA | Sparse Jump Model + macro features → portfolio allocation |
| [Dynamic Asset Allocation with Asset-Specific Regime Forecasts](https://arxiv.org/abs/2406.09578) (Shu et al., 2024) | Cross-asset macro features for regime prediction | Gradient-boosted trees + Markowitz optimization |
| [Returns-Driven Macro Regimes and Lead-Lag Behaviour](https://arxiv.org/abs/2209.00268) (Miori & Cucuringu, 2022) | Data-driven regime clustering from cross-asset performance | Clustering → lead-lag analysis across asset classes |
| [Market Regime Classification with Signatures](https://arxiv.org/abs/2107.00066) (Bilokon et al., 2021) | Path signature method for regime classification | Signature transform → metric space → clustering |
| [Improving Portfolio Performance via Predicting Financial Regimes](https://arxiv.org/abs/2310.04536) (Pomorski & Gorse, 2023) | Ex ante regime prediction across equities, commodities, FX | Regime prediction → position adjustment |
| [Crisis Alpha: Trading Algorithm Tested in Downturns](https://arxiv.org/abs/2409.14510) (Gharanchaei & Babazadeh, 2024) | Systematic alpha during market stress | Risk models for crisis periods |
| [Causal and Predictive Modeling of Short-Horizon Market Risk](https://www.semanticscholar.org/paper/75c339e463b3ff62aec021b1bbdc810bd6e3d26b) (Ranjan, 2025) | Sharpe 2.51, CAPM alpha +0.28 using cross-asset features | Neural networks + tree-based voting → 5-day drawdown prediction |
| [Real-time Detection of Regimes of Predictability in US Equity Premium](https://cashmere.io/v/CwY1Bx) (Harvey et al., Wiley 2020) | Identifies when equity premium is predictable vs. not | Statistical change-point detection |

### HuggingFace ML Papers for Alpha Mining

| Paper | Application |
|-------|-------------|
| [QuantaAlpha: Evolutionary LLM-Driven Alpha Mining](https://hf.co/papers/2602.07085) (189 upvotes, Feb 2026) | LLM + evolutionary search for formulaic alpha factors |
| [Alpha-R1: Alpha Screening with LLM Reasoning](https://hf.co/papers/2512.23515) (Dec 2025) | Context-aware alpha screening that adapts to economic conditions |
| [TradeFM: Generative Foundation Model for Trade-flow](https://hf.co/papers/2602.23784) (Feb 2026) | 524M-parameter Transformer for cross-asset trade event modeling |
| [Stock Volatility Prediction with Transformer + Macro](https://hf.co/papers/2309.16196) (Sep 2023) | Macro indicators → Transformer → vol prediction |
| [AI-Powered Energy Trading: HMM + Neural Networks](https://hf.co/papers/2407.19858) (Jul 2024) | Hidden Markov Models for regime detection in energy markets |

### Wiley Academic Frameworks

| Source | Key Insight |
|--------|------------|
| [Market Momentum (Satchell & Grant)](https://cashmere.io/v/iMFe6g) — Wiley | Cross-asset momentum: equity momentum predicts corporate bond credit returns; cross-sectional vs. time-series momentum implementation |
| [Alternative Investments (CFA / Wiley)](https://cashmere.io/v/4furO0) | Global macro strategy attributes: positive right-tail skewness in stress, leverage via futures (6-7x), CSM vs. TSM momentum |
| [Portfolio Management in Practice (CFA / Wiley)](https://cashmere.io/v/pHpTq6) | Managed futures return skewness profile, CTA crowding effects, macro discretionary vs. systematic comparison |
| [Momentum Returns & Industry Volatility (Wiley)](https://cashmere.io/v/tSbulr) | High-volatility stocks earn lower returns across all quintiles; losers more volatile than winners |

---

## Dashboard Build Plan

### Phase 1: Data Infrastructure
1. **Real-time price feeds**: SPY, QQQ, IWM, EFA, EEM, TLT, HYG, LQD, USO, GLD, SLV, MAGS, VIXY via Finance API
2. **VIX term structure**: CBOE VIX futures curve (M1-M10)
3. **Macro snapshot**: FRED API for GDP, CPI, unemployment, PMI, consumer confidence, HY OAS, MOVE
4. **OVX (oil vol)**: FRED OVXCLS series
5. **Historical OHLCV**: 3-month daily for all tracked ETFs (already collected)

### Phase 2: Signal Computation Engine
1. **Regime Detector**: Implement regime classification (Low Vol / Transition / Stress / Crisis) using VIX level + MOVE + VIX term structure slope + OVX + correlation
2. **Positioning Score**: Composite of CTA level, HF net leverage change, Mag-7 exposure, systematic exhaustion — sourced from weekly GS/UBS reports
3. **Sentiment Composite**: Combine Fear & Greed, Daily Sentiment Index, weekly RSI, % above 50-DMA, BofA Bull & Bear
4. **Cross-Asset Divergence Scanner**: Flag when traditional correlations break (gold down + oil up, bonds flat + equities down, etc.)
5. **Earnings Momentum Score**: EPS revision ratio + guidance ratio + concentration risk + growth acceleration path
6. **Stagflation Score**: Oil price trend + consumer confidence + unemployment direction + MOVE level + financial conditions

### Phase 3: Alpha Signal Output
1. **"Edge Scanner"**: For each signal pillar, compute a -5 to +5 score (bearish to bullish)
2. **Aggregate Dashboard View**: Heat map across all six pillars
3. **Historical Analog Matcher**: Compare current signal constellation to historical episodes (Liberation Day, Covid crash, Volmageddon, GFC)
4. **Trade Idea Generator**: Based on regime + positioning → suggest specific expressions (stagflation pair, long vol, sector rotation)
5. **Alert System**: Flag when any indicator hits extreme percentile readings

### Phase 4: Research Style Implementation
Mirror the analytical style of institutional desks:
- **GS Brian Garrett format**: Multi-desk synthesis (PB + Derivs + ETF + Futures) into single weekly narrative
- **The Market Ear format**: One chart, one data point, one sentence thesis per signal
- **Nomura McElligott format**: Regime label + positioning implications + "what breaks" scenario tree
- **BofA Hartnett format**: Contrarian Zeitgeist signals with historical parallel mapping

### Data Sources Summary

| Source Category | Specific Sources | Access Method |
|----------------|-----------------|---------------|
| **Real-time Prices** | Finance API (connected) | `finance_quotes`, `finance_ohlcv_histories` |
| **Macro Data** | Finance Macro API, FRED | `finance_macro_snapshot`, `finance_macro_history` |
| **VIX Structure** | CBOE, Finance API | `finance_quotes` (VIX, VIXY), web fetch |
| **Credit Spreads** | FRED BAMLH0A0HYM2 | Web fetch from FRED |
| **Oil Vol (OVX)** | FRED OVXCLS | Web fetch from FRED |
| **Bond Vol (MOVE)** | Investing.com, MacroMicro | Web fetch |
| **Positioning/Flows** | GS Prime, UBS, Citadel (weekly) | Manual input from MarketDesk/ZH reports |
| **Earnings** | Finance API (FactSet-sourced) | `finance_earnings`, `finance_estimates` |
| **Sentiment** | CNN F&G, BofA B&B, DSI | Web fetch + manual input |
| **Academic Models** | HuggingFace, arXiv | `paper_search`, `hub_repo_search` |
| **Institutional Research** | MarketDesk.ai, ZeroHedge | Browser access with credentials |

---

## Appendix: Current Market State Snapshot (March 29, 2026)

### Asset Prices

| Asset | Price | Day Chg | YTD Chg | Distance from 52-Wk High |
|-------|-------|---------|---------|--------------------------|
| SPY | $634.09 | -1.71% | -7.8% | -9.1% |
| QQQ | $562.58 | -1.95% | -8.4% | -11.7% |
| MAGS | $55.45 | -2.77% | -17.8% | -19.8% |
| IWM | $243.10 | -1.75% | | -10.5% |
| TLT | $85.64 | -0.55% | -2.8% | -9.0% |
| HYG | $78.72 | -0.25% | -2.4% | -3.2% |
| USO | $124.20 | +5.92% | +78.5% | -0.9% (near highs) |
| GLD | $414.70 | +3.51% | +4.0% | -18.6% |
| VIXY | $38.23 | +7.72% | | |

### Volatility Complex

| Index | Level | Signal |
|-------|-------|--------|
| VIX | 31.05 | Stress regime |
| MOVE | 111.95 | Elevated bond vol |
| OVX | 92-97 | Extreme (2022 levels) |
| VIX Term Structure | Flat/mild backwardation | Panic hedging in front-end |

### Key Positioning Readings

| Metric | Reading | Historical Context |
|--------|---------|-------------------|
| CTA Net Short | ~-$200bn | Near max-short |
| European L/S Ratio | 10-year low | Extreme de-grossing |
| Mag-7 Net Exposure | March 2020 levels | Extreme underweight |
| HF Net Leverage Weekly Change | -3.1 pts | Sharpest since Liberation Day |
| Stagflation Pair Positioning | All-time low | Uncrowded opportunity |
| SPX Fear & Greed | ≤10 | Historically near bottoms |
| SPX Weekly RSI | ~10 | 5 straight red weeks |
| S&P Financials > 50-DMA | 0% | Only at major drawdown ends |
