# Omkara Capital — RS Dashboard · Project Handoff

## What This Project Is

A single-file HTML dashboard for **Omkara Capital** (omkaracapital.in) that tracks the **Relative Strength (RS) Line** of ~58 Indian stocks vs a benchmark index (default: BSE 500).

The RS Line = Stock daily close ÷ Benchmark daily close.
The dashboard ranks stocks by how the RS Line sits relative to its own **20-day, 100-day, and 20-week moving averages** — a methodology inspired by IBD RS Rating.

---

## File to Import

`omkara_rs_dashboard.html` — single self-contained HTML file, no dependencies, open in any browser.

---

## Data Source

Yahoo Finance API via two CORS proxies (browser-side fetch):
- Primary: `https://api.allorigins.win/raw?url=`
- Fallback: `https://corsproxy.io/?`

All stocks are NSE-listed; benchmark is BSE 500 (`BSE-500.BO`).

Data is cached in the browser's **IndexedDB** with a configurable TTL (default 4 hours).

---

## Methodology

```
RS Line (daily) = Stock Close / Benchmark Close

MA_20   = 20-day SMA of RS Line    → weight: 20% (configurable)
MA_100  = 100-day SMA of RS Line   → weight: 30% (configurable)
MA_20W  = 100-day SMA (= 20 weeks) → weight: 50% (configurable)

Deviation score per MA:
  dev = clamp((RS_current / MA - 1) × 100, -12%, +12%)
  score_i = 50 + (dev / 12) × 50    → range 0–100

Final RS Score = w20 × score_20 + w100 × score_100 + w20w × score_20w
```

Score 80–100 = Strong (dark green)  
Score 65–80  = Good (olive green)  
Score 50–65  = Neutral (amber)  
Score 35–50  = Weak (orange)  
Score 0–35   = Lagging (red)

---

## Confirmed Stock Universe (58 stocks) with Yahoo Finance Tickers

| Name | Ticker | Analyst | Sector |
|------|--------|---------|--------|
| Xpro India | XPROINDIA.NS | Aazeb | Industrial |
| Fedbank Financial | FEDFINA.NS | Aazeb | Financials |
| Northern Arc Capital | NORTHARC.NS | Aazeb | Financials |
| Shriram Pistons | SHRIPISTON.NS | Abhishek | Auto |
| Exide Industries | EXIDEIND.NS | Abhishek | Auto |
| Sansera Engineering | SANSERA.NS | Abhishek | Auto |
| Tata Motors | TATAMOTORS.NS | Abhishek | Auto |
| Craftsman Automation | CRAFTSMAN.NS | Abhishek | Auto |
| Kennametal India | KENNAMET.NS | Abhishek | Industrial |
| SJS Enterprises | SJS.NS | Abhishek | Auto |
| Happy Forgings | HAPPYFORG.NS | Abhishek | Auto |
| Sundram Fasteners | SUNDRMFAST.NS | Abhishek | Auto |
| Belrise Industries | BELRISE.NS | Abhishek | Auto |
| VST Tillers Tractors | VSTTILLERS.NS | Abhishek | Auto |
| United Spirits | UNITDSPR.NS | Trusha | FMCG |
| FDC Ltd | FDC.NS | Kenil | Pharma |
| HCC | HCC.NS | Kenil | Infra |
| Shilpa Medicare | SHILPAMED.NS | Kenil | Pharma |
| Aarti Pharmalabs | AARTIPHARM.NS | Kenil | Pharma |
| Ambuja Cement | AMBUJACEM.NS | Parth | Cement |
| KCP Ltd | KCP.NS | Parth | Cement |
| Birla Corporation | BIRLACORPN.NS | Parth | Cement |
| MoldTek Packaging | MOLDTKPAC.NS | Parth | Packaging |
| Tega Industries | TEGA.NS | Parth | Industrial |
| Ion Exchange India | IONEXCHANG.NS | Pranav | Industrial |
| Greenpanel Industries | GREENPANEL.NS | Pranav | Consumer |
| Shyam Metalics | SHYAMMETL.NS | Rakesh | Metals |
| Bharat Forge | BHARATFORG.NS | Rakesh | Auto |
| Sandur Manganese | SANDUMA.NS | Rakesh | Metals |
| Shipping Corp India | SCI.NS | Rakesh | Logistics |
| Vedanta | VEDL.NS | Rakesh | Metals |
| Borosil Renewables | BORORENEW.NS | Rikin | Energy |
| Apollo Pipes | APOLLOPIPE.NS | Rikin | Industrial |
| Alkyl Amines | ALKYLAMINE.NS | Rikin | Chemicals |
| Archean Chemicals | ARCHEAN.NS | Rikin | Chemicals |
| NOCIL | NOCIL.NS | Rikin | Chemicals |
| Ami Organics | AMIORG.NS | Rikin | Chemicals |
| Multi Commodity Exch | MCX.NS | Rikin | Financials |
| Sudarshan Chemicals | SUDARSCHEM.NS | Rikin | Chemicals |
| Tanfac Industries | TANFAC.NS | Rikin | Chemicals |
| Technocraft Industries | TECHNOCRAFT.NS | Shivam | Industrial |
| Cyient | CYIENT.NS | Shivam | IT |
| Brigade Enterprises | BRIGADE.NS | Shivam | Realty |
| Prestige Estates | PRESTIGE.NS | Shivam | Realty |
| Oberoi Realty | OBEROIRLTY.NS | Shivam | Realty |
| Rolex Rings | ROLEXRINGS.NS | Shivam | Auto |
| SKF India | SKFINDIA.NS | Shivam | Auto |
| Carborundum Universal | CARBORUNIV.NS | Shivam | Industrial |
| Thirumalai Chemicals | THIRUMALAI.NS | Tanish | Chemicals |
| Styrenix Perf Material | STYRENIX.NS | Tanish | Chemicals |
| Sai Silk (Kalamandir) | KALAMANDIR.NS | Trusha | Consumer |
| Hawkins Cookers | HAWKINCOOK.NS | Trusha | Consumer |
| Pearl Global | PGIL.NS | Varun | Textiles |
| Gokaldas Exports | GOKALDAS.NS | Varun | Textiles |
| India Shelter Finance | INDIASHLTR.NS | Varun | Financials |
| SBFC Finance | SBFC.NS | Varun | Financials |
| IIFL Finance | IIFL.NS | Varun | Financials |
| Eureka Forbes | EUREKAFORB.NS | Trusha | Consumer |

---

## Available Benchmark Indices

| Label | Yahoo Finance Ticker |
|-------|---------------------|
| BSE 500 | BSE-500.BO ← **default** |
| Nifty 50 | ^NSEI |
| Nifty 500 | ^CNX500 |
| BSE Sensex | ^BSESN |
| Nifty Midcap 150 | ^NSEMDCP150 |
| Bank Nifty | ^NSEBANK |

---

## Dashboard Features (already built)

- **Heat Map tab** — colour-coded cards (green→red) ranked by RS Score. 3 dots per card = RS vs 20d/100d/20W MA. Hover for tooltip.
- **Rankings tab** — sortable table with RS vs each MA, All Green / Mixed / All Red signal, score.
- **Technical tab** — RS trend direction (5d slope), RSI 14, from 52W high, 1M/3M returns.
- **Universe tab** — check/uncheck stocks by sector, inline ticker edit (click the monospace badge), ⚠ symbol error indicator, Verify All button, Remove button, Add Stock button.
- **Settings tab** — manage benchmark indices, add custom index, cache controls.
- **Toolbar** — live benchmark switcher, configurable MA weights (default 20/30/50%), analyst/sector filter, sort selector.
- **Cache bar** — shows freshness, last-updated timestamp, TTL selector (4h/8h/24h/1wk), Clear Cache button.
- **↻ Refresh** = use IndexedDB cache if fresh, else fetch. **↻ Force Reload** = always fetch live.

---

## Known Issues / Pending Work

1. **Some tickers still unverified** — tickers like `SHRIPISTON.NS`, `KENNAMET.NS`, `BELRISE.NS`, `INDIASHLTR.NS` have not been live-tested. In the Universe tab, use "🔍 Verify All" after first load, then fix any with the inline editor.
2. **20-week MA = 100-day MA** — since 20 trading weeks = 100 trading days, both MA_100 and MA_20W currently use the same 100-period SMA. To differentiate, consider using MA_20 (20d), MA_100 (100d), MA_200 (200d) and relabelling 20W as 40W.
3. **No price chart** — clicking a stock card could open a small RS line chart showing the RS line + its MAs over time. Not yet built.
4. **No export** — add CSV/Excel export of the rankings table.
5. **No alerts** — add ability to flag stocks where RS line just crossed above/below a MA.
6. **Reco price overlay** — the original CSV has recommendation prices. These could be shown on the card as "Reco: ₹511 · CMP: ₹986 · +92%".
7. **Mobile layout** — currently desktop-only; heat map cards need responsive sizing for mobile.

---

## Original Data Source

The stock universe came from `List of Recommendation-csv.csv` uploaded by the user, containing recommendations by multiple analysts (Aazeb, Abhishek, Trusha, Kenil, Parth, Pranav, Rakesh, Rikin, Shivam, Tanish, Tejas, Varun). Only **Active** status stocks were included in the dashboard. The CSV also contains Exit/Hold entries not currently shown.

---

## Design Language

Inspired by **boringamc.com** — clean light theme:
- Page background: `#F5F4F0` (warm off-white)
- Cards: `#FFFFFF` with coloured left-border strip
- Text: `#1C1B18` (near black)
- Accent: `#2C5530` (deep green)
- No dark mode, no gradients, minimal decoration

---

## How to Continue in a New Claude Session

1. Upload `omkara_rs_dashboard.html` + this file to the new Claude chat
2. Say: *"This is an existing project. Read the handoff doc and the HTML file, then [describe what you want to do next]"*
3. Claude will read both files and have full context

The HTML file is fully self-contained — no build step, no dependencies, no server needed. Open directly in Chrome.

---

*Project built by Claude (Anthropic) in Cowork mode · April 2026*
