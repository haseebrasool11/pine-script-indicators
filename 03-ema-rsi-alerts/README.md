# EMA Trend + RSI Alerts — Pine Script v6

Small and clean indicator I made for trend following practice and alert automation. Fast EMA crosses slow EMA, RSI confirms the direction, then signal comes. Alerts send JSON message, so it can connect with a Telegram bot or any webhook.

**This folder has preview pictures and a small code sample only. Full version is available through my [Fiverr](https://www.fiverr.com/haseebbhatti116) / [Upwork](https://www.upwork.com/freelancers/~01681ad31812cede20) order.**

> Preview pictures are demo previews on synthetic data to show how it looks on chart. Not live screenshots, not profit proof.

## Preview

EMA cross buy/sell signals on chart:

![EMA cross signals](images/01-ema-cross-signals.png)

RSI filter — buy only when RSI is above 50, sell only below 50:

![RSI filter](images/02-rsi-filter.png)

JSON alert message for Telegram bot / webhook:

![JSON alerts](images/03-json-alerts.png)

## Features

- Fast and slow EMA lines with adjustable lengths
- RSI confirmation filter, so weak crosses in sideways market are reduced
- Buy/sell triangle markers on chart
- JSON alert messages with symbol, price and signal name
- Works on any symbol and timeframe on TradingView

## How it works

When fast EMA crosses above slow EMA and RSI is above 50, bullish signal comes. When fast EMA crosses below slow EMA and RSI is below 50, bearish signal comes. The alert message is JSON, for example:

```json
{"symbol":"XAUUSD","price":2684.50,"signal":"bullish_ema_cross"}
```

A Telegram bot or webhook service can read this and send you the message on phone.

## Settings you can change

- Fast EMA length
- Slow EMA length
- RSI length

Small code sample of the settings part: [`sample.pine`](sample.pine)

## Get the full version

Order on [Fiverr](https://www.fiverr.com/haseebbhatti116) or [Upwork](https://www.upwork.com/freelancers/~01681ad31812cede20). I can add your own conditions, symbols list, or Telegram format.

## Disclaimer

For education and learning only. Not financial advice. Trading is risky, no indicator guarantees profit. Test on demo first.
