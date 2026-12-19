# Haseeb Gold Pro X — Pine Script v6

Hi, I am Haseeb Rasool. I am a BS Robotics and AI student at University of Lahore, and I trade gold (XAUUSD) side by side with my studies.

This is my heaviest indicator so far. I made it because on my own chart I was using structure, zones, VWAP, sessions and a dashboard all separately, and the chart was getting messy. So I put everything in one clean indicator. It is made for gold, but it works on any symbol and timeframe. I mostly use it on M15 and H1.

**This folder has preview pictures and a small code sample only. Full code is not public. Full version is available through my [Fiverr](https://www.fiverr.com/haseebbhatti116) / [Upwork](https://www.upwork.com/freelancers/~01681ad31812cede20) order, and I can also customize it for your rules.**

> Preview pictures are demo previews on synthetic data to show how it looks on chart. Not live screenshots, not profit proof.

## Preview

Full indicator on chart — structure, zones, dashboard and entry together:

![Haseeb Gold Pro X hero](images/01-hero-gold-pro-x.png)

Market structure, swing + internal, BOS / CHoCH with HH / HL / LH / LL:

![Structure BOS CHoCH](images/02-structure-bos-choch.png)

Order blocks, FVG and supply/demand zones:

![OB FVG zones](images/03-ob-fvg-zones.png)

BUY signal with entry, SL, TP1, TP2, risk:reward and signal score:

![BUY entry SL TP](images/04-buy-entry-sl-tp.png)

MTF dashboard, London / New York kill zones, session VWAP and NY opening range:

![Dashboard kill zones VWAP](images/05-dashboard-killzones-vwap.png)

Liquidity sweep, PDH / PDL and equal highs / lows:

![Liquidity sweep PDH PDL](images/06-liquidity-sweep-pdh-pdl.png)

## Features

- **Market structure** — swing structure with BOS / CHoCH labels, HH / HL / LH / LL marks, plus internal (small) structure lines
- **Order blocks + FVG** — drawn on structure breaks, with a max-zones setting so the chart stays clean
- **Supply / demand zones** — from swing highs and lows
- **Liquidity** — sweep marking (wick beyond level, close back inside), equal highs / lows (EQH / EQL)
- **Previous levels** — PDH / PDL and PWH / PWL lines
- **Session VWAP** — resets every day
- **Kill zones** — London and New York background shading in Pakistan time (timezone is a setting, change it to yours), plus NY opening range high/low and breakout detection
- **EMA trend filter** — fast/slow EMA, signals can be filtered by trend
- **RSI divergence** — bullish / bearish divergence labels on swings
- **MTF dashboard** — D1 / H4 / H1 / M15 bias, structure, VWAP position, RSI, session, and signal score, in one table
- **Signal score 0–100** — confluence meter (structure, HTF bias, EMA, VWAP, session, RSI). It shows how many things agree, it is not a win rate
- **BUY / SELL labels** — entry, SL (ATR based), TP1 and TP2 with risk:reward written in the label, lines drawn on chart
- **Alerts** — BUY, SELL, BOS/CHoCH and liquidity sweep alerts, with optional JSON webhook message for Telegram / bot connection
- **Themes** — Dark, Light and Gold color themes, and an on/off toggle for almost every feature
- Confirmed pivots and `lookahead_off` higher timeframe data, so signals do not repaint

## How it works

First the indicator finds swing highs and lows. When price closes beyond a swing, it marks BOS (trend continuation) or CHoCH (trend change), and draws the order block and FVG zones around that move. Liquidity levels (EQH/EQL, PDH/PDL) show where stops are sitting, and sweeps are marked when price grabs that liquidity and comes back.

A BUY/SELL signal only comes when structure breaks and enough other things agree — higher timeframe bias, EMA trend, VWAP side, session and RSI. All of that is counted in the score, and you set the minimum score yourself. Entry, SL and both TPs are then drawn with the risk:reward, so you can see the full plan before taking any decision.

## Settings you can change

- Color theme (Dark / Light / Gold)
- Swing length, internal structure length, BOS+CHoCH or CHoCH-only signals
- Show/hide order blocks, FVG, supply/demand, max zones on chart, zone length
- Sweeps, EQH/EQL tolerance, PDH/PDL, PWH/PWL on/off
- Kill zone sessions and timezone, opening range session, session VWAP
- EMA lengths, RSI length, divergence on/off
- Minimum signal score, ATR length, SL distance, TP1/TP2 risk:reward, signal cooldown
- HTF bias filter, EMA filter, kill-zone-only signals
- Dashboard position and font size
- Alert toggles and JSON webhook message on/off

Small code sample of the settings part: [`sample.pine`](sample.pine)

## Get the full version

Order on [Fiverr](https://www.fiverr.com/haseebbhatti116) or [Upwork](https://www.upwork.com/freelancers/~01681ad31812cede20). Tell me your symbol, timeframe and rules, and I can adjust the settings or add your own conditions. I will tell you honestly if something is not possible in Pine Script.

## Disclaimer

For education and learning only. This is not financial advice. Trading is risky and you can lose money. No indicator can guarantee profit, and the score is not a win rate. Please test on demo first and take your own decision.
