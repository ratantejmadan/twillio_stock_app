# SMS Stock Bot (Twilio)

Text a command to a phone number and get stock data back by SMS. A Flask webhook receives each incoming text from Twilio, parses the command, pulls live market data with `yahoo_fin`, and replies through Twilio's messaging API.

**Stack:** Python · Flask · Twilio Programmable Messaging · yahoo_fin

> **Status:** early prototype (2021), built with Justice Tomlinson. The core request/response loop works. Several commands are still placeholders, listed below.

## Commands

| Text this | What you get | Status |
|---|---|---|
| `PRICE AAPL` | Live price for a ticker | Implemented |
| `CURRENCIES` | Current exchange rates | Implemented |
| `SETPRICETARGET AAPL 200 Day` | Saves a price alert for that period | Saved in memory; alerts not sent yet |
| `SEEALLPRICETARGETS` / `CLEARALLPRICETARGETS` | List or clear your alerts | Implemented (in memory) |
| `TOPRISERS`, `MARKETS`, `INDUSTRIES` | Market summaries | Placeholder |

## How it works

```
Phone ──SMS──> Twilio ──POST /sms──> Flask app ──> yahoo_fin
  ^                                     │
  └───────────── TwiML reply ───────────┘
```

- `main.py`: the Flask `/sms` webhook Twilio calls for every incoming message
- `basic_scripts.py`: command parsing and replies
- `price_target.py`, `main_storage.py`: per-user price targets, keyed by phone number

## Run it

```bash
pip install -r requirements.txt
python main.py
```

Expose the app with a tunnel such as `ngrok http 5000`. Then set your Twilio number's "A message comes in" webhook to `https://<your-tunnel>/sms`.

## Next steps

- Persist targets in a database instead of memory
- Run a background job that checks prices and sends alerts
- Fill in the placeholder market commands
