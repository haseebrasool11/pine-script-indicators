# SMC Pro Plus — Pine Script v6

This is my main indicator for gold (XAUUSD). I made it for my own chart analysis because I wanted structure, zones and signals in one clean indicator, without chart clutter. I mostly use it on M15 and H1, but it works on other timeframes also.

**This folder has preview pictures and a small code sample only. Full version is available through my [Fiverr](https://www.fiverr.com/haseebbhatti116) / [Upwork](https://www.upwork.com/freelancers/~01681ad31812cede20) order.**

> Preview pictures are demo previews on synthetic data to show how it looks on chart. Not live screenshots, not profit proof.

## Preview

Market structure with BOS / CHoCH labels:

![BOS CHoCH](images/01-bos-choch.png)

Order blocks, FVG and supply/demand zones:

![OB FVG zones](images/02-ob-fvg-zones.png)

BUY / SELL signal with entry, SL and TP lines:

![Entry SL TP](images/03-entry-sl-tp.png)

Multi-timeframe dashboard and previous day levels:

![Dashboard PD levels](images/04-dashboard-pd-levels.png)

## Features

- Market structure: BOS and CHoCH labels, swing points (HH/HL/LH/LL)
- Order blocks and fair value gaps (FVG), chart timeframe and higher timeframe
- Supply and demand zones, limited number kept on chart so chart stays clean
- Previous day high / mid / low (PDH / PDM / PDL) with breakout marking
- Liquidity sweep (manipulation) marking
- BUY / SELL signals with entry, stop loss (ATR buffer) and take profit (risk:reward setting)
- Higher timeframe bias filter — buy signals only when H1 trend agrees
- London + New York kill-zone session filter (Pakistan time)
- Dashboard: timeframe trends, bias, signal filter status
- TradingView alerts for signals

## How it works

First the indicator finds swing highs and lows. When price breaks a swing, it marks BOS (continuation) or CHoCH (change of character). Around these moves it draws order blocks and FVG zones where price can react. Previous day levels show where liquidity is sitting. A signal only comes when structure, higher timeframe bias and session filter agree, then entry, SL and TP are drawn on chart.

## Settings you can change

- Swing / pivot length
- Show or hide BOS/CHoCH, sweeps, order blocks, FVG, zones, dashboard
- Max zones kept on chart
- Signal mode: CHoCH only, or BOS + CHoCH
- TP risk:reward, SL ATR buffer, ATR length
- HTF bias filter and kill-zone filter on/off
- EMA lengths, RSI length, dashboard position and font size

Small code sample of the settings part: [`sample.pine`](sample.pine)

## Get the full version

Order on [Fiverr](https://www.fiverr.com/haseebbhatti116) or [Upwork](https://www.upwork.com/freelancers/~01681ad31812cede20). I can also customize it for your symbol, timeframe or rules.

## Disclaimer

For education and learning only. Not financial advice. Trading is risky, no indicator guarantees profit. Test on demo first.
