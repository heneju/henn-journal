# henn$ Journal

> MT5 trading journal for prop firm traders — trade replay, custom indicators, analytics.

A local-first trading journal that ingests MetaTrader 5 history and gives you a rich
playback experience for every trade you've taken. Built for traders working on
prop firm challenges (The5ers, FTMO, FundedNext etc.) who need a tight feedback loop
between execution and review.

## What it does

- 📊 **Trade replay** — re-watch each entry/exit on the chart, with SL/TP levels,
  R-multiple analysis, and complementary entries grouped logically
- 📅 **Calendar heatmap** — daily P&L at a glance, color-coded by performance
- 🎯 **Prop firm progress tracking** — DD limits, profit targets, days to phase 1/2 ETA
- 🧠 **Trade classification** — auto-tags 1st entry, virada (after stop), adicional (after take), complementar
- 📈 **Custom indicators on replay** — fib extensions, breakout zones, session VLines (pre-market, NY, CME)
- 📝 **Trade journaling** — observations, mistakes, setups, all linked to specific trades

## Tech stack

- **Frontend:** React 19 + Vite + TypeScript + Tailwind + TradingView charting
- **Backend:** FastAPI + Python + pandas
- **Data ingestion:** MT5 ghost EA exports trade history + OHLC to shared folder
- **Distribution:** Local-first, runs entirely on the trader's machine

## Status

🚧 **Beta** — currently in active development. Public release planned for 2026.

## Roadmap

- [x] Backend API + frontend scaffold
- [x] Calendar + equity curve + base metrics
- [x] Trade grouping (1a / virada / adicional / complementar)
- [x] Trade replay with custom OHLC overlay
- [ ] TradingView Charting Library integration (drawing tools, full indicator suite)
- [ ] Prop firm rule calendar (no-trade zones, DD warnings)
- [ ] MT5 alerts (sound on 2 stops, no-trade zone enter)
- [ ] Public open-source release

## Author

Built by [@heneju](https://github.com/heneju) for the prop firm trader community.

---

*This repository is currently a placeholder while the integration work is finalized.
Check back for the full release.*
