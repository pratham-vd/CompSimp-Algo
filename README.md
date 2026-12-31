# CompSimp Algo

An automated trading bot for **MetaTrader 5**, written in Python. It trades the signals of the CompSimp indicator, sizes every position from account risk, and manages each trade from entry to exit without manual input.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![MetaTrader 5](https://img.shields.io/badge/MetaTrader-5-1E6FD9)
![Pine Script](https://img.shields.io/badge/Pine_Script-v5-131722?logo=tradingview&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6?logo=windows&logoColor=white)

> [!WARNING]
> The bot places real orders on whichever account it logs in to. Run it on a demo account first. This project is not financial advice.

## Highlights

- **Same signals as the chart.** The Python bot uses the same EMA logic as the included TradingView indicator, on closed candles only, so signals do not repaint.
- **Risk-based position sizing.** Every trade risks a fixed share of the account balance (1% by default), using the broker's tick value and volume rules.
- **Slippage-aware targets.** The take-profit is recalculated from the actual fill price, so each trade keeps a true 1:2 risk-reward.
- **Partial profit and breakeven.** At 1:1, half the position is closed and the stop moves to the entry price.
- **Automatic reversals.** An opposite signal closes the open trade and opens one in the new direction.
- **Broker compatibility.** The order filling mode (IOC, FOK or Return) is detected per symbol, which avoids "unsupported filling mode" rejections.
- **Built to run unattended.** A daily pause window skips high-spread rollover hours, and the bot reconnects if MetaTrader 5 drops.
- **Trade journal.** Every partial and full close is written to a CSV file for later review.

## How it works

```mermaid
flowchart TD
    A[Fetch the last 200 closed candles] --> B[Calculate EMAs and ATR]
    B --> C{Signal on the last candle?}
    C -- No --> H[Manage the open trade]
    C -- "Yes, same direction as open trade" --> H
    C -- "Yes, opposite direction" --> D[Close the open trade]
    C -- "Yes, no open trade" --> E
    D --> E[Size the position from account risk]
    E --> F[Send a market order]
    F --> G[Attach the stop and a take-profit based on the fill price]
    G --> H
    H --> I{Price reached 1:1?}
    I -- Yes --> J[Close 50% and move the stop to entry]
    I -- No --> K[Wait 10 seconds]
    J --> K
    K --> A
```

### Signals

The bot calculates three EMAs of the candle's average price (OHLC4). Their lengths scale with `VOL_SENSITIVITY`; at the default of 1.5 they are 15, 27 and 39.

| Signal | Conditions on the last closed candle |
| --- | --- |
| **Buy** | The slow EMA is rising, and the fast EMA crosses above the medium EMA. |
| **Sell** | The slow EMA is falling, and the fast EMA crosses below the medium EMA. |

### Trade lifecycle

1. **Enter.** A market order is sent first, without a stop or target, so it fills immediately.
2. **Protect.** The stop goes 2 × ATR(14) beyond the signal candle: below its low for a buy, above its high for a sell. The take-profit is set at twice the distance from the fill price to the stop.
3. **Scale out.** When profit equals the initial risk (1:1), 50% of the position is closed and the stop moves to the entry price. The rest of the trade can no longer lose.
4. **Exit.** The trade ends at the stop, at the take-profit, or when an opposite signal reverses it.

### Position sizing

```text
risk amount   = balance × RISK_PERCENT / 100
loss per lot  = (|entry − stop| / tick size) × tick value
volume        = risk amount / loss per lot
```

The volume is rounded to the symbol's volume step and kept within its minimum and maximum lot size.

## Repository structure

| File | Purpose |
| --- | --- |
| `Compsimp_Trader_Bot_Logged.py` | The trading bot: signals, sizing, order execution, trade management and CSV logging. |
| `TradingView_Strategy.pine` | The CompSimp indicator for TradingView (Pine Script v5), which shows the same signals on a chart. |
| `Connection_Test.py` | A standalone script that checks your MetaTrader 5 login and sends one test order. |
| `.env.example` | Template for your account details. Copy it to `.env`. |
| `requirements.txt` | Python dependencies. |

## Requirements

- **Windows.** The official `MetaTrader5` Python package only runs on Windows.
- **MetaTrader 5 desktop terminal**, installed and logged in, with **Algo Trading** turned on.
- **Python 3**, with `pip`.
- An account with a broker that supports MetaTrader 5. A demo account is recommended for testing.

## Setup

```bash
git clone https://github.com/pratham-vd/CompSimp-Algo.git
cd CompSimp-Algo
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

Open `.env` and fill in your account details:

```ini
MT5_USERNAME=12345678
MT5_PASSWORD=your-password
MT5_SERVER=YourBroker-Server
```

`.env` is listed in `.gitignore`, so your login is never committed. If MetaTrader 5 is not installed in `C:\Program Files\MetaTrader 5`, update `MT5_PATH` near the top of `Compsimp_Trader_Bot_Logged.py`.

## Configuration

All settings are constants at the top of `Compsimp_Trader_Bot_Logged.py`.

| Setting | Default | Description |
| --- | --- | --- |
| `SYMBOL` | `"GOLD"` | Symbol to trade. Must match the name in your Market Watch. |
| `TIMEFRAME` | `"M1"` | Candle timeframe: `M1`, `M5`, `M15`, `M30`, `H1`, `H4` or `D1`. |
| `VOL_SENSITIVITY` | `1.5` | Scales the EMA lengths. Higher is smoother and slower, lower is faster. |
| `RISK_PERCENT` | `1.0` | Share of the account balance risked per trade, in percent. |
| `TP_RR` | `2.0` | Reward-to-risk ratio of the final take-profit. |
| `DATA_BARS_NEEDED` | `200` | Number of closed candles used to calculate the indicators. |
| `LOOP_SLEEP_SECONDS` | `10` | Seconds between market checks. |
| `MAGIC_NUMBER` | `987654` | Tags the bot's orders in MetaTrader 5. |
| `PAUSE_START_*` / `PAUSE_END_*` | `03:00` to `04:45` | Daily window, in your computer's local time, when the bot stops trading. |

## Usage

Start the bot:

```bash
python Compsimp_Trader_Bot_Logged.py
```

It prints the account balance, then reports every signal, fill, slippage, partial close and final result as they happen. Press `Ctrl+C` to stop it. If a position is already open when the bot starts, it picks that position up and manages it.

> [!CAUTION]
> `Connection_Test.py` sends a real order as soon as it runs: a 1-lot BTCUSD sell with fixed stop and target prices. Edit the order at the bottom of the file, or remove that call, before you run it.

## Trade log

Each partial and full close is appended to `trade_history.csv`, which is created on the first close. The file is ignored by Git.

| Column | Meaning |
| --- | --- |
| Timestamp, Ticket, Symbol, Action | When the close happened and which trade it was. Action is `PARTIAL_CLOSE` or `CLOSE`. |
| Signal Price, Exec Price, Slip | The price at the signal, the actual fill price, and the difference between them. |
| Signal SL, Signal TP | The stop and target calculated at the signal. |
| New TP, Partial TP | The 1:2 target and the 1:1 level, both based on the fill price. |
| Close Price, Profit, Reason | How the trade or part of it closed: Take Profit, Stop Loss, Algo Close, 1:1 Target Hit, and others. |

## TradingView indicator

Open the Pine Editor in TradingView, paste in `TradingView_Strategy.pine`, and add it to a chart. It appears as **Pratham's [Dakota Algo]** and shows:

- EMA trend clouds and trend-coloured candles
- Volatility bands
- Automatic support and resistance levels
- **BUY** and **SELL** labels, marked **FIRM** when the longer-term trend agrees
- Entry, stop and 1:1, 2:1 and 3:1 target levels for the latest signal
- Alerts for every signal type

## Limitations

- One running copy trades one symbol and holds at most one position at a time.
- The details used for the trade log (signal price, slippage and targets) are kept in memory. If the bot restarts while a trade is open, those columns are logged as 0 for that trade.
- There is no backtesting module. Test changes on a demo account.

## Disclaimer

This project is for education and research. Trading leveraged products such as gold, forex and crypto CFDs carries a high risk of loss. Past or simulated results do not guarantee future returns. You are responsible for every trade placed with this code.
