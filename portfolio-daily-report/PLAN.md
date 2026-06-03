# Portfolio Daily Report & Agenda — Build Plan

**Status:** Spec / build plan (no application code yet)
**Owner:** mbjprod@gmail.com
**Last updated:** 2026-06-03

A personal tool that turns the holdings from your **BUX** portfolio into a
**daily email**: a market summary plus a forward-looking **agenda** of upcoming
events (dividend determination/ex/pay dates, earnings "results", relevant news,
sentiment/"gossip", and industry direction).

> **Not financial advice.** The report aggregates public market data and
> AI-generated summaries for personal information only. A disclaimer line is
> printed in every report.

---

## 1. Decisions locked in

| Decision | Choice | Why |
|---|---|---|
| Holdings source | **CSV / manual file** | Most stable, zero BUX ToS risk, fastest MVP. Upgradeable to an aggregator later. |
| Delivery | **Email** (one formatted email each morning) | Universal, skimmable, archivable. |
| Scheduling | **GitHub Actions cron** | No 24/7 server, free for this volume, secrets managed natively. |
| Language | **Python** | Best market-data ecosystem; simple to script + schedule. |
| Narrative engine | **Claude API** (Anthropic SDK) | Turns raw data + headlines into the readable "report + agenda" prose. |

### The key architectural insight

BUX is **only the holdings source**. Everything else — dividends, earnings
dates, news, sentiment, industry direction — comes from **market-data APIs keyed
off your tickers/ISINs**, not from BUX. So the system is two decoupled halves
joined by a daily job:

```
  [ Holdings: holdings.csv ]        [ Market-data APIs ]
   ticker · ISIN · shares     +      dividends · earnings calendar ·
   · cost basis · currency           quotes · news · sentiment
              \                          /
               \                        /
                >--- daily job: load → enrich → summarize ---<
                                 |
                   [ Claude API: write report + agenda ]
                                 |
                       [ Email delivery (SMTP/API) ]
```

> ⚠️ Disambiguation: `bux.ph` / `developers.bux.ph` is an unrelated Philippine
> **payments** company. Do not build against it. Our "BUX" is the European
> neo-broker (owned by ABN AMRO), which has **no documented public API** — hence
> the CSV approach.

---

## 2. Holdings input (CSV)

BUX lets you export transaction statements; you maintain a small CSV derived from
those. Keep it in the repo (no secrets in it) or, if you'd rather not commit
holdings, store it as a base64 GitHub secret and write it out at job start.

`holdings.csv`:

```csv
ticker,isin,name,shares,avg_cost,currency,exchange
ASML,NL0010273215,ASML Holding,3,612.40,EUR,AMS
AAPL,US0378331005,Apple,10,154.20,USD,NASDAQ
SHEL,GB00BP6MXD84,Shell,40,28.10,EUR,AMS
```

- `ticker` + `exchange` (or `isin`) is what we map to the market-data provider.
- `avg_cost` is optional — enables P/L lines in the report.
- ISIN is the most reliable cross-provider key for European listings; we resolve
  ISIN → provider symbol once and cache it in `symbol_map.json`.

**Validation step** in the job: fail loudly if a ticker can't be resolved, so a
typo never silently drops a holding from the report.

---

## 3. Market-data sources

Pick **one primary provider** for the MVP to keep it simple, with RSS as a
free fallback for news. Candidates (all have free tiers):

| Need | Primary candidate | Notes / fallback |
|---|---|---|
| Quotes / day change | Financial Modeling Prep **or** Finnhub | Both cover EU + US listings. |
| **Dividends** (declaration/ex/record/pay dates) | FMP `/stock_dividend_calendar`, Finnhub | The core of the "dividend determination / paying" agenda. |
| **Earnings / "results" calendar** | FMP `/earning_calendar`, Finnhub | Forward-looking dates per ticker. |
| Company **news** | Finnhub `/company-news`, Marketaux | Free fallback: Google News / company RSS feeds. |
| **Sentiment / "gossip"** | StockTwits public streams, Reddit (r/stocks, r/investing) | Optional; feeds raw chatter into Claude for a "buzz" read. |
| **Industry direction** | Sector ETF day moves + sector news, summarized by Claude | e.g. map each holding to a sector, pull sector headlines. |

**Recommendation for MVP:** start with **Finnhub** (single key covers quotes,
dividends, earnings calendar, and company news) + RSS fallback. Add a second
provider only if coverage gaps appear for specific EU listings.

> Coverage caveat: free tiers and EU-listing coverage vary. The job logs any
> ticker with missing data rather than failing the whole run.

---

## 4. The daily job (pipeline)

Run order, each morning before market open (Europe/Amsterdam):

1. **Load & validate** `holdings.csv`; resolve symbols (cached).
2. **Fetch market data** per holding: quote/day change, dividend calendar,
   earnings calendar, last 24–48h news. Rate-limit-aware, with retries.
3. **Build the agenda window**: collect every dated event (ex-div, pay date,
   earnings, declaration) falling in the next *N* days (default 14) and bucket
   them by date.
4. **Assemble a compact data bundle** (JSON) — holdings + today's moves +
   upcoming events + top headlines per ticker + sector tags.
5. **Claude pass** (Anthropic SDK): send the bundle with a structured prompt;
   get back: (a) a 3–5 sentence portfolio overview, (b) per-holding one-liners
   on news/"gossip", (c) an "industry direction" paragraph, (d) the agenda
   re-stated in plain language. Use **prompt caching** on the static system
   prompt to cut cost.
6. **Render** to HTML email (and a plain-text alternative).
7. **Send** the email; on failure, retry then log.

Idempotency: each run writes `reports/YYYY-MM-DD.html` + `.json` so reports are
reproducible and you have an archive/history.

---

## 5. Report structure (the email)

```
Subject: 📊 Portfolio Daily — 2026-06-03

1. Snapshot          total value, day change, top mover up/down
2. Overview          Claude's 3–5 sentence read on the portfolio today
3. Agenda (next 14d) grouped by date:
                       • 2026-06-05  ASML  ex-dividend (€1.52/sh est.)
                       • 2026-06-09  AAPL  earnings (results) after close
                       • 2026-06-12  SHEL  dividend pay date
4. Per holding       price · day% · P/L · one-line news/gossip
5. Industry read     Claude paragraph on sector/industry direction
6. Headlines         top 1–2 links per holding
— disclaimer —       "Not financial advice."
```

---

## 6. Repo layout (proposed)

```
portfolio-daily-report/
├── PLAN.md                  ← this file
├── README.md                ← setup & run instructions (added with code)
├── requirements.txt
├── holdings.csv             ← your holdings (or generated from a secret)
├── config.yaml              ← provider choice, agenda window, recipients, tz
├── src/
│   ├── main.py              ← pipeline entrypoint
│   ├── holdings.py          ← load + validate + symbol resolution
│   ├── market_data.py       ← provider client(s) + RSS fallback
│   ├── agenda.py            ← event collection + date bucketing
│   ├── narrative.py         ← Claude prompt + prompt caching
│   ├── render.py            ← HTML/text email templates
│   └── email_send.py        ← SMTP or email-API delivery
├── reports/                 ← archived daily reports (gitignored or kept)
└── .github/workflows/
    └── daily-report.yml     ← cron schedule + secrets
```

---

## 7. Secrets & config

Stored as **GitHub Actions secrets** (never in the repo):

- `ANTHROPIC_API_KEY`
- `MARKET_DATA_API_KEY` (e.g. Finnhub)
- Email creds: either `SMTP_HOST/PORT/USER/PASS`, or an email-API key
  (e.g. Resend/SendGrid/Postmark). For Gmail SMTP, use an **app password**, not
  your account password.
- Optional: `HOLDINGS_CSV_B64` if you prefer not to commit holdings.

`config.yaml` holds non-secret settings: provider name, `agenda_days: 14`,
`timezone: Europe/Amsterdam`, `recipients: [mbjprod@gmail.com]`, `base_currency: EUR`.

---

## 8. Scheduling (GitHub Actions)

```yaml
# .github/workflows/daily-report.yml  (sketch)
on:
  schedule:
    - cron: "0 5 * * 1-5"     # 05:00 UTC ≈ 07:00 Amsterdam, weekdays
  workflow_dispatch: {}        # manual run button for testing
```

Job: checkout → setup Python → `pip install -r requirements.txt` →
`python -m src.main` with secrets injected as env vars.

> Note: GitHub cron is UTC and best-effort (can lag a few minutes under load).
> Adjust the hour for DST if exact timing matters; weekdays-only avoids weekend
> noise.

---

## 9. Cost estimate (rough, personal use)

- **GitHub Actions:** within free tier for a once-a-day short job.
- **Market data:** free tier sufficient for a handful of tickers/day.
- **Claude API:** one modest call/day (small input bundle + a page of output);
  cents/day with prompt caching on the system prompt.
- **Email:** free tier of an email API, or free via your own SMTP/Gmail app
  password.

Effectively near-zero running cost for a single user.

---

## 10. Phased roadmap

- **Phase 1 — MVP (this plan):** CSV holdings → Finnhub data → Claude narrative
  → daily email via Actions cron. Archive reports to `reports/`.
- **Phase 2 — Richer agenda:** add record/declaration dates, sector tagging,
  StockTwits/Reddit "gossip", configurable agenda window.
- **Phase 3 — Web dashboard (optional):** publish the archived reports to GitHub
  Pages for a browsable history.
- **Phase 4 — Auto-holdings (optional):** replace CSV with **SnapTrade**
  read-only sync *if* BUX is on their supported list — removing the manual step.

---

## 11. Open questions to resolve before coding Phase 1

1. **Market-data provider:** confirm Finnhub as primary, or prefer FMP/another?
2. **Email transport:** Gmail SMTP (app password) vs an email API (Resend etc.)?
3. **Holdings privacy:** commit `holdings.csv` to the repo, or keep it as a
   base64 secret so it never appears in git?
4. **Base currency & valuation:** report everything in EUR? Need FX conversion
   for USD/GBP holdings — confirm a daily FX source.
5. **Agenda window:** 14 days, or different?
6. **Send time:** 07:00 Europe/Amsterdam on weekdays — good?

Answer these and Phase 1 is ready to implement.
