Want the full 30-day Instagram growth plan? Get it here → [Grow Your Instagram in 30 Days](https://growinsta.alltoolfree.site)

# OpenPaymentReminder

Polite-to-firm payment reminder sequence with UPI details and tracker CSV.

Free, open-source, self-hosted Instagram execution tool. Not an audit score —
this does a real daily job and gives you downloadable output (CSV, HTML, SRT,
ICS, message scripts) you can use immediately.

## Quick start

```bash
npm start
# open http://localhost:3000
```

Zero dependencies — only Node.js 18+ needed. Or with Docker:

```bash
docker build -t openpaymentreminder .
docker run -p 3000:3000 openpaymentreminder
```

Opening `index.html` directly as a file also works (browser-only mode);
running the server adds the API and saved history in `data/`.

## How it works

Fill in the fields (Customer name, Amount (₹), Your UPI ID, Due date (YYYY-MM-DD), Business name, Invoice / work note) and click **Run Tool**. Real parsing/generation
logic runs on your own machine and returns ready-to-use sections plus
downloadable files.

> Honest limits: this tool transforms input **you** paste. It does not scrape
> Instagram, fetch live trends, or invent data about other accounts. Where a
> number is an estimate (rates, engagement quality, timings), it is labelled
> as an estimate in the output.

## API

- `GET /api/health` — server status
- `POST /api/run` — `{"inputs": {...}}` → title, summary, sections, downloads, metrics
- `GET /api/history` — past runs (stored in `data/history.json`)

## Grow faster

The tool does today's job. The full day-by-day growth system is in the ebook:
**[Grow Your Instagram in 30 Days](https://growinsta.alltoolfree.site)** — the 30-day plan.

Keywords: payment reminder message, upi payment reminder, pending payment dm

Created by [Sajidur](https://alltoolfree.site) · More free tools at [AllToolFree](https://alltoolfree.site)

MIT License — see LICENSE.
