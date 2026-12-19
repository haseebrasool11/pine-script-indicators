# Haseeb Gold System — Pine Script v6

This is my daily gold analysis system in one indicator. Before London and New York sessions I check bias, zones and previous day levels from this one chart. It is different from my SMC Pro Plus — that one is more for order blocks and FVG, this one is more for bias, sessions, VWAP and opening range. Some things are common in both, like structure and zones, because both are for my gold trading.

**This folder has preview pictures and a small code sample only. Full version is available through my [Fiverr](https://www.fiverr.com/haseebbhatti116) / [Upwork](https://www.upwork.com/freelancers/~01681ad31812cede20) order.**

> Preview pictures are demo previews on synthetic data to show how it looks on chart. Not live screenshots, not profit proof.

## Preview

Fractal structure and supply/demand zones:

![Structure zones](images/01-structure-zones.png)

Session VWAP with previous day high/low liquidity:

![VWAP PDH PDL](images/02-vwap-pdh-pdl.png)

London / NY kill zones in Pakistan time and NY opening range:

![Kill zones ORB](images/03-killzones-orb.png)

Bias dashboard with direction, zone and entry/SL/TP:

![Bias dashboard](images/04-bias-dashboard.png)

## Features

- Fractal structure marking: HH, HL, LH, LL with BOS / MSS
- Supply and demand zones from last swings
- Previous day high / low as buy-side and sell-side liquidity
- Session VWAP line
- London and New York kill zones shaded on chart, Pakistan time (PKT)
- NY opening range box with breakout labels
- Rejection candle markers at zones
- Bias dashboard: D1 bias, H1 bias, direction, zone, entry, SL, TP
- Alerts: zone entry, opening range breakout, MSS

## How it works

Daily and H1 bias decide the direction first, so I do not trade against the bigger trend. Then zones and previous day levels show where price can react or grab liquidity. Kill-zone shading tells me when London and New York are active in my time, and the NY opening range shows the first move of the New York session. Dashboard keeps all of this in one small table on chart.

## Settings you can change

- Every layer on/off: structure, zones, PDH/PDL, VWAP, kill zones, opening range, dashboard
- Swing pivot length
- ATR length for SL/TP calculation

Small code sample of the settings and session part: [`sample.pine`](sample.pine)

## Get the full version

Order on [Fiverr](https://www.fiverr.com/haseebbhatti116) or [Upwork](https://www.upwork.com/freelancers/~01681ad31812cede20). Session times and rules can be customized for your country and symbol.

## Disclaimer

For education and learning only. Not financial advice. Trading is risky, no indicator guarantees profit. Test on demo first.
