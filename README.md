# 🗜️ Context Compressor Steroid

**Shrink agent context before it eats the budget.**

Built for builders of coding and chat agents: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Compression log** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Context Compressor Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Tokens saved per call: Context tokens = 120000, Compression kept (%) = 35 → **78,000.00 tokens**
- Cost saved per call: Tokens saved = 78000, Price per 1M tokens (€) = 3 → **0.23 €**
- Monthly saving: Saving per call (€) = 0.23, Calls per day = 400, Days = 30 → **2,760.00 €/month**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/context-compressor-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Compression log board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Tokens saved per call** (tokens)
- **Cost saved per call** (€)
- **Monthly saving** (€/month)
- **Context window headroom** (tokens)
- **Compression ratio needed** (x)
- **Sessions fitting budget** (sessions)
- **Tool output share** (%)
- **Summary refresh interval** (turns)
- **Cache hit saving** (€/month)
- **Bytes to tokens estimate** (tokens)
- **Context growth per hour** (tokens/h)
- **Hours until window full** (hours)

## Honest limits

- Planning estimates only: this page calls no model and stores nothing online. Token counts, prices and speeds vary by provider and hardware — verify on the provider or your own machine before committing.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
