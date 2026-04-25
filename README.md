# Omkara Capital — RS Line Dashboard

> A live Relative Strength dashboard for the Omkara Capital stock universe (~58 Indian stocks) vs BSE 500.

## What It Does

Tracks the **RS Line** (Stock Close ÷ Benchmark Close) for each stock and scores it based on whether the RS line is above/below its own 20-day, 100-day, and 20-week moving averages.

**RS Score 0–100** drives a colour-coded heat map:
- 🟢 **80–100** Strong RS — outperforming the index across all timeframes
- 🟡 **50–65** Neutral — mixed signals
- 🔴 **0–35** Lagging — underperforming the index

## How to Use

1. Download `omkara_rs_dashboard.html`
2. Open in **Chrome** (or any modern browser)
3. Data loads automatically from Yahoo Finance via CORS proxy
4. Data is **cached in IndexedDB** — fast on repeat opens

## Features

| Feature | Details |
|---------|---------|
| Heat Map | Cards ranked by RS Score, coloured green→red |
| Rankings Table | Sortable, shows RS vs each MA + signal |
| Technical Tab | RS trend, RSI 14, from 52W high, returns |
| Universe Manager | Check/uncheck stocks, inline ticker edit, add/remove |
| Multiple Benchmarks | BSE 500, Nifty 50, Nifty 500, Sensex, Midcap 150 + custom |
| Weight Config | Adjust 20d/100d/20W MA weights live |
| IndexedDB Cache | Persists across sessions, configurable TTL |

## Methodology

```
RS Line (daily) = Stock Close / Benchmark Close
Score = weighted average of RS Line deviation from its 20d, 100d, 20W SMAs
Default weights: 20% / 30% / 50%
```

## Default Universe

58 NSE-listed stocks across: Auto, Chemicals, Cement, Financials, Pharma, Metals, Realty, IT, Industrial, Consumer, Textiles, Energy, Infra, FMCG, Packaging, Logistics.

Analysts: Aazeb · Abhishek · Kenil · Parth · Pranav · Rakesh · Rikin · Shivam · Tanish · Trusha · Varun

## Benchmark Indices

| Index | Yahoo Finance Ticker |
|-------|---------------------|
| BSE 500 | `BSE-500.BO` ← default |
| Nifty 50 | `^NSEI` |
| Nifty 500 | `^CNX500` |
| BSE Sensex | `^BSESN` |
| Nifty Midcap 150 | `^NSEMDCP150` |
| Bank Nifty | `^NSEBANK` |

## For Developers / Next Claude

See `HANDOFF_omkara_rs_dashboard.md` for full context, pending features, and methodology details.

---

*Built with Claude (Anthropic) · Cowork mode · April 2026*
