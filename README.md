# Casablanca Risk

Technical case study for a Casablanca Stock Exchange risk and regime intelligence platform built from open data and self-hosted analytical methods.

> The production application, scraper implementations, datasets, cached source material, deployment configuration, and operational code remain private. This repository contains sanitized project evidence only.

![Casablanca Risk overview](assets/casablanca-risk-overview.png)

## The problem

The Moroccan equity market has limited open analytical tooling, fragmented price history, and important French and Arabic financial information. The platform brings market data, downside-risk measurement, regime analysis, news context, and portfolio simulation into one decision-support workflow. It evaluates risk rather than claiming to predict future prices.

## What I built

- A historical market panel covering listed companies and the MASI benchmark.
- Scheduled delayed-quote and financial-news collection from public sources.
- Validation, provenance tracking, deduplication, safe replacement, and feed-health monitoring.
- Stock and portfolio risk profiles with liquidity and concentration context.
- Volatility forecasting and market-regime detection.
- Historical downside-risk estimation and backtesting.
- French and Arabic news processing with auditable company, sector, and macro mapping.
- Portfolio simulation with holdings, P&L, fees, concentration, beta, and volatility.
- A responsive analytical interface for market exploration and risk monitoring.

## Risk analysis implemented

| Analytical area | Methods | Decision supported |
|---|---|---|
| Return and drawdown | Returns, cumulative performance, maximum drawdown | Understand historical loss paths rather than only average performance |
| Volatility | Historical and rolling volatility, GARCH forecasts | Measure changing uncertainty and compare recent with long-run risk |
| Market sensitivity | Beta and correlation against MASI | Identify benchmark exposure and diversification limits |
| Downside risk | Historical VaR and Expected Shortfall | Quantify loss thresholds and losses beyond the threshold |
| Validation | Kupiec coverage backtest and diagnostic status | Check whether VaR exceptions are statistically credible |
| Regimes | Hidden Markov Model state detection | Separate calm, normal, watch, elevated, and stress conditions |
| Liquidity | Amihud-style measures and zero-return share | Add trading-friction context to price-based risk |
| Portfolio risk | Weighted volatility, beta, concentration, P&L, and fees | Show how individual positions combine into portfolio exposure |
| Allocation | Efficient frontier, equal weight, and MASI comparison | Evaluate diversification and allocation trade-offs |
| News context | Multilingual sentiment and rule-based risk/opportunity tags | Connect disclosures and market themes to measurable risk context |

## Data engineering and collection

| Layer | Implementation | Reliability control |
|---|---|---|
| Historical data | Public market histories assembled into a consistent daily panel | Schema, type, chronology, and duplicate validation |
| Delayed quotes | Scheduled HTTP collection and HTML table extraction | Market-hour rules, locks, positive-price checks, and last-good snapshot |
| Financial news | Source-specific adapters for Moroccan media, exchange, and regulator pages | Stable article IDs, normalized-title deduplication, and source reliability |
| Provenance | Source type, verification status, scrape time, and corroborating sources | Keeps official and secondary evidence distinguishable |
| Publication | Temporary output, validation, then atomic replacement | Failed refreshes cannot overwrite the last valid served dataset |
| Monitoring | Feed status, row counts, timestamps, consecutive failures, and logs | Makes stale or failed data visible to the interface |

## Architecture

```mermaid
flowchart LR
    A["Public market and news sources"] --> B["Source adapters and schedulers"]
    B --> C["Validation, provenance and deduplication"]
    C --> D["Historical market panel"]
    C --> E["Structured news signals"]
    D --> F["Risk, GARCH, HMM, VaR and portfolio analytics"]
    E --> F
    F --> G["FastAPI decision layer"]
    G --> H["Market, stock, risk, news and simulator views"]
```

## My contribution

I designed and implemented the acquisition workflow, data-quality controls, financial risk analysis, model validation, multilingual news context, portfolio simulation, API layer, and analytical product experience. The work connects collection and modelling to an interface where risk assumptions, freshness, limitations, and source quality remain visible.

## Product evidence

| Market analysis | Stock risk | Portfolio risk |
|---|---|---|
| ![Market snapshot](assets/market-snapshot.png) | ![Stock risk profile](assets/stock-risk.png) | ![Portfolio simulator](assets/portfolio-risk.png) |

## Limitations

- Quotes are delayed and some sources are secondary or unofficial.
- Free per-stock history is incomplete and requires careful validation.
- Statistical forecasts describe uncertainty; they do not predict price direction.
- News tags provide risk and opportunity context, not trading instructions.
- The simulator uses virtual money and is not investment advice.

## Repository scope

This is a documentation-only portfolio repository. It does not distribute the platform, its scrapers, production data, model artifacts, or deployment setup. Copyright 2026 Abdelmoutaleb Benlyazid. All rights reserved.

