# Nathan King

I build price-action trading tools for TradingView, published under **345 Strategies**.

## TheStrat Suite

A multi-timeframe price-action indicator implementing Rob Smith's TheStrat. Six configurable
timeframes on one chart: bar classification, signal detection with magnitude and exhaustion
targets, Full Timeframe Continuity, invalidation-based stop levels with optional break-even,
Domino detection, consolidated alerts, and a live multi-timeframe data table.

Open source under MPL-2.0.

- [Get it on TradingView](https://www.tradingview.com/script/dnJOzGmk-TheStrat-Suite-Open-Source-Entries-Targets-and-Stop-Loss/)
- [Source](https://github.com/345-strategies/thestrat-suite)
- [Setup guides and docs](https://thestratsuite.com)

## Pine libraries

Published open source on TradingView. Anyone can import them.

**[TheStrat Grammar](https://www.tradingview.com/script/fyVsfy8l-TheStrat-Grammar-Objective-Bar-State-Definitions-and-Notation/)** —
objective bar state definitions and notation: the four-field state every Strat notation projects
from, both notation projections, hammer/shooter proportions, and Full Timeframe Continuity.
Definitions only, nothing in it decides what to trade.
`import SpinTrades/TheStratGrammar/1`

**[PineDraw](https://www.tradingview.com/script/L1Yo5Rir-PineDraw/)** —
the rendering layer with everything Strat-specific removed: update-in-place lines and boxes, a
label pool, and price-based label consolidation.
`import SpinTrades/PineDraw/2`

## Where the code lives

The [345-strategies](https://github.com/345-strategies) organization is the workshop.
TheStrat Suite is the flagship indicator; the libraries and the other tools are siblings under
the same roof. Whatever ships inside the one TheStrat Suite script is the Suite. Everything else
has its own name.

---

[natebking.com](https://natebking.com) · [pm-case-studies](https://github.com/natebking/pm-case-studies) · [345strategies.com](https://345strategies.com) · [thestratsuite.com](https://thestratsuite.com) · TradingView [@SpinTrades](https://www.tradingview.com/u/SpinTrades/)
