# Look for Alpha

A research desk for one portfolio manager. It combines an AI macro-research pipeline, live market dashboards and a factor risk model for an equity portfolio, and it runs entirely on a local machine.

I built it end to end: the data layer, the agent pipeline, the risk model, the API and the interface. The source code is private. This page shows what it does and how it is put together.

**[Live walkthrough with screenshots](https://franksong-python.github.io/franksong-python/)**

![Market valuation: trailing P/E from Robert Shiller's data, with the historical mean and percentile](images/valuation.jpg)

## What it does

### Macro research, with an argument built in

You give it a topic, such as "US interest rates and equity valuations in 2027". Six Gemini agents work through it in turn.

1. **Researcher** gathers headlines, indicators and the yield curve, then calls up to six data tools.
2. **Skeptic** attacks the thesis.
3. **Rebuttal** answers the objections.
4. **Sentiment** scores the mood of the evidence.
5. **Portfolio** tests the conclusion against the holdings.
6. **Writer** drafts the report after a human review step.

Progress streams to the browser as it happens, with a clock for each step and a time estimate learned from earlier runs. A step that fails says so and the report is marked as degraded, so a weak answer is never dressed up as a strong one.

### Dashboards that state how fresh they are

Every panel carries the date of its data.

- **Valuation:** S&P 500 trailing P/E and CAPE against their full history, with the percentile, and sector P/E.
- **Macro:** CPI inflation, VIX, the 10-year Treasury yield and the 3-month bill.
- **Rates and markets:** the yield curve and the 10Y-2Y spread, a sector heatmap and asset correlation.
- **Single stocks:** fundamentals, technicals, financial statements, competitor comparison and an AI-assisted screener.

![Macro dashboard: inflation, VIX, 10-year yield and the 3-month bill](images/macro.jpg)

### A risk model for the portfolio

A point-in-time data store feeds a multi-factor risk model. It splits tracking error against a benchmark by holding, by factor and by stock-specific risk, and a What-If tool shows how a trade would change it before the trade is made. The screenshots use a sample portfolio, not real holdings.

### Reports

Each run is saved to a local history. Reports export as an A4 PDF with the dashboards as they appeared on screen, or go out by email.

![Yield curve and the 10Y-2Y spread](images/yield.jpg)

## How it is built

```
Browser (vanilla JS, Plotly)  <--SSE / REST-->  FastAPI
                                                   |
                                            LangGraph pipeline
                                                   |
                                      Google Gemini, typed outputs
                                                   |
                                            data gateway
                  yfinance, DuckDuckGo, BLS, US Treasury, Robert Shiller, SEC EDGAR
```

- **Agents:** Python, LangGraph and the Google Gemini API. Every agent returns a typed Pydantic schema, retried once on a transient error.
- **Data:** a point-in-time store that records what was known on each date. Public sources only.
- **Interface:** vanilla JavaScript with no build step, and Plotly for charts. One graphite and amber design system, with IBM Plex type.
- **Quality:** an automated suite of 392 Python and 38 JavaScript tests, and an eval harness that records tool data and replays it against a live model.
- **Privacy:** it binds to localhost, refuses cross-origin writes, and holds an API key in memory for one request only.

## Data sources

| Data | Source |
|------|--------|
| Prices, fundamentals, sector ETFs | Yahoo Finance |
| News and peer discovery | DuckDuckGo |
| S&P 500 trailing P/E and CAPE | Robert Shiller's data |
| CPI inflation | US Bureau of Labor Statistics |
| Yield curve | US Treasury |
| Company filings | SEC EDGAR |
| Fund holdings | iShares |

## Contact

- LinkedIn: [linkedin.com/in/frank-song](https://www.linkedin.com/in/frank-song)
- Email: [frank.song@berkeley.edu](mailto:frank.song@berkeley.edu)

## Disclaimer

This project is for research and education. It does not give investment advice. Model output can be wrong, and data sources can be late or incomplete.

All rights reserved. The screenshots and text on this page may not be reused without permission.
