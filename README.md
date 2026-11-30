# Issuer Intelligence Hub

**When your share moves: was it you, or the market?**
Xetra trading insights and event impact cards for investor relations teams.

🥈 **2nd place, Deutsche Börse challenge** at Futury Build Days #4: Banking & Finance Edition
(Frankfurt, 11–12 November 2026, tech by JUPITER AI Factory). Built in 32 hours.

<p align="center"><img src="docs/media/demo.gif" alt="The impact card for CTS Eventim on 27 March 2026: −21.7% stock-specific, then the minute-by-minute reaction" width="800"></p>

---

## The problem

A small or medium-sized listed company sees its share drop. The CEO asks the investor relations manager:
*was it us, or was it the market?* The IR team has no trading terminal and no analyst, so the question goes to a
broker, and the answer comes back two or three days later.

The Issuer Intelligence Hub answers it in one click, from Deutsche Börse exchange data.

## What it does

### The impact card

Pick an announcement or an unusual trading day and get one card: how much of the move was the company and how much
the market, turnover and trading cost against the share's own normal, the opening and closing auction, who traded,
the minute the market started pricing the news, and how the day ranks among events of the same type.

<img src="docs/media/impact-card.png" alt="Impact card" width="100%">

| Minute by minute, from every trade | Every event of its kind, ranked |
|---|---|
| <img src="docs/media/minute-by-minute.png" alt="Minute-by-minute reaction with the detected onset at 09:03"> | <img src="docs/media/compare.png" alt="Same-type comparison: Zalando's half-year results rank #1 of 36 in the DAX"> |

### How the share normally trades

Return against the index peers, turnover, trading cost by order size, auction share, who trades (client, proprietary,
market maker), peers by index, sector and size, the Xetra liquidity category, and the unusual days of the year.

<img src="docs/media/overview.png" alt="Overview of CTS Eventim" width="100%">

### An AI analyst, and a report for the board

| Ask in plain words | One page for the board, English or German |
|---|---|
| <img src="docs/media/ai-analyst.png" alt="The IR analyst answers from engine figures"> | <img src="docs/media/ir-report.png" alt="IR snapshot report, saved as PDF"> |

## The design rule: numbers from code, words from the model

```
Deutsche Börse files ──► ingest/ ──► engine/ (deterministic)  ──JSON──►  ai/ (language model)  ──►  web/ · app/ · report/
 OHLC · Flow Dynamics ·              every figure on screen              writes the text;
 XLM · index lists ·                                                     checks compare it
 every single trade                                                      with the figures
```

- The **engine** computes every number deterministically in Python.
- The **language model** only sees those numbers (as JSON) and writes summaries in English and German, answers
  follow-up questions as an IR analyst that calls engine functions as tools, and places cited public reporting next
  to the figures ("consistent with", never "caused by").
- A **numbers check** rejects any text with a figure that is not in the engine output, and a **meaning check**
  rejects texts that, for example, call the abnormal return "the share fell". A rejected text is replaced by a
  template, and the screen says which of the two is shown.
- Without a model key the whole app runs on templates.

## Checked against the data

| Check | Result |
|---|---|
| "Who traded" totals vs. official Xetra turnover | **1.000** (median of all share-days) |
| One-minute bars rebuilt from single trades vs. daily turnover | **1.000** for each of the 44 shares |
| Auction volume from single trades vs. the flow data | 97.6–99.7 % |
| Announcements during trading hours: detected onset after the release | 7 of 7 |
| Automated tests (engine, data, web API, PDF export, AI-text checks) | 235 |

## Data

A Deutsche Börse market data excerpt (2 January to 30 October 2026, 213 trading days, 174 DAX, MDAX and SDAX
shares, 8.9 GB): Xetra OHLC and auctions, Flow Dynamics (participant types), Xetra Liquidity Measure, daily index
constituents, and every on-book trade (3.8 million one-minute bars for 44 shares). On top: 82 corporate
announcements researched from public sources, each with its link and, where printed, the release time
(`events/events.csv`).

**The exchange data is not in this repository.** It was provided for the challenge and is not ours to share, so the
app cannot be started from this repository alone. The screenshots and the GIF above show it running.

## Running it with the data

```bash
pip install -r requirements.txt
python ingest/build_daily.py "<path to the data excerpt>" data    # about 25 s
python ingest/build_events.py
python ingest/build_intraday.py                                   # about 3 min
python web/server.py                                              # http://127.0.0.1:8600
pytest
```

Copy `.env.example` to `.env` to connect a language model (any OpenAI-compatible endpoint, Azure or Anthropic).
`streamlit run app/Home.py` starts the second front end, an analyst view.

## Repository

```
config.py   paths, windows and thresholds in one place
ingest/     raw exchange files → processed tables (daily features, one-minute bars, events)
engine/     normal state, impact card, news onset, auctions, comparison, trading cost, evidence
ai/         model access, summaries, numbers and meaning checks, IR analyst, cited explanations
web/        the main front end: a small JSON server and a single-page app
app/        Streamlit analyst view
report/     IR snapshot as HTML and PDF
events/     82 sourced corporate events, company names, sectors, research packs
tests/      235 tests
docs/       SUBMISSION.md (data, model and logic in detail) · REQUIREMENTS.md · API_CONTRACT.md · C2_ENGINE.md
```

## What the data cannot tell

The exchange data shows *what* happened, not *why*, and it shows participant types, not investor names. Reasons on
screen come only from linked public sources; days without company news say so. This is a concept prototype, not a
Deutsche Börse product and not investment advice.

## Team

Built by Team 09 at Futury Build Days #4.

- **Oğuzhan Özdemir** ([@Bthn28](https://github.com/Bthn28)): tech lead, data pipeline
- [@alpercakiroglu05-arch](https://github.com/alpercakiroglu05-arch): web front end
- [@ydnka](https://github.com/ydnka): engine, peer groups, market intelligence layer
- and the rest of the team on research and the pitch

Thanks to Deutsche Börse Group for the challenge and the data, to JUPITER AI Factory for the language models, and to
Futury for the event.
