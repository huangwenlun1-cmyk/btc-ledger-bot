# Strategy

Trend-following, long-only, on 15-minute candles quoted in BTC (ETH, SOL, RAY).

- **Entry:** buy 33% of total holdings when the 1-hour return exceeds +0.8%
  and the 3-hour return is positive. One position per asset, at most three open.
- **Exit:** sell 100% when the 1-hour return drops below -3%, the 3-hour
  return below -4%, or the close falls 8% below the highest close since entry.
- **Risk:** a 2% account drawdown guard closes everything and blocks new buys
  until holdings recover to within 1% of their peak. The score is final BTC
  times (1 - worst drawdown), so drawdown control is half the game.
- **Why wide thresholds:** every trade pays 0.3% and fills at the next
  candle's open, so twitchy trading loses to fees and lag. On the dev window
  (Dec 1-4, 2026) the assets rose 7-10% in BTC terms; riding the trend with
  few trades beat both the momentum baseline (0.62) and holding (1.00).

The bot mirrors the harness's fill rules locally (spend fixed at decision
time, fills at the next open) only to size trades and run the drawdown guard.
All decisions are pure functions of the candles seen: integer math, no floats,
no randomness, no network.
