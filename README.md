# CompSimp Algo

A Python bot that trades my CompSimp indicator on MetaTrader 5. I first built the indicator in Pine Script to read signals on TradingView, then wrote this bot so it could take those trades on its own.

It's set up for gold (`GOLD`) on the 1-minute chart, but the symbol and timeframe can be changed.

**Use a demo account first.** The bot places real orders on whatever account it logs in to.

## Strategy

The indicator uses three EMAs of OHLC4 (15, 27 and 39 periods at the default sensitivity of 1.5).

- **Buy** when the fast EMA crosses above the middle one while the slow EMA is rising.
- **Sell** when the fast EMA crosses below the middle one while the slow EMA is falling.

Signals are only checked on closed candles, so they match what the chart shows.

When a signal comes in, the bot:

1. Sizes the trade so that hitting the stop loses 1% of the balance.
2. Enters at market, with the stop 2 × ATR(14) beyond the signal candle.
3. Sets the target at 2R, measured from the actual fill price rather than the signal price.
4. At 1R, closes half the position and moves the stop to entry.

An opposite signal closes the open trade and flips the position. Every close is saved to `trade_history.csv` with the signal price, fill price, slippage, exit reason and profit.

It also skips trading between 03:00 and 04:45 local time, when spreads widen around the daily rollover, and reconnects automatically if MT5 drops.

## Files

- `Compsimp_Trader_Bot_Logged.py`: the bot
- `TradingView_Strategy.pine`: the indicator for TradingView
- `Connection_Test.py`: quick script to check your MT5 login and order placement

## Setup

You'll need Windows (the `MetaTrader5` Python package only runs there), the MT5 terminal with Algo Trading enabled, and Python 3.

```bash
git clone https://github.com/pratham-vd/CompSimp-Algo.git
cd CompSimp-Algo
pip install -r requirements.txt
copy .env.example .env
```

Put your MT5 login, password and server in `.env`. It's gitignored.

Then run:

```bash
python Compsimp_Trader_Bot_Logged.py
```

Settings like `SYMBOL`, `TIMEFRAME`, `RISK_PERCENT` and `TP_RR` are at the top of the script. If MT5 isn't installed in the default folder, change `MT5_PATH` there too.

Note that `Connection_Test.py` sends a real 1-lot BTCUSD sell when it runs, so edit or remove the order at the bottom before using it.

## TradingView

Paste `TradingView_Strategy.pine` into the Pine Editor and add it to a chart. Along with the buy and sell signals, it draws EMA clouds, volatility bands, support and resistance, and the entry, stop and target levels for the latest trade.

## Known limitations

- Trades one symbol, one position at a time.
- Trade details are kept in memory, so if the bot restarts mid-trade, some log columns for that trade are saved as 0.
- No backtester yet.

Not financial advice. Trading CFDs is risky, so only use money you can afford to lose.
