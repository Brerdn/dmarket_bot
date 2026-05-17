## Overview

Built from scratch as a personal project to automate a CS2 skin arbitrage 
strategy I was previously doing manually. DMarket has no official API client 
library, so this implements Ed25519 request signing directly using PyNaCl, 
handles async HTTP, and includes a full scoring and risk management system.

Currently in active development — core trading loop is functional, 
tuning ongoing.

## THE CODE IS NOT PUBLIC YET AS THE PROJECT IS NOT FINISHED. DIRECT ACCESS CAN BE AUTHORIZED IF ASKED FOR THE CURRENT WIP VERSION

# DMarket Arbitrage Bot

Fully automated CS2 skin trading bot. Scans DMarket for underpriced items,
buys profitable ones, immediately relists them, reprices stale listings,
and reports everything to Telegram.

---

## Quick Setup

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Get your DMarket API keys

1. Go to **DMarket → Account → Settings → Trading API**
2. Click **Generate Keys**
3. Copy **both** keys immediately — the private key is shown **once only**
4. Paste them into `config.py`:

```python
DMARKET_PUBLIC_KEY  = "your_public_key"
DMARKET_PRIVATE_KEY = "your_private_key"   # hex string, ~64 chars
```

> ⚠️ Never share your private key. Keep it out of git (add `.env` or use env vars).

### 3. Set up Telegram notifications

1. Message **@BotFather** on Telegram → `/newbot` → follow prompts → copy token
2. Send any message to your new bot
3. Visit: `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates`
4. Find your `chat.id` in the JSON response
5. Paste both into `config.py`:

```python
TELEGRAM_BOT_TOKEN = "123456:ABC-..."
TELEGRAM_CHAT_ID   = "987654321"
```

### 4. Tune your parameters in `config.py`

| Setting | Default | Meaning |
|---|---|---|
| `BALANCE_SPEND_CAP_CENTS` | 5000 | Max spend per cycle ($50) |
| `BALANCE_RESERVE_CENTS` | 500 | Always keep this in wallet ($5) |
| `MAX_SINGLE_BUY_BALANCE_PCT` | 0.20 | Max 20% of balance per item |
| `MIN_PROFIT_PCT` | 0.05 | Require ≥5% net profit |
| `MIN_PROFIT_CENTS` | 30 | Require ≥$0.30 absolute profit |
| `LOCK_DISCOUNT_PER_DAY` | 0.005 | 0.5% extra margin required per locked day |
| `MAX_LOCK_DAYS_ALLOWED` | 7 | Skip items locked >7 days |
| `MIN_SALES_7D` | 5 | Skip items with <5 sales/week |
| `ITEM_MIN_PRICE_CENTS` | 50 | Min item price ($0.50) |
| `ITEM_MAX_PRICE_CENTS` | 10000 | Max item price ($100) |
| `STALE_LISTING_MINUTES` | 90 | Reprice if unsold after 90min |
| `DMARKET_FEE_FRACTION` | 0.07 | DMarket's 7% seller fee |

### 5. Run

```bash
python main.py
```

Stop with **Ctrl+C** — the bot shuts down cleanly.

---

## How it works

```
Every SCAN_INTERVAL_SECONDS:
  1. Check circuit breakers (position count, portfolio loss)
  2. Fetch market pages filtered by price range
  3. Score each item:
     a. Hard filters: tradelock limit, volume, price range
     b. Lock discount: effective_price = listed × (1 + discount_per_day × days × illiquidity_factor)
        illiquidity_factor = 50 / sales_7d  → slow movers penalized more per locked day
     c. Net profit = proceeds × (1 - fee) - effective_price
     d. Composite score = 60% profit % + 30% velocity - 10% lock penalty
  4. Buy top candidates within budget limits
  5. Immediately list bought items at target_price (just under suggested_price)

Every REPRICE_INTERVAL_SECONDS:
  - Find listings unsold for > STALE_LISTING_MINUTES
  - Undercut by UNDERCUT_CENTS (never below cost)

Telegram alerts for: buys, sells, reprices, errors, circuit breakers, cycle summaries
```

---

## Safety features

- **Reserve floor**: always keeps `BALANCE_RESERVE_CENTS` untouched
- **Cycle cap**: won't spend more than `BALANCE_SPEND_CAP_CENTS` per scan
- **Single-buy cap**: max `MAX_SINGLE_BUY_BALANCE_PCT` of balance per item
- **Max positions**: stops buying at `MAX_OPEN_POSITIONS` open items
- **Loss circuit breaker**: stops buying if estimated portfolio loss > threshold
- **Volume filter**: avoids illiquid items that won't sell
- **Lock discount**: automatically requires higher margins on locked items,
  scaled by how slowly that item class normally sells
- **Never undercut below cost**: repricer always checks vs. break-even

---

## File structure

```
dmarket_bot/
├── config.py          ← All settings live here
├── main.py            ← Entry point; run this
├── dmarket_client.py  ← API auth + all HTTP calls
├── strategy.py        ← Scoring, position tracking, budget guard
├── notifier.py        ← Telegram notifications
└── requirements.txt
```

---

## Important notes

- DMarket's API uses **NaCl Ed25519 signing**, not HMAC — `PyNaCl` handles this.
- Balance and prices are always in **USD cents** internally.
- The `suggestedPrice.d7` field (7-day recommended price) is used as the resale anchor.
- If `sales_7d` isn't returned in the market listing object, the volume filter will
  block all buys. Check DMarket's latest API docs — you may need to call
  `/marketplace-api/v1/sales-history` per item (add caching to avoid rate limits).
- This code is structured for the API as documented; always verify endpoints against
  the latest docs at `https://docs.dmarket.com` as DMarket updates periodically.


  ## Disclaimer
This is a personal project, not financial advice. Use at your own risk. 
Always test with small amounts first.
